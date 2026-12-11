# Bass School — handoff for the Soundcheck project

Everything a Soundcheck session needs to know about **Bass School**, the bass player's per-song learning pages that
Soundcheck opens. Written 2026-12-11, when Soundcheck was at **v0.339** (production and staging).

---

## 1. What it is and why

- The owner (bass player) wants to **memorize basslines long-term**: what to play and how it sounds, not technique.
- Each song gets an interactive page in the **"v2 levels" format**, four tabs, each fitting one screen with no page
  scroll. The main device is a **tablet**; the pages also fit a phone held sideways.
  1. **Parts**: the song's sections and patterns as boxes. Tap one to see its staff in 4-bar lines. Play the
     Pattern, Part or Song with a moving marker.
  2. **Chords**: roman numerals and the harmony logic.
  3. **Learn**: each part in levels, in the song's real rhythm and tempo: roots → root+fifth (or the chorus rhythm) →
     the author's added notes → as played. Every note comes with a theory reason. Ticks are saved per person.
  4. **Whole song** at a chosen level.
- Songs live today: **Goodbye Yellow Brick Road** (`ybr`), **Chalalit / חללית (Gazoz)** (`chalalit`), and
  **The Final Countdown** (`final-countdown`).

## 2. Where it lives (separate from Soundcheck)

| | |
|---|---|
| Live site | https://bass.moments-cloud.workers.dev (one page per song: `/ybr/`, `/chalalit/`, `/final-countdown/`) |
| Source | `C:\Users\Administrator\Bass Practice\site` (has its own `README.md`) |
| Hosting | A Cloudflare Worker called `bass`, on the same account and Access team as the veo moments site |
| Pages | `site/public/<song>/index.html`: one self-contained HTML file per song, no build step |
| Protection | Cloudflare Access sign-in (emailed code), then the Worker checks the Access JWT plus the `ALLOWED_EMAILS` secret |
| Per-person data | Level ticks at `/api/ticks/<song>` in the KV namespace `bass-ticks` |
| Deploy | Run from `site\`: `node D:\Claude\veo_spotlight\phone\cloud\node_modules\wrangler\bin\wrangler.js deploy`. Afterwards, `curl -i` on the site must return **302/403** to a stranger (302 is the redirect to Access sign-in) |

**Don't embed it in an iframe.** The Cloudflare sign-in cookie is blocked there, which is why Soundcheck navigates
in the same tab instead.

## 3. The Soundcheck ↔ Bass School contract

All of this is in `staging.html` / `index.html` around the `// ---- Bass School (v0.338) ----` block.

### When the button shows
- A 🎓 **Bass School** button on a song row, **only when `'bass'` is in `MY_INSTRS`**, the user's chosen instruments.
- `bassSchoolUrl(s)` finds the song's page:
  1. a **link file** on the song whose URL starts with `BASS_SCHOOL` (`https://bass.moments-cloud.workers.dev/`), or
  2. the song's **normalized title** in `BASS_SCHOOL_SONGS`, which maps to a slug. Today it holds
     `goodbye yellow brick road`, `chalalit`, `חללית`, `the final countdown` and `final countdown`.
- **A new song needs one of those two**, plus the page deployed on the site.

### Opening (`openBassSchool(s, url)`)
- It saves `sessionStorage.sc_bs_return = s.id`, then navigates in the same tab to the page URL with:
  - `?back=<Soundcheck URL without #>`: the page shows a **"‹ Soundcheck"** button that goes back there.
  - `?stems=<payload>`: see below.
- **Coming back.** If `sc_bs_return` is set, Soundcheck opens on the **Setlist** tab and reopens that song. A `pageshow`
  with `persisted` (a back/forward-cache restore) clears it, since nothing needs reopening.

### `?stems=` format (v0.339)
- `bassSchoolStems(s)` builds it:
  - **Which stems:** one stem per category, from `s.files` where `f.stem && f.type==='audio' && f.url`. Category
    `original` is sent as `other`, and the **metronome is skipped**.
  - **Volumes:** taken from the stem player's saved settings in `localStorage['sc_stem_'+s.id]` (`[{id:cat, vol, muted}]`);
    the default is `80` (= as recorded).
  - **Encoding:** JSON `{p: commonUrlPrefix, s: [[cat, urlRest, vol, muted], ...]}`, then **base64url** (no padding).
  - If the song has no stems it sends the literal string **`none`**.
