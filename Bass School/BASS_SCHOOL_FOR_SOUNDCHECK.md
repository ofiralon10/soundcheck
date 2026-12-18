# Bass School — handoff for the Soundcheck project

Everything a Soundcheck session needs to know about **Bass School**, the bass player's per-song learning pages that
Soundcheck opens. Written 2026-12-11, when Soundcheck was at **v0.339** (production and staging).

---

## 0. READ FIRST: since v0.340 Bass School lives inside Soundcheck

Decided with the owner on 2026-12-12: stop adding songs to the separate Cloudflare site. Sections 1–7 below describe
that OLD site; it still works for the three songs already on it (YBR, Chalalit, The Final Countdown) and is the
fallback until their lesson files are uploaded. Everything new follows this section.

- **`bass.html`** (repo root, served by GitHub Pages beside `index.html`) is ONE page for every song: the engine once,
  no song in it. **It is generated — do not hand-edit it.** Source: `D:\Claude\Soundcheck\_local\bass-school-site\tools\soundcheck\`
  (`build.js` takes the engine from the `yaldei-hayareach` page in `public/`, applies the per-song generalisations,
  and adds `loader.js` + `prelude.js`). Run `node build.js` there; it rewrites `bass.html` here and `songs/*.bass.json`.
- **A song's lesson is data**: a file named `<anything>.bass.json` among the song's files (upload it with **+ Add** in
  the **Bass** section of the Files modal). Nothing in it is run as code or inserted as html; colours must be `#hex`.
  Shape (`v:1`): `title`, `h1`/`facts` (text segments, `{he}` Hebrew, `{b}` bold), `chordNote`, `legendOut`, `legendKey`,
  `songLevels[]`, `theme{light,dark}` (CSS variable → hex, incl. `m-<part>`/`o-<part>`), `bpm`, `firstBar`, `lastBar`,
  `half[]`, `audio{file,beats[]}`, `names[12]` (note spelling), `keys[]` (`name,tonic,sharps|flats,set[]`, optional
  `from`/`to` bars for a section in another key, `roman{}`, `deg{}`, `out{}` = this key's own words for outside notes),
  `rows[][]`, `start{mod,app}`, `bars{}`, `chords{}`, `mods{}` (same as the old pages' `MODS`), flags `padRows`,
  `introRow`, `peek`.
- **The button**: `bassSchoolUrl(s)` returns `bass.html?board=<BOARD>&song=<id>` when the song has a `.bass.json` file
  (`BASS_LESSON`), for every instrument since v0.343 (anyone without bass gets `&who=voc`). `openBassSchool` adds `?back=`; `?stems=` is sent only to the old site.
  **A new song needs no app change and no version bump.**
- **What `bass.html` does on load** (`loader.js`): Firebase compat app/auth/firestore/storage with the same config →
  the user is already signed in (same origin) → reads `boards/<board>` → finds the song → fetches the lesson file →
  takes the song's stems (`f.stem`, one per kind, no metronome, volumes from `localStorage sc_stem_<songId>`) → and the
  **original recording** = a non-stem audio file of the song whose name equals `audio.file` exactly (case-insensitive),
  e.g. `Yaldei Hayareach original.mp3`, also uploaded with + Add in the Bass section. Stems win over the recording when
  both exist (same as before). Not signed in / no lesson → a plain message.
- **Parts only (v0.347)**: `PARTS_ONLY=true` in the engine source hides the tab labels and the button into Learn, and `showTab` always opens Parts.
  Chords, Learn and Song are still there; set it to `false` and rebuild to bring them back.
- **Small speakers (v0.351)**: phone and tablet speakers play almost nothing under 250 Hz, so the bass stem was silent there, even in solo. `smallFx` adds its overtones
  (inside `makeMix`, before the level gain, so level and solo still apply). ⚙ switch, per device (`localStorage bs_small`), on by default for touch screens; it also raises the guide bass an octave.
- **Small speakers, automatic (v0.352)**: `bs_small_mode` = auto | 1 | 0. Auto: on for a touch device, off when `Out` finds earphones or Bluetooth: by a device name
  (`enumerateDevices`, only once the site may use the microphone; "Notice wired earphones too" asks for that) or by `AudioContext.outputLatency` over .13 s while playing
  (Bluetooth). A guess, not a fact the browser gives: not yet confirmed on a real tablet.
- **Upright tablet (v0.352)**: from 560 px wide (was 700) the Parts tab uses the one-screen layout; the map gets 27% of it.
- **Listen (v0.352)**: `follow.js` → features every 46 ms (12 notes + 3 bands of hits) and a map of place × tempo; `folPilot` decides what the screens are told.
  Test: `follow-test/band.py` makes a pretend band from stems (other tempo, wandering, room, noise; exact truth), `run.js` prints how far off the screens were, `skip.js` leaves
  bars out, `inpage.js` runs it on a band recording inside a Soundcheck page. Results 2026-12-13: typical error 20-70 ms; on the band's own Goodbye Yellow Brick Road recording (8 July)
  it started and stayed on the right parts from four different starting points. Weak spots: 5-10 s (sometimes more) to catch a start; parts with the same chords (it stays
  put or takes 5-10 s to believe a skipped part); needs the same key as the recording. Band recordings of 2026-07-08 play 8.8% too fast (44.1 kHz saved as 48): correct that first.
- **Rehearsal live (v0.348)**: `tools/soundcheck/live.js` + `live.css`, put at the end of `boot()` by `build.js`; `LIVE=true` in the engine switches off its own
  page turns, fading and tap-to-play. Entering hides the map and the players and draws the whole song; leaving reloads the page without `live=1`. A song change by
  the leader reloads every screen on the new song. The scroll is continuous (`frame()`), a wheel or finger scroll detaches until "Back to live".
  Test without Firebase: several frames of `bass.html?local=a/l.json&band=t&songs=a/l.json,b/l.json&cid=A&name=…&skew=3000&lag=250` (`bsLiveLocal`: wrong clock, slow network).
- **Selection and play (v0.382)**: one round green button `#ppPlay` (Player mode `sel`) plays the selection `SELR` = `{a,b}` bars (`null` = the whole song; saved as `selr` per song), once or with Loop (4 ticks each round). `#selBtn` Select → taps in the map (`mapPick`) mark the first part and stretch to the last tapped (always contiguous) → Lock; `#selAll` back to the whole song. `markRange` fades the parts outside (`.outr`). Outside Select a map tap shows that part and the next play starts there if it is inside the selection; while playing, taps outside the selection are ignored. The old Pattern / Part / Song buttons are gone.
- **Map frames (v0.389–0.393)**: one dashed outline around the whole selection (`drawSel`, an SVG `svg.selfr` inside `#plan`, rows joined into one stepped shape); the part playing (`.sel`) has a yellow–black–yellow ring. Settings → Part playing (`#mark`, `bs_mark`): `fade` (others faded, default), `frame` (black rounded frame `.pcurfr` in the notes), `marker` (frame + 20% yellow, multiply blend).
- **Mic auto-sync (v0.394)**: Player `Auto` — when playing starts and the mic permission is already granted (and no earphones on a touch device, `OUTK`), the mic and the page's own output (`au.tap` = the stems mix `out` node, or the recording's `captureStream()`) go into one ScriptProcessor; `syncLag` (pure, tested offline) finds the delay of the attacks, and three readings within 20 ms set `SY` (minus ~10–25 ms mic input). The mic stops after that, after 30 s, or on pause/stop. `#pdSync.auto` shows "Auto" + red dot. Sync menu: "Auto with the mic: on/off" (`bs_autosync`; "on" also asks for the mic).
- **Sizes (v0.375)**: the ⚙ button is called *Settings*. The map's share of the Parts tab (`bs_split`, 10–65 %, per screen shape) is set by dragging
  the line between the map and the notes (`#psplit`, double-tap = usual size; only where the map sits beside or above the notes, not on a phone).
  *Bars in a line* in Settings (`bs_nbars`): Automatic, 1, 2, 4 or 6 (`NBARS`); Automatic puts 4 bars in a line if that stays readable, and the note
  spacing stretches to fill it (`noteFit`). When the names do not all fit in the map it turns *mini* (`layPlan`, `fitNames`): sections become V1, C1…, boxes show the short name or initials.
  Chord names are drawn at the lyrics' size: Vocalist (v0.376), and on the staves at the word-under-the-clef size, with `CHX()` extra room above (v0.377).
- **Bass / Vocalist** (menu in the header, `bs_who`, remembered per device for all songs; the 🎓 button itself still shows for bass
  players only). *Bass*: a bar in the part's colour left of the clef replaces the pattern-name line, bar numbers sit on the staff right of
  the bar line, and the first word of the line's first bar stands under the clef. *Vocalist* (`renderVoc`, `vocFit`): chords, bar lines
  and the lyrics, no staff, only the Parts and Chords tabs; Hebrew runs right to left, marker included. It has its own Notes size
  (`bs_nsize` key `<shape>_voc`). Words follow the slide rules: the leaning syllable on its beat, cut with dashes only at a bar line; a word
  cut by the end of a line has its beginning repeated in grey in front of the next line.
- **Lyrics are data in the lesson**, never in `bass.html` (the repo is public): `lyrics:{dir:"rtl"|"ltr",words:[[k,[bar,16th,letters],…],…]}`, `k` = index
  of the syllable the word leans on. Made by `python _local/slide-tools/syl_slide.py "<Song>" words rtl|ltr` (→ `slide/lyric_words.json`), which `build.js` picks
  up through `FOLDER`; then copy `songs/<slug>.bass.json` to the song's `bass-school/` folder and replace the lesson file in Soundcheck.
  A lesson without `lyrics` still works: Vocalist then shows only the chords.
  Vocalist map = whole song parts only, one colour per kind (`secColor`); lines restart at song parts, not patterns (`groups()`).
  Bars per line = the largest even number that fits (`EVEN`, both views); unused bars are grey (`--empty`, 20 %). *Lyrics size* (-30…+30 %, `bs_lsize`)
  replaces *Notes size* there. While playing, the next part stops being faded 2 bars before it starts (`fadeLines`); the lyric line being sung is bold,
  and from that line's last bar the next one is bold too (`partsHead`).
  `?who=voc` (`SINGER`, `body.singer`) = anyone who doesn't play bass: always Vocalist, no Bass/Vocalist menu, no tabs (the Chords tab goes by bass patterns).
  The 0/50/100/150/S buttons (v0.345: 150 = gain 2 through a limiter, S = only the own stem) set the vocals stem in Vocalist view (`vox`) and the bass stem in Bass view (`bass`): `myStem()`, `showLevel()`.
- **Keys (v0.367)**: a lesson may hold `piano:{facts,legendKey,songLevels,rows,start,theme,bars,mods}` (not `keys`: that is the key-signature list). `?who=keys` or *Keys* in the menu; works like the drums
  (`PNO` in the engine, `ky_` prefix, `<songId>_keys.json` ticks, keys stem on the level buttons). Drawn by `renderKeys`: treble + bass staff at real pitch, two voices per hand.
  Bar format: `right hand ; its second voice | left hand`, tokens `F#3+B3+D#4:4` (16ths), `~` tied, `^` rolled, `r:2` rest; every voice must fill the bar (build.js checks).
  Source: `tools/soundcheck/keys/<slug>.json`, made by `tools/keys-<slug>/make.py`. First song: Yellow, read from the owner's piano sheet (an arrangement: guitars in the right hand, bass line in the left).
- **Drums (v0.344)**: a lesson may hold `drums:{facts,legendKey,songLevels,rows,start,theme,bars,mods}`; then the header menu also offers *Drums*. In that mode
  (`BS_WHO`, `DRUM`, `body.drum`) `prelude.js` puts `D.drums` in the place of the bass part, so the whole engine runs on it; changing to or from Drums reloads the page.
  Bar tokens are strokes, letters together = hit together: `K` kick, `S` snare, `X` cross-stick, `T` `M` `F` toms, `H` closed hat, `O` open hat, `P` foot hat, `R` ride, `C` crash (`KSO:2`).
  A level can be `{keep:"KS"}` (only those strokes) with `map:{O:"H"}` (played on another one), so levels come from the real bars;
  `grid:2` thins the cymbals to every 8th (4 = quarters). `drums.swing:[0,.333,.5,.833]` = where the four 16ths of a beat fall in the guide's sound (notes stay straight). Drawn by `renderDrums` (one voice, stems up; chord names in a row above the beams and the first word under the clef, like the bass staff, v0.350).
  No Chords tab, highlights or labels. Own place and ticks (`…_dr_`, `<songId>_drums.json`), shared Sync. Level buttons set the drums stem.
  `?who=drums` = a drummer without bass: always the drums, no menu (v0.346); a lesson without `drums` then shows only the lyrics.
  Source: `tools/soundcheck/drums/<slug>.json`, picked up by `build.js`; Yellow's was read from its drums stem by `tools/drums-yellow/` (`feat.py`, `pat.py`, `cym.py`, `make.py`). The other five
  (Al Kav Hazinuk, Hakol Mevina, I'm Still Standing, Mefaneh Makom, Yaldei Hayareach) come from `tools/drums/`: `feat.py <slug>` → `parts.py` (strokes) → `make.py` (texts, levels); `check.py` compares with the stem.
- **Ticks** ("I can play this level") save to Storage at `bassticks/<uid>/<board>_<songId>.json` (the existing storage
  rules allow any signed-in user; no rule change), and to `localStorage` under `bs_<board>_<songId>_`. Ticks made on
  the old Cloudflare site do not carry over.
- **Testing without Firebase**: serve a folder holding `bass.html` and open
  `bass.html?local=<path>/x.bass.json` on localhost (a `song.mp3` beside the json is the recording).
- **Adding a song now**: write the song's data the same way as before (section 5 of this file: bars, chords, parts,
  beat map) — today that still means making a page under `public/<slug>/` from the newest one and adding it to `SONGS`
  in `build.js`, which converts it to `<slug>.bass.json`. Then upload the json (and the recording, if the lesson names
  one) to the song's Bass section. Do not deploy the Cloudflare site for it.
- **Checked 2026-12-12 (locally)**: for all four songs the new page gives exactly the same notes at every level and the
  same "why" text for every note as the old pages; plan, staff (sharp and flat key signatures), chords and song tabs
  render; the recording plays. **Not yet checked on the real site**: sign-in, reading the board, stems, ticks saving.
- Ready-to-upload files: `D:\Claude\Soundcheck\_local\songs\<Song>\bass-school\`.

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
| Source | `D:\Claude\Soundcheck\_local\bass-school-site` (has its own `README.md`) |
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