- What the page does with it:
  - It accepts only URLs whose origin is **`https://firebasestorage.googleapis.com`** and drops any metronome.
  - It stores the list **per song** in its own localStorage, so opening the page directly later still plays the
    stems, and then strips the param from the address bar. `none` clears the stored list.
  - The bass level is set by **Bass 0 · 50 · 100 · 150%** buttons next to Sync. They show only if a `bass` stem exists,
    and the choice is remembered.
  - **Mixing:** one `<audio>` per stem, routed through WebAudio (`MediaElementSource → GainNode`) when a CORS test
    fetch works.
    - Gains: bass = level/100; every other stem = vol/80, or 0 if muted. Everything is scaled down so no gain
      goes past 1.
    - The lead stem drives the others: drift > 60 ms is corrected every 500 ms, and a `waiting` event triggers a full
      resync.
  - **Without CORS** it falls back to `element.volume`. **iPad ignores `element.volume`**, so the Bass buttons wouldn't
    work there.
- **Requirements on the Soundcheck side:**
  - The Storage bucket's `cors.json` must keep allowing **GET from `*`**, which it does today. Narrowing it to
    Soundcheck's own origin breaks the Bass control.
  - Stem URLs must stay Firebase Storage download URLs (with tokens). Another host would be rejected by the page and
    blocked by the site's CSP (`media-src` / `connect-src` allow only `firebasestorage.googleapis.com`).
  - If you change the payload shape, change the parser in **all three** pages too: the `const STEMS=(()=>{...})()`
    block just before `const Player=`.

### Without stems
- **The Final Countdown** plays the original recording (`public/final-countdown/song.mp3`).
- **YBR and Chalalit** play a synth of the bass at the chosen level.

## 4. Timing: beat maps

- Each page has `const AUDIO={src?, beats:[...]}`: the time in seconds of every quarter-note beat, starting at beat 1
  of the chart's first bar, plus one extra entry for the end. The marker, seeking and section playback all depend on it.
- **Sources of the timings:**
  - TFC: its `song.mp3`.
  - YBR: `Bass Work/Convert/Elton John - Goodbye Yellow Brick Road - no voice.mp3`.
  - Chalalit: `Songs - Originals/Halalit - Gazoz.mp3`. Chalalit's chart starts at bar 5 of the recording (9.88 s).
- **If a song's stems come from a different master,** the marker can be slightly ahead or behind. The page's **Sync
  ±50 ms** buttons fix that and are remembered per song.
- **Tools** in `site/tools/`:
  - `beatmap/beatmap.py MP3 EXP_JSON BPM OUT_JSON` (needs numpy and ffmpeg) is the generic tool:
    1. tracks the beats near the page BPM;
    2. builds bass chroma per beat;
    3. DTW-aligns them to the chart's expected pitch classes per bar (`*_exp.json`).
  - `*_final.json` are the maps now in the pages.
  - `audio-map/` holds the older TFC-only scripts.
- **Rule:** a recording is **only for playback timing. Never take notes from it.**

## 5. Adding a new song (end to end)

1. **Make the page.** Copy an existing page (YBR is the base; Chalalit and TFC add key per bar, `pat` levels, falls
   and a row-based brick map) into `site/public/<slug>/index.html`.
   - Set its `API` to `/api/ticks/<slug>` and give it its own localStorage prefix (`xxx2_`).
   - Add it to `public/index.html`.
2. **Transcribe** from the owner's **raw sheet images** (e.g. the pptx in `E:\Dropbox\Bass\...`), not from
   Claude-made PDFs or .mscz files, which have had mistakes.
   - Check every bar's length.
   - No tabs and no lyrics.
3. **(Optional) timing:** make an `AUDIO.beats` map with `beatmap.py` from a recording.
4. **Deploy** the site.
5. **In Soundcheck,** either add a link file to the song (URL = the page) or add its title to `BASS_SCHOOL_SONGS`.
   - Edit staging first, bump `VERSION`, add a CHANGELOG entry, then port to index with the two usual fixes.

## 6. Other page features worth knowing (user requests already built)

- **Parts tab playback:**
  - Hands-free auto-scroll that glides between 4-bar lines.
  - Tap the staff to seek; double-tap or hold Play to restart.
  - Double-clicking **Song** plays from the absolute start.
  - The PC space bar plays and pauses.
- **Settings:** a yellow-highlights switch, Sync ±50 ms, the Bass level, and a 4:3 tablet frame toggle in ⚙.

## 7. Not yet verified (as of v0.339)

- Not yet tried on real Soundcheck stems:
  - the Firebase CORS path;
  - the Access sign-in redirect keeping a long `?stems=` param;
  - the iPad Bass control.
- If the owner reports the Bass buttons doing nothing on iPad, check that the bucket CORS still allows the site's
  origin (`https://bass.moments-cloud.workers.dev`) for GET.
