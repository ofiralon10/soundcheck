# Soundcheck — project guide for Claude Code

Soundcheck is a mobile-first web app a 5-piece band uses to prepare for concerts:
track per-instrument song readiness, plan rehearsals, and collaborate in real time.
The owner works almost entirely from a phone, which drives many UX and deploy choices.

## Architecture (read this first)

- **Single-file apps. No build step, no bundler.** The entire app is one HTML file
  containing a `<script type="text/babel">` block with React written in JSX, transpiled
  **in the browser** by Babel Standalone (loaded from a CDN). There is no `npm run build`.
- Two files in the repo root:
  - `staging.html` — the **development frontier**. All new work goes here first.
  - `index.html` — **production** (GitHub Pages serves it). Only port changes here after
    they've been tested on staging.
- **Backend: Firebase** (compat SDK via CDN script tags):
  - Auth: **Google** sign-in (popup, redirect if blocked; v0.374), with passwordless **email-link** kept as a fallback.
  - Firestore: each band is ONE document at `boards/{bandId}` holding the whole app state.
  - Storage: cover art / band art / attachments, namespaced by board id.
- Deployed via **GitHub Pages**. Deploy = commit the updated file (the owner often does this
  by uploading the file through the GitHub web UI from a phone, or via `git push`).

## How to verify changes (there are no unit tests)

You cannot run Firebase locally. To check a change before handing it off:

1. **Syntax/JSX check** — extract the babel block and transpile it. This catches the
   vast majority of breakage:
   ```bash
   node -e "const b=require('@babel/core');const h=require('fs').readFileSync('staging.html','utf8');const s=h.match(/<script type=\"text\/babel\">([\s\S]*?)<\/script>/)[1];try{b.transformSync(s,{presets:['@babel/preset-react']});console.log('OK')}catch(e){console.log('ERR',e.message)}"
   ```
   (Install once: `npm i --no-save @babel/core @babel/preset-react`.)
2. **Logic check** — for pure functions (ordering, voting tallies, migrations), replicate
   them in a small `node -e` script and assert expected outputs.
3. **Real test** — only happens on the deployed **staging URL** in a browser, signed in.

## Conventions (always follow)

- **Versioning.** There's a `const VERSION='x.yyy'` near the top of the script, rendered next
  to the SOUNDCHECK wordmark. **Every change bumps the right-hand number by 1** (0.103 → 0.104).
  Never change the left-hand number unless explicitly told. The owner uses the on-screen version
  to confirm a deploy landed. Current version: **0.403**.
  **This session ports to BOTH staging.html and index.html by default** (owner's standing
  request); still apply the two index.html fixes below on every port.
- **Edit staging.html first.** Don't touch `index.html` until the owner asks to port a tested change.
- **Porting to index.html:** `cp staging.html index.html`, then apply two fixes in index.html:
  1. Change `/staging/i.test(location.pathname)` → `/staging\.html/i.test(location.pathname)`
  2. Add `last!=='staging' &&` guard in the localStorage board restore line
  These prevent index.html from auto-selecting the staging board.
- **Single big file** (~2300+ lines). When editing, keep `str_replace` targets unique; re-read a
  region before editing it again.
- **State doc shape** (`boards/{bandId}`): `band`, `bandArt`, `shows[]` (replaces old `concert`),
  `members` (per instrument: keys/drums/guitar/bass/vocals), `songs[]`, `rehearsals[]`,
  `activity[]`, `album[]`, `access`, `memberEmails`, `_rev`, `_updatedAt`.
  AI-manager fields: `managerGuidelines` (owner's standing guidelines string),
  `managerChatAllow` (emails allowed to chat + see the Admin tab), `telegramBot`
  (this band's bot username), `managerPlan` (`{summary, sessions[], updatedAt}` shown
  in the Admin plan panel), `managerAutoPilot` (owner toggle: when true the twice-daily
  `managerSweep` function proactively reviews this band and acts).
  Each show: `{id, name, date, venue, setlist[], readinessHistory[]}`.
  Each setlist entry: `{songId, parts:{}, guests:[], encore, excluded}`.
  Each rehearsal: `{id, showId, date, duration, location, notes, focusLearn[], focusPractice[],
  attendance:{}, apprReset, coveredSongs[], proposal, done}`. `attendance` is per-participant
  (`instrumentId` or `g:GuestName` → `'yes'|'no'|'maybe'`; legacy `true` = yes, absent = unanswered).
  `apprReset` marks that migrate() cleared old approvals once.
  `proposal` (time-change) = `{id, by, ts, options:[{id, date, attendance:{}}]}` — MULTIPLE candidate
  times, each with its own per-player attendance (v0.334). migrate() converts old single-time
  proposals (`{date, attendance}`) to one option; an empty options list ⇒ `proposal=null`.
  Each song: `{id, title, artist, cover, files[], notes, duration, songKey, tempo, zoomPlans}`.
  Each file: `{id, name, kind:'upload'|'link', url, path, size, type, cat, stem?, by?, ver?,
  srcName?, sync?, ann?}`. `stem:true` marks true stem files (from Get Stems); `ver`/`srcName` track
  file versions from Setlist Files Update; `sync` (seconds) is the trim/offset on stem-rec files.
  `ann` = `{path, url, w, h}`, a transparent-PNG freehand-drawing overlay for an image slide
  (see Practice slide drawing).
  `song.zoomPlans` = per-section, per-device zoom keyframes (see Practice slide section).
  `defaultState()` creates it; `migrate()` defaults/normalizes on every load —
  **add new fields' defaults to `migrate()`** so old docs don't break.
- **Saves** overwrite the whole doc (`boardRef.set(...)`), last-write-wins, real-time synced.
- **Songs are per band, never shared between bands.**
- Mobile-first: forms scroll above the keyboard; touch-friendly controls. Drag-and-drop for reorder
  on desktop, up/down arrows always available on mobile.
- **Hebrew/RTL text**: song titles, artist names, and reorder titles use `direction:ltr` CSS to force
  left-alignment. The Unicode bidi algorithm alone is not enough — `dir="auto"` still right-aligns
  Hebrew text in flex layouts. Use `direction:ltr` on the element's CSS class.
- **Changelog**: update the `CHANGELOG` object with entries for each version that ships to production.
  The "What's New" modal shows on first load when version changes.

## Tabs & components (staging.html, v0.328)

**Tab bar order**: Stage · Setlist · Rehearsals · **Admin** · Shows · **Library** · Gallery · Setup · **Help**.
On phones only the first 4 show inline; the rest fold into a "More" (…) sheet (`TabBar`,
overflow via `useWide(760)`). The **Admin tab** (see "AI Manager" section) is gated to the
manager-chat allowlist; **Help** (see below) is public.
The **Admin tab** (see "AI Manager" section below) is gated to the manager-chat
allowlist (owner + `managerChatAllow` emails); everyone else does not see it.

### Stage tab
- Show-readiness dashboard: overall %, tick visualization, song count, ready count, set length.
- **Player readiness**: per-instrument progress bars. **Tapping an instrument row opens a bulk-update
  modal** listing all active songs with inline `StatusPills` for that instrument — allows mass status
  updates without opening songs individually. Layout: song name + artist on one line (LTR forced),
  pills below.
- **Next rehearsal** card with time range (e.g. "9:00 PM–11:00 PM"), live indicator, and the
  shared rich focus-song view (`FocusTags`: one song per line, cover art + name, Practice above
  Learn, each group in a rounded box outlined in its color). Tapping a focus song navigates to it.
  Card shows an `ApprovalBadge` next to the date (green ✓ all can attend / red ✕ someone can't /
  red ! answers pending) and an `AttendanceAnswer` button beside "Propose new time" to answer your
  own attendance (marks your `MY_INSTRS`) via the shared `AttPop` ✓/?/✕ picker.
- **Readiness graph**: SVG line chart of overall readiness over 52 weeks. Data stored in
  `readinessHistory[]` as `{d:'YYYY-MM-DD', v:0-100}`, one point per day, capped at 365.
  Seeded on first `migrate()` when history is empty and songs exist.
- `RehearsalProposal` for proposing time changes with thumbs up/down voting.
- **Launch / band selection → Setlist tab** (v0.366; was Stage). Returning from the 🎓 school page goes back to the tab it was opened
  from (`sc_bs_return` = `{id,tab}` in sessionStorage, read once by `bassSchoolReturn()`), with that song open on the Setlist.

### Setlist tab
- Song list with cover art thumbnails, readiness progress bars, per-instrument status cells.
- **Responsive master-detail layout** on wide screens (≥900px via `useWide()` hook): left panel shows
  compact song rows, right panel shows the selected song's full detail.
- On mobile, only one song is open at a time; selecting a song closes others and scrolls it into view.
- **Scroll position**: uses `window.scrollTo()` with measured `.topbar` height to position songs just
  below the sticky header (not `scrollIntoView` which gets hidden behind it).
- **Drag-and-drop reorder** (HTML5 DnD API) plus up/down arrow buttons. Drag states: `.dragging`,
  `.drop-above`, `.drop-below`.
- **Setlist toolbar** wrapped in `.setlist-ctrl` bordered container with reorder toggle and instrument
  filter chips.
- Songs and toolbar have `2px solid rgba(255,255,255,.18)` borders for visual separation.
- Cover art: small thumbnail always visible; click it when song is open to toggle a larger edit view
  with replace/remove options.
- **Song row badges**: file count centered on file icon, song order index in rounded square,
  rehearsal count badge on cover art corner.
- **Encore marking** with `★ Enc` pill.
- **Add songs from a list (v0.337)**: "+ From list" in the add-bar opens `SongListImporter`. Paste
  one `Title – Artist` per line (`SLI_SEP` accepts en/em dash, hyphen, tab, pipe, or 2+ spaces).
  Each line is looked up on the **iTunes Search API** (free, keyless, CORS-friendly — runs in the
  browser; `country=IL` when the line has Hebrew) for cover art (`artworkUrl100` → 600x600 URL,
  stored directly in `song.cover`, no Storage upload), artist and length (`trackTimeMillis` → minutes,
  1 decimal). `sliScore` ranks candidates (exact title/artist first; live/karaoke/remix penalized);
  a per-row `<select>` lets the user pick another. **The user's own title is kept** (iTunes titles
  carry "(Remastered)" noise). Lookups are paced **3.2s apart** — iTunes allows ~20 searches/min —
  with a progress bar; Cancel/unmount stops the loop (`aliveRef`). Rows whose title already exists in
  the library are marked `exists` and linked into the show (not duplicated). `addSongsBulk` commits
  the whole batch in **one** `update` (one save, one activity line).
- **Practice button**: per-song play icon colored by stem availability (red=none, yellow=partial,
  green=all 6 core stems). Opens the stem player.
- **Band recording** (whole-band mic, `recState`/`recTime`) moved OFF the song row INTO the practice
  transport (v0.314): a white **REC** button right of Stop. Tap → same confirm dialog; on start the
  dialog closes, the button shows the running time, the doc stays fully usable; tap again → stop →
  save/discard. The full-screen `.rec-overlay` only shows when recording started outside practice
  (`recState && !stemOpen`).
- Guests: up to `MAX_GUESTS` per song with name and status.

### File management (Files modal)
- Opened via "Access Files" button on each song.
- **Filtered view**: shows only sections relevant to the user — **Slide**, **Recordings**,
  **My Stem Recordings**, and sections matching the user's chosen instruments (`MY_INSTRS`).
  "Other" section only appears if the user has "other" selected (or no instrument is set).
- **File categories** (`FILE_CATS`): Slide, Vocals, Drums, Bass, Guitar, Keys, Other.
  Files have `cat` field. Old files with `cat:'original'` map to `'other'`.
- **Per-section Add button** for uploading files to a specific category.
- **Recordings section**: appears right after Slide, shows files matching `/recording/i` in name.
  Has inline Record button.
- **Get Stems button**: accepts multiple audio files or a zip. Auto-categorizes by filename
  using `stemCatFromName()` (detects vocals/drums/bass/guitar/keys/metronome/click/tick).
  Files renamed to `[song title] [Instrument] stem.[ext]`.
  - Re-uploading stems **replaces** existing files for the same category (old storage deleted).
  - Progress bar shown during upload with count (e.g. "3 / 6 stems").
  - Success/failure message on completion.
  - Progress bar also visible on the song row when Files modal is closed (background upload).
  - Button color: green (all 6 core stems), yellow (partial), red (none).
- **Practice button** in Files modal header — jumps to stem player. Colored same as stem availability.
- **My Stem Recordings section**: shows files with `cat:'stem-rec'` and `by:MY_NAME`. Only
  visible to the recording author. Play button opens stem-rec playback mode. Appears above
  the Get Stems button.
- **File rows (v0.254)**: extracted into one `fileRow(f, onOpen)` helper used by all sections.
  Tapping the badges + name **opens/plays** the file; a single **⋯** button reveals a menu with
  **Rename / Download / Share / Delete** (inline delete confirm). `shareFile(f)` = native file
  share (fetch blob → `navigator.share({files})`) → URL share → clipboard.
- **Version badge (v0.241)**: each file shows `vNN` left of its type badge (`f.ver||0`, 2-digit).
  Setlist Files Update bumps `ver` when the same source filename replaces a category's file, and
  resets to 0 for a different source file.
- **Known bug fixed (v0.159)**: `e.target.files` is a FileList reference — must copy to array
  via `Array.from()` before clearing input with `e.target.value=''`, or the FileList empties.

### Setlist Files Update (v0.234+, removable feature)
- **"Setlist Files" button** on the setlist toolbar (right side). Prompts for a **folder**
  (`webkitdirectory`) with **one subfolder per song**, and bulk-updates each song's files.
- Self-contained + easy to remove: `SFU_*` helpers block near `loadScript`, plus the button /
  hidden input / `runSetlistFilesUpdate` / `sfuModal` in `Setlist()`. Toggle `SFU_ENABLED`.
- **Fuzzy folder→song matching** (`sfuScore`): the folder's tokens must contain the song's title
  tokens (extra words like the artist are ignored), tolerant of punctuation/spacing/small typos
  (`sfuLev`) and run-together titles. Greedy best-score assignment; each folder/song used once.
  A subfolder literally named "Ignore" is skipped.
- **Category by leading `[Tag]` prefix** (`sfuCatFromName`): `[Slide] [Bass] [Vocals] [Guitar]
  [Keys] [Drums]` (also `[Other]`). `[Ignore]` skips the file; no/unknown tag skips it.
- **Conversion** (`sfuFileToBlob`): JPEG as-is; PNG/WebP/GIF/BMP → JPEG; **PDF → one tall JPEG**
  (pages concatenated) via PDF.js loaded lazily from CDN; audio uploaded as-is. **PPT/PPTX are
  NOT converted in-browser** (rendering was poor — dropped v0.240); they're skipped with a message
  to convert to PDF first (see `tools/pptx2pdf.py`).
- **Dedup by size**: if an existing file in the same category has identical byte size, it's kept.
  Otherwise the category's file is replaced (old storage deleted). Per-file feedback modal.

### Stem player (Practice mode)
- **Multi-stem audio player** with 7 channels: Vocals, Drums, Bass, Keys, Guitar, Other, Metronome.
- Plays with plain `Audio` elements + `.volume` for mixing. **Only loads real stem files**
  (`f.stem===true`, from Get Stems) — NOT band/other recordings (v0.249 fix; a recording saved to
  `cat:'other'` used to leak into the Other channel). CORS is configured on the bucket
  (`gsutil cors set cors.json gs://soundcheck-1f16b.firebasestorage.app`) so `fetch()` works for
  the Share/mix feature and for the recording player's Web Audio decode.
- **Channel modes (v0.208)**: each channel box has three mutually-exclusive buttons — **Mute**,
  **Solo**, **Custom**. The volume slider only appears in Custom mode; otherwise the channel plays
  at its default level (80% practice; 100%/70% for My Stem/Backing). Boxes are a compact grid
  (icon + Mute/Solo/Custom on one row).
- **Metronome**: detected from filename (metronome/click/tick), muted by default, not counted toward
  stem availability. Greyed out when no file loaded.
- **Transport bar** (`.stem-btns`, SVG/icon buttons): ▶/⏸ play-pause, ■ **Stop**, white **REC**
  (band recording), **Files** toggle, **⛶ positions**, **✎ draw**, **⚙ CONFIG**, **🎙 sb-rec**
  (stem recording — distinct from band REC). **v0.317/0.318**: single **horizontally-scrollable**
  row (`flex-wrap:nowrap; overflow-x:auto`) with wider buttons; on wide screens (≥900px) buttons
  `flex:1` to fill the bar (no scroll). The zoom **Set/Clear/Cancel** popover (`.zoom-menu`) is
  rendered at the `.stem-transport` level (above the bar) so overflow scroll doesn't clip it.
- **Config persistence**: saved per song in `localStorage` `sc_stem_[songId]` (practice) and
  `sc_stemrec_[songId]` (StemRec Player), including the `custom` flag.
- **Stale closure fix (v0.200)**: `stemApplyMix` reads `stemChansRef` (always-current ref) not the
  `stemChans` closure. The `useEffect` on `stemChans` updates the ref, reapplies the mix, and
  persists to the right localStorage key (skipped while recording / restoring).

### Practice slide + file toggle + zoom plans
- **Files toggle** (v0.245): cycles which file is shown above the bar — the **Slide** first, then
  any viewable (image/PDF) files in the user's own instrument sections (`viewFiles`). Button shows
  the current section + `N/M`. `curView` drives the practice-full content.
- **Slide area** (`.practice-full`, z-59; player bar z-60): bounded to exactly the area above the
  bar — the bar height is measured (`stemBarH` via ResizeObserver) and the slide fills the rest.
  Images preferred over PDF; PDF on mobile uses Google Docs Viewer (mobile can't inline PDFs).
- **`SlideViewer`** — pinch/drag + Ctrl-scroll zoom/pan. Also drives the zoom-position plan:
  - `applyRef` imperatively applies a stored view (normalized to container so it survives
    resize/file replacement); `captureRef` returns the current view; `onTap(dir)` fires on **click**
    (v0.260 — the canonical tap for mouse+touch; the old touchend handler was unreliable on mobile).
  - **Tap right half of the slide → next position, left half → previous** (cyclic).
- **Zoom/pan plan (positions)**: per shown FILE, keyed by **section** then **device**:
  `song.zoomPlans = { [section]: { wide:[{t,scale,nx,ny}], narrow:[...] } }` (v0.247/0.229).
  Sections: slide/vocals/keys/etc; device = `useWide()` wide/narrow. The ⛶ button opens a
  **Set / Clear / Cancel** popover: **Set** captures the current view at the playhead time; during
  playback the view snaps to the latest keyframe whose time has passed (only on an actual crossing,
  so manual taps persist). Opening a file that has positions starts on its **first** position
  (v0.250). Plans survive file replacement (keyed by section) and are separate per phone/tablet.

### Practice slide freehand drawing (v0.293)
- **Draw on image slides** (not PDFs — a canvas can't align to the PDF iframe). A **pencil button**
  in the transport bar toggles draw mode; a floating `.draw-bar` gives pen (color+thickness dialog:
  6 colors, 1–24px), **Undo**, **Clear**, **Save**, **Done**.
- `DrawSlide` renders the `<img>` + an overlaid `<canvas>` at the image's natural resolution, laid
  out at the fitted display size inside `SlideViewer`, so strokes ride the same zoom/pan transform.
  While drawing, `SlideViewer` gets `drawMode` (locks pan/zoom + tap-switch) and the canvas captures
  pointer events. Strokes stored in canvas-pixel space; pen width scaled by current zoom.
- **Save** exports a transparent PNG to `files/{BOARD}/{fileId}-annotation.png` and stores
  `file.ann={path,url,w,h}` on the song file; it reloads as the base layer next time so drawings
  persist and stack. **Clear** deletes the storage object + `file.ann`.

### Stem recording (v0.187+, heavily reworked through v0.260)
- **Record your part over backing stems.** Flow: `startStemRec` (prepare) → dialog → GO
  (`beginStemRec`, a direct gesture) → REC → save/discard. States: `preparing`/`ready`/`recording`.
- **Backing = one pre-rendered mix.** The backing stems are fetched (cached per song,
  `stemRecBufCacheRef`, prefetched when the dialog opens), the count-in beeps + stems are
  **offline-rendered** into a single WAV, and played via a blob-src `<audio>` element (`out`).
  The user's own instruments are simply **never scheduled**, so they can't be heard (v0.216).
- **Mic chain** (Web Audio): `getUserMedia` (EC per headphone toggle, NS off, AGC off) → highpass
  90 Hz → gain 2.5× → compressor (−24 dB, 4:1) → limiter (−2 dB, 20:1) → `MediaStreamDestination` →
  MediaRecorder (256 kbps). An AnalyserNode taps the chain for the **MIC level meter** shown in the
  REC bar (green/amber/red).
- **Headphones toggle** (`sc_rec_hp`): with headphones, echo-cancellation is OFF and the count-in
  beeps continue through the Ta beats (help keep the pulse; they play in the ears, not the mic).
  Without headphones, EC is ON (removes speaker bleed) and the Ta beats are silent.
- **Volume during recording (v0.260)**: while the mic is open the OS is in *communication* audio
  mode and the volume keys control that stream — a standalone media element ignores them. So `out`
  is routed **through the recording AudioContext** (`createMediaElementSource → gain →
  actx.destination`), which rides the same stream, restoring phone-button volume control.
- **Backing loudness (v0.336)**: that same voice/communication mode **attenuates our output**, so the
  backing sounded far quieter than in practice and the volume keys couldn't fix it. Two levers:
  (1) the rendered mix's **stem region (≥ `R_LEAD`) is peak-normalized to 0.98** (up or down — also
  tames a hot sum before the WAV clips; beeps keep their fixed level), and (2) the element chain is
  now `createMediaElementSource → outGain → limiter → destination` where `outGain` is the user's
  **BACKING boost** slider (1–4×, default 2, `localStorage sc_rec_backvol`, live via
  `stemRecBackGainRef`) and the limiter (−1 dB, 20:1) stops it clipping. Shown in the Ready dialog
  and the REC bar. The OS attenuation itself can't be undone from a browser.
- **REC timer counts SONG time only (v0.336)**: the interval follows `out.currentTime − R_LEAD`
  (0:00 through the count-in beeps and the silent Ta beats, counting from when the stems enter),
  with a `stemRecPhase` hint (`count` → `ta` → `song`). `onstop` clears the timer **before**
  `out.src=''` so a late tick can't zero the "N recorded" length.
- **Sync via "Ta" calibration** — THE key mechanism, since output latency (esp. Bluetooth,
  ~300–450 ms) cannot be measured from clocks:
  - Count-in: **4 beeps** (beats 1–4, `BEAT=0.75s`), the user answers **"Ta" on beats 5–8**, stems
    enter on beat 9 (`R_LEAD=B0+8*BEAT`). The voice reaches the mic directly regardless of output
    path, so the Ta lateness *is* the output delay the user hears.
  - Detection collects **all** voice onsets in the Ta region (live via a ScriptProcessor on the mic
    graph; offline from the decoded take as fallback) and finds the single **global time-shift**
    (`matchTaShift`, searched over `[-0.10,+0.65]s`) that best aligns them to the expected grid.
    **DO NOT go back to per-beat windows** — with a 0.5 s grid a ~one-beat delay aliased into the
    next beat and read as ~0 ms (the long-standing "add 300–400 ms manually" bug, fixed v0.257).
  - Priority: live Ta → offline Ta → remembered calibration (`sc_sync_out`) → clock estimate.
- **Save trims + re-encodes to MP3** (`uploadStemRec`): the measured `sync` count-in lead is trimmed
  off the take and it's re-encoded to 128 kbps MP3 via lamejs, so the saved stem **starts at song
  time 0** (`sync:0`) and is properly seekable. Falls back to the raw blob + a stored `sync` offset.
- **Mix state preservation** (`stemRecPreMixRef` + `stemRecRestoreMix`): the pre-recording mix is
  restored on every exit path (save/discard/blocked/error) — otherwise the force-mute persisted.
- **File storage**: `cat:'stem-rec'`, `by:MY_NAME`, `sync`. Path `files/{BOARD}/{fid}-stemrec.{ext}`.

### StemRec Player (`stemRecPlayback` state)
- Opened from "My Stem Recordings" Play. Separate config/persistence from the practice Stem Player.
- **Two channels only** (v0.206): **My Stem** (the recording, 100%) + **Backing** (all other stems
  grouped under one volume/mute/solo control, 70%). `stemChanAudioKeys` maps the Backing channel to
  every non-user audio element.
- Transport: play/pause, stop, CONFIG, **Share** (no Rec/Files/Zoom). A **SYNC ±50ms nudge** row
  (when CONFIG open) lets the user fine-tune alignment; the nudge is saved back onto the file's
  `sync` (debounced) so it sticks. Recorded stem is offset by `sync` so it aligns with the backing.
- **Share/mix**: two-phase — "Share" offline-mixes active channels to MP3 (128 kbps via lamejs; WAV
  fallback), then "Send" triggers the native share sheet / download. Two phases because
  `navigator.share()` needs a direct gesture, lost after async mixing.

### Recording audio player (Web Audio for webm)
- Band/stem recordings are **cue-less MediaRecorder webm** blobs: an `<audio>` element can't seek
  them (silence after a jump) and reports `duration=Infinity`. So `openPlayer` **decodes webm/ogg
  recordings into an AudioBuffer and plays via Web Audio** (BufferSource + gain) for accurate
  duration and reliable seeking (`waRef`). Other formats keep the `<audio>` element path (with a
  force-duration seek-to-end trick for any Infinity-duration file).

### Shows tab (v0.177+)
- **Multi-show support**: each band can have multiple shows (concerts). Shows replace the old
  single `state.concert` object.
- Show cards display: name, date, venue, song count, overall readiness %, cover art grid of
  song covers (non-excluded).
- **Tap-to-reveal art buttons**: Change Art / Remove Art only shown when art area is tapped.
- **Clone show** (v0.184): clone from an existing show with updated date/venue. Copies setlist
  with fresh `parts` (all `todo`), carries over art URL.
- **Delete show**: requires confirmation dialog.
- **Show selector**: compact dropdown in Stage and Setlist tabs for switching active show.
- Each show has its own setlist with per-song `parts`, `guests`, `encore`, `excluded`.
- `state.shows[]` array, each with `{id, name, date, venue, setlist[], readinessHistory[]}`.

### Back button handling (v0.186+)
- **Global `backHandlers` registry**: modals/overlays register close functions via
  `useBackHandler(active, closeFn)` hook.
- Phone back button closes the topmost modal instead of exiting the app.
- If no modal is open, single back does nothing; double-tap fast exits the app.
- `window.addEventListener('popstate', ...)` manages the handler stack and `history.pushState`.

### Instrument system
- 5 core instruments: keys (#8B7CF6), drums (#F2545B), guitar (#F4A93C), bass (#2DD4BF),
  vocals (#EC6FA9).
- **"Other" instrument**: treble clef icon, light blue (#5BC0EB). Available in instrument picker
  and prompt. When selected, Files modal shows the Other file section.
- **Metronome**: metronome icon (triangular body with pendulum), grey (#948FA6).
- **Multi-instrument selection** (v0.179+): users can pick multiple instruments (e.g. Vocals + Keys).
  `MY_INSTRS` is an array stored comma-separated in `localStorage` key `sc_instr`. Single values
  from old versions still work. `isMyInstr(id)` returns true if no instruments set OR if id is in
  the array. Files modal shows sections for all selected instruments.
- `ICON` object holds SVG paths for each instrument (including `other` and `metronome`).
- `InstrIcon({id, size})` — renders plain SVG icon.
- `InstrBadge({id, size})` — renders icon in colored circle with inner ring.
- `InstrPicker` — header dropdown that toggles instruments on/off (selected = transparent-white
  highlight). Header button grows to fit icons; on mobile with >2 selected it shows a layers icon +
  count. Has a × close button.
- Instrument prompt appears on first use (after changelog dismiss) if no instrument set.

### Tablet frame simulation (v0.224)
- On a **desktop** (fine pointer + screen ≥1024px) the whole app auto-renders inside a **4:3
  landscape tablet frame (1440×1080)**, scaled to fit, so PC testing matches the tablet. Real
  phones/tablets render natively. The scaling `transform` is on an **outer `.simframe` wrapper**,
  with `#root` a plain scroll container inside — putting the transform on `#root` itself made its
  `position:fixed` bars scroll with content. Override via URL: `?tablet=land|port|off`.

### Rehearsals tab
- Upcoming/done split. Scheduling with date-time, duration, location, notes.
- **Bulk repeats**: weekly or biweekly, 2–12 sessions.
- **Duration**: stored as decimal hours (e.g. `'2'` = 2h). Rendered with `fmtDuration()`.
- **Time range display**: shows start–end (e.g. "9:00 PM–11:00 PM") via `fmtTimeRange(iso, dur)`.
- **Edit button**: on upcoming rehearsals, opens inline form to update date/time, duration, location.
- **Live indicator**: `isRehLive(r)` checks if current time is within the rehearsal window. Shows
  pulsing dot and "Rehearsal in progress" text. Card gets `.live` class.
- **Mark done flow**: opens modal listing all non-excluded songs as checkboxes to mark which were
  actually covered. Stores `coveredSongs[]` array on the rehearsal.
- **Cancel vs Delete (v0.334)**: an **upcoming** rehearsal shows a **Cancel** button beside Mark done
  (top row) — "it won't happen", removes it after a single confirm (`confirmDel==='cancel'` → `doCancel`;
  nothing was covered so nothing is lost). The bottom **Delete** button now shows only on **done**
  rehearsals, keeping the v0.329 two-step confirm ("⚠️ marked done", warns it drops the covered-song
  record). All three dialogs share the `confirmDel` state (`'cancel'|'first'|'second'`), `done-modal`/
  `done-panel` styling, back-button aware.
- **Song rehearsal count**: `songRehCount(songId, rehearsals)` counts how many done rehearsals covered
  that song. Shown as `N×` badge on song rows.
- Focus songs: Practice/Learn split with `FocusPicker` and `FocusTags`. `FocusTags` renders the
  shared rich view (one song per line, cover art + name; each group boxed in its color) used on
  both Stage and Rehearsals (v0.295).
- **Attendance** per instrument + guests, four-state: tap a player chip → `AttPop` picker
  (✓ can attend / ? maybe / ✕ can't / — clear). Chip shows a corner badge. Helpers: `attState(v)`
  normalizes `'yes'|'no'|'maybe'|'none'` (legacy `true`→yes), `attLabel`, `attGlyph`,
  `rehAllApproved`, `rehAnyDeclined`. Shared `AttendanceChips` component (used by RehCard + the
  time-proposal). **You can only edit your OWN instrument(s)** (`MY_INSTRS`); others are read-only
  (`.ro`); guests editable by anyone (v0.321).
- `RehearsalProposal` (time-change) supports **multiple candidate times** (v0.334). Each option shows
  its date/time, the four-state attendance chips (per option, with a "N/5 can" tally), **Accept this
  time** (moves the rehearsal to that option, carries its answers over, clears the proposal) and
  **Remove** (drops that option; the last one removed clears the proposal). **+ Add another time**
  appends an option; **Delete all** clears the whole proposal. `r.proposal.options[]` is the model;
  migrate() upgrades old single-time proposals. Takes a `state` prop; used on Rehearsals + Stage.
- **Edit rehearsal**: while editing, the card header shows **Save/Cancel** instead of Edit/Mark done.
- **NeededDocs** section (rehearsal cards + plan sessions): lists only what each focus song is
  **missing** (red ✕ Slide / Stems); a song with everything, and the whole section when nothing is
  missing, are hidden. Deterministic (reads the song's files), independent of the manager's text.

### Help tab + guided tours (v0.301+)
- **"Show me how to…" walkthroughs.** `HELP_TOURS` lists cards; each starts a tour built by
  `buildTour(id, opts, state)` (opts.songId chosen via a picker). Tours: `practice` (full player),
  `record` (band-over-backing record + share), `instrfile` (add an instrument image, zoom positions,
  switch files, draw).
- **`Coach` overlay** (portaled to `document.body` so it escapes the tablet-frame CSS transform):
  each step has `{tab, sel, text, event?, needEnabled?, info?}`. It navigates to `tab`, finds the
  live element by `sel` (many carry a `data-coach` attr), dims everything with 4 blocker panels
  leaving ONLY the target exposed, arrows at it, and advances when the target fires its real event
  (`click`, or `change` for the slider). **`info:true`** steps are non-blocking floating "Next ▸"
  cards for gesture actions (pinch-zoom, draw) — with a "–" that collapses to a "Show guide" pill.
- Tagged controls carry `data-coach` (e.g. `practice-<id>`, `files-<id>`, `addfile-<cat>`,
  `zoom-set`, `draw-save`, `draw-clear`, `rec-start/go/stop/save`, `stem-close`, `chmute-<id>` etc.).

### Library tab (v0.396, reworked v0.399)
- **Storage (v0.402): each library song is its own Firestore record at `boards/{bandId}/library/{entryId}`** — NOT in the band doc
  (1 MiB doc limit + whole-doc saves). `useLibraryDocs()` subscribes; `libPut(entry)`/`libDel(id)` write one record; the music book
  writes the touched records in one batch. `state.library` only holds pre-v0.402 entries: the Library tab copies them into records
  (batch, merge) and only then removes them from the band doc. `deleteBandDoc` deletes the library records too. Rules: members
  read, owners/editors write (`match /library/{entryId}` inside `boards/{bandId}`, uses `get()` of the band doc).
- The band's **own catalogue of songs, separate from the setlists** (never touches `state.songs`). Entries
  `{id, kind:'song', title, artist, album, tags[], notes, files[], by, ts}`; each file `{id, kind:'upload'|'link', name, url, path, size,
  mime, ftype, book?{name,from,to}}` where `ftype` is the file's type (Piano, Guitar, Lead sheet… free text, `LIB_FTYPES` suggestions).
  `libEntryNorm` (used by `migrate()`) turns v0.396 link/file/note items into entries. Files upload to `files/{BOARD}/lib-{id}-{name}`;
  deleting a file or entry deletes its Storage objects.
- Search (`libTokens`/`libMatch`, accent- and niqqud-insensitive, every word must match) over title, artist, album, tags, notes, file
  names and file types; chips filter by file type; sort Title/Artist/Album/Newest. Tap an entry to open its files (type editable inline),
  + File / + Link / Edit / Delete.
- **📚 Add music book** (`BookImport`): PDF.js reads the book (bytes read at pick time — Android drops access to a picked file once the
  input is cleared); song starts from ≥2 bookmarks, else a big heading (≥1.35× body font) in the top 30% of a page, or a library song
  title there (`bookDetect`; repeated running headings are not new starts). `bookAssignLib` matches starts to existing library songs
  (`sfuScore` ≥.85, each once), else they become new entries with the heading as title; contents/index pages and a cover named like the
  book start unticked. One file type + artist + album for the whole book. Review rows (tick, title, "add to" entry, start page) + a
  page grid (tap = mark/unmark a start). pdf-lib splits; each PDF is kept on its entry with `book`; re-importing the same book with the
  same type replaces those files.
- **Finding the songs (v0.400)**, in order: ≥2 bookmarks → a **contents page** in the first 10 pages (`bookContents`: ≥3 different
  "Title …. 12" lines with rising numbers; `bookPlace` finds the printed-page→PDF-page offset where most titles sit at the top of their
  page, then checks each ±2) → per page: the line above a **credit line** ("Words and Music by…", `bookIsCredit`; a full credit alone
  marks an untitled start, named from unplaced contents titles), a big heading, or a library title. Text books also add headings the
  contents list missed. `bookStrip` drops lines repeated on many pages (download-site watermarks, running headers) but never credits.
  `bookLines` joins small-caps pieces on one baseline. ALL-CAPS titles are title-cased.
- **Scanned books** (pages with no real text, `scan`): OCR with **Tesseract.js 5.1.1** (`BK_OCR`, lazy CDN, `eng`, `heb+eng` when the
  file name has Hebrew), **two workers** in parallel. OCR the **top 34% of each page alone** — on a whole page the staves wreck OCR's
  layout and the title is lost; a page is read whole only when its top looks like a contents list. Lines below 30% confidence or
  mostly non-letters are dropped; dot leaders that OCR turns into letters are cut from contents titles. ~1.5 s/page on a PC.
- **v0.401, tuned on a real scan** (Hal Leonard Coldplay piano book, 67 pages, image-only + a converter watermark): OCR misspells
  "Words" (Worbps, WoRrDs…) so any "… Music by" line is a credit (`bookStrongCredit`); printed page numbers on the contents page come
  out garbled, so `bookContents` recognises the page by its look (short clean lines, ≥3 ending in a number, no credit line) and keeps
  every title in order (`.all`). When ≥3 pages have credit lines, those pages ARE the starts and `bookAlign` pairs them with the
  contents titles in order (DP; a heading read on the page steers it via `bookSim`, a clean heading unlike the title wins). Pages 1–10
  without a credit line are also OCR'd whole and merged with the top-strip lines (dedup by `bookSim`). Result on that book: 13/13
  songs, right pages, names filled (one OCR-garbled name). Test replay: scratchpad `booktest/cpr.js` + `cp.json`.
- **v0.403**: OCR pages render with `intent:'print'` (PDF.js otherwise waits on requestAnimationFrame, which stops in a hidden tab, so
  reading froze when the user switched windows); a screen Wake Lock is held while reading/saving. Save splits every song first, then
  uploads **3 at a time** with MB progress (`ref.put` state_changed) — the upload is the slow part (a 20 MB scan splits in 0.14 s).
  The Save/Cancel bar is sticky at the bottom of the dialog.
- `bookMeta(fileName)` fills artist / album / file type from names like "Coldplay - Viva La Vida (Piano Songbook)".

### Gallery tab (formerly "Album")
- Band photo gallery with thumbnail grid, sorted newest-first.
- Tap thumbnail → full-size view with date, author info, and delete option.
- Photos stored in Firebase Storage under `album/{boardId}/`.
- "Take photo" and "Upload from gallery" buttons.
- Album data stored in `state.album[]` as `{id, url, path, ts, name, by}`.

### Setup tab
- Account info, display name, sign out.
- Band name + band artwork.
- Concert details (name, date, venue).
- Lineup: per-instrument player names.
- Members & access: add/remove members by email with role (owner/editor/viewer).
- **Your Telegram** (`TelegramCard`, v0.297): every member (not just owner) links their own Telegram
  so the manager can DM them and run polls. Deliberately here, NOT in the allowlist-gated Admin tab,
  so linking never requires chat access. Only shows when the band has a bot username set (owner sets
  it in Admin). Connect → opens `t.me/<bot>?start=<code>`, member taps START, then Refresh.
- (FCM push notifications were **fully removed** in v0.316 — the manager reaches people via
  Telegram now. No "AI manager notifications" section anymore; the app unregisters any leftover
  service worker on load.)
- **Delete band**: owners can delete non-main bands with confirmation.
- Reset everything: clears all songs/rehearsals/concert data.
- Testing & staging: clone live board to staging.

## Bass School (v0.338+, inside Soundcheck since v0.340)

The bass player's per-song learning page, opened from a 🎓 button (since v0.343 every instrument: bass players choose Bass or Vocalist there, drummers go straight to the drum notes through `?who=drums`, no menu, since v0.346; keyboard players to the keys notes through `?who=keys` since v0.367, lyrics when the lesson has no keys part; everyone else gets only the Vocalist/lyrics view through `?who=voc`). **Read
`Bass School/BASS_SCHOOL_FOR_SOUNDCHECK.md` (section 0 first) before touching anything Bass School-related.**
- **`bass.html`** in the repo root is ONE engine page for every song, served beside `index.html` (same sign-in).
  **It is generated — never hand-edit it**; its source and build script are on the owner's PC
  (`D:\Claude\Soundcheck\_local\bass-school-site\tools\soundcheck\build.js`). Deploy = commit `bass.html` like the apps,
  and bump the app version too: the 🎓 link carries `&v=VERSION`, which is what gets phones past their cached copy (v0.368).
- A song's lesson is **data**: a file named `*.bass.json` among the song's files (uploaded with + Add in the Bass
  section). `bassSchoolUrl` (`BASS_LESSON`) then returns `bass.html?board=&song=`; the page reads the board itself
  (lesson, stems + `sc_stem_` volumes, and the original recording = the audio file named by the lesson's `audio.file`).
  **Adding a song needs no app change and no version bump.** Ticks save to Storage `bassticks/<uid>/…`.
- **A song in more than one key (v0.370)**: a second lesson named `<Title> in G.bass.json` (made by `tools/soundcheck/transpose.js`,
  config `ALT`) gives the page a key menu (`#bsKey`). The choice is remembered per device (`bs_key_<board>_<song>`) until the song's
  Key field changes; with nothing remembered the Key field picks. In that key the page plays the lesson's own `audio.file` and the
  stems named `... <Instrument> in G.mp3` (any section; instruments without one, like drums, keep the normal stem).
- **Practice slide by key (v0.370)**: `slidesForKey` — a slide named `... in G.png` is shown when the song's Key field is G;
  otherwise the slide(s) without a key in the name.
- **Diminished chords (v0.372)**: lesson chords may be `dim`/`dim7` (e.g. `G#dim7/D`); the engine source (yaldei-hayareach page) parses them.
- **Live key change (v0.373, production since 2026-12-16)**: `song.origKey` = the recording's own key (no field of its own: migrate() defaults it to Key,
  and the first Key pick sets it). The song's Key is a `KeySelect` dropdown (custom list, since phone pickers ignore bold) of the 12 keys
  around it, the recorded key bold; "(orig)" marks it in the list and in the field when selected. When Key differs (`keyShift`, -5..+6 half steps) Practice routes the stems through ONE
  Signalsmith Stretch node (MIT, CDN `KEYSHIFT_LIB`, loaded with `new Function('u','return import(u)')` so Babel doesn't rewrite `import()`);
  drums, metronome and stems already made in that key skip it, through a DelayNode of the shifter's latency (~0.12 s; `await stretch.latency()`).
  No Web Audio graph at all when the key is the recorded one. Not yet in stem-recording backing, the StemRec player or the school page.
- **Practice stems by key (v0.371)**: `stemFileFor` — when the Key field matches `... <Instrument> in G.mp3` files, the Practice
  player, the stem-recording backing and the StemRec player use them; drums/metronome keep the normal stem.
- The old separate site (`https://bass.moments-cloud.workers.dev`, Cloudflare) remains only as a fallback for songs
  that have no lesson file yet (`BASS_SCHOOL_SONGS` title map / link file, `?stems=` handoff). Never iframe it. Keep the
  bucket's GET from `*` and stem URLs on `firebasestorage.googleapis.com` (bass.html checks that origin too).

## Rehearsal live (v0.348)

Silent, synchronized notes for the whole band in `bass.html` (◉ Live in its header; `live=1` in the address joins at once; `LiveBanner` in the app
shows Join while a session is on). Source: `_local/bass-school-site/tools/soundcheck/live.js` + `live.css` (+ `bsLive` in `loader.js`), built into `bass.html`.
- State: Firestore `rehearsalLive/{band}` = `{on, lead (device id), name, song, title, st:'ready'|'play', u (16ths from the start), at (server ms), bpm,
  loop, from, seen}`. Written only when the leader acts; every device computes the position itself. `clock/{device}` (serverTimestamp round trip) gives each
  device its offset from server time. Rules: members read, owners/editors lead.
- **NOW** = first beat of the part near the marker (within 1.5 bars, else the nearest bar, or the part picked while playing); it also corrects the tempo.
  Page-turner pedal/keyboard: forward = NOW, back = start/stop.
- **🎤 Listen (v0.352, experiment)**: the leader's device hears the band and presses Start / NOW / Stop by itself. `follow.js` (pure arithmetic, also run by
  `follow-test/`) compares the sound with the song's recording; `follow-mic.js` runs it in a worker. Nothing is recorded or sent. Any press by the leader wins.
- Local test with several "devices": see Bass School/BASS_SCHOOL_FOR_SOUNDCHECK.md.

## Activity feed / notifications

`logAct(state, text)` appends `{id, ts, who, text}` capped at 40 entries. Header bell shows a quiet
dot when *others* have changed something. Identity = `MY_NAME` from `localStorage` key `sc_name`.

Currently logged events:
- Song added / removed / excluded / included / encore toggled
- File uploaded / link added / recording saved / file removed (per song)
- Rehearsal scheduled / removed / marked done (with covered song count)
- Member added / removed / role changed
- Rehearsal proposal / time change applied
- Album photo added

**NOT logged** (intentionally removed as too noisy): per-instrument readiness status changes.

## Multi-band + access control

- Each band = its own `boards/{bandId}` doc, fully independent.
- Band picker shown when user has 0 or 2+ bands. Single-band users go straight in.
- `localStorage` key `sc_board` remembers last-used band.
- Roles in `access` (email → role): **owner** (edit + manage members + delete), **editor** (edit content,
  not membership), **viewer** (read-only). `memberEmails` is the same emails as an array (for the
  `where('memberEmails','array-contains', email)` query — no manual index needed).
- **`ADMIN_EMAIL`** constant near the Firebase layer gates band *creation* to one account. It MUST match
  `adminEmail()` in `firestore.rules`.
- Security rules live in `firestore.rules` and `storage.rules` (repo root). **Firestore rules are
  project-wide** — they affect staging AND production at once.
- **Band creation for Hebrew names**: `createBandDoc` generates doc ID from band name via
  `name.toLowerCase().replace(/[^a-z0-9]+/g,'-')`. Pure Hebrew names produce empty string → falls back
  to `uid()`. This means creating the same Hebrew band name twice generates two different random IDs
  (duplicate bands). User must delete duplicates via Setup → Delete band.

### Deploy order for the multi-band change (avoids locking bandmates out)
1. Set `ADMIN_EMAIL` (app) and `adminEmail()` (rules) to the same email.
2. Deploy the new app to staging, test (create a throwaway band, switch, add members).
3. Port the SAME version to `index.html` and deploy — both must run the new app before rules change,
   or an old app version will overwrite `boards/main` and strip `memberEmails`.
4. Initialize `boards/main` members: open with `?board=main`, Setup → Members, add owner + all current
   bandmates' emails, save.
5. Only then publish `firestore.rules` + `storage.rules`.

## Gotchas & lessons learned

- `?board=<id>` overrides band selection (used for testing and to reach `boards/main` before it has members).
  `?board=staging` is the isolated staging copy.
- **index.html staging detection**: when copying staging.html → index.html, the pathname regex
  `/staging/i.test(location.pathname)` matches the filename "staging.html" even though index.html
  is production. Must change to `/staging\.html/i` in index.html. Additionally, `localStorage`
  `sc_board` can be set to `"staging"` from a previous staging.html visit and persist into index.html.
  Add `last!=='staging'` guard in the localStorage restore.
- Don't introduce `localStorage`/`sessionStorage` assumptions that break first-load; existing keys are
  `sc_name`, `sc_board`, `sc_seen_activity`, `sc_instr` (comma-separated multi-instrument),
  `sc_seen_ver`, `sc_stem_[songId]`, `sc_stemrec_[songId]`, `sc_show`, `sc_rec_hp` (headphones
  toggle), `sc_rec_backvol` (stem-recording BACKING boost ×), `sc_sync_out` (remembered Ta output-delay calibration, ms), `sc_ai_key` (owner's
  Anthropic key for the in-app planner only — server chat uses a secret), `sc_chat_draft_[board]`
  (persisted manager-chat input, survives tab switches). (`sc_push_token` removed with FCM.)
- Adding a new persisted field: update `defaultState()` AND `migrate()`.
- **scrollIntoView with sticky header**: `scrollIntoView({block:'start'})` positions the element at
  the very top of the viewport, hidden behind the sticky `.topbar`. Use manual `window.scrollTo()`
  measuring the actual topbar height: `const off = tb.getBoundingClientRect().height + 6`.
- **Hebrew text alignment**: `dir="auto"` is not enough to left-align Hebrew text. The Unicode bidi
  algorithm still detects RTL. Add `direction:ltr` CSS property to force LTR layout on containers
  (`.song-title`, `.song-meta`, `.ro-title`, `.ex-title`).
- **Readiness graph visibility**: needs ≥1 data points in `readinessHistory`. Seed initial data in
  `migrate()` when history is empty and songs exist, otherwise new installs never see the graph.
- **Rehearsal duration on old data**: rehearsals created before the duration feature (v0.118) have no
  `duration` field, so `fmtTimeRange` shows only the start time. Users must edit the rehearsal to add
  a duration for the range to display.
- **File categories on old data**: files created before v0.121 have no `cat` field. Mapped via
  `(f.cat==='original'?'other':f.cat||'other')`.
- **CSS class `.song` has `scroll-margin-top:70px`** as a fallback for non-JS scroll scenarios.
  The actual scroll uses JS-measured offset.
- **Stem mixing uses plain `Audio` + `.volume`** (not Web Audio) — simplest and avoids the historic
  storage CORS pain. Web Audio IS used elsewhere now that the bucket has CORS: recording playback
  (`decodeAudioData` for seekable webm), the recording backing/graph, and offline mixing for Share.
- **FileList is a live reference**: setting `input.value=''` empties the FileList. Always copy to
  array with `Array.from(e.target.files)` before clearing the input.
- **Block-scoped `const` in migrate()**: Babel Standalone may handle block-scoped variables in
  `migrate()` differently at runtime. Use IIFE pattern instead of bare `{ const x = ... }` blocks.
- **Stem deduplication**: `migrate()` deduplicates stem files per category (keeps first, removes
  extras). `uploadStemFile` replaces existing stem for same category on re-upload.
- **Never delete stems when replacing a category's docs.** Any per-category file replace (the SFU
  import at v0.328, `uploadStemFile`) MUST exclude `f.stem` from what it deletes — otherwise importing
  an instrument's chart wipes that instrument's stem audio (list + storage). Per-section "+ Add"
  (`onUpload`) and drag-drop (`onDropFiles`) only PUSH — they never delete and allow multiple docs.
- **Metronome migration**: `migrate()` moves files with metronome/click/tick in name from
  `cat:'other'` to `cat:'metronome'`.
- **Mobile autoplay policy**: `Audio.play()` is blocked after async operations (like
  `getUserMedia`) because the user gesture context is lost. Must "unlock" Audio elements by
  calling `play()+pause()` synchronously during the button tap, before any async work.
- **`navigator.share()` user gesture**: also requires a direct user gesture. Cannot call it
  after an async mixing operation. Use a two-phase flow: async work first, then show a button
  whose tap triggers the share.
- **`stemApplyMix` stale closure**: never call `stemApplyMix()` without args from inside
  callbacks or effects — it used to read stale `stemChans` closure. Fixed by using
  `stemChansRef` (a ref always holding current state). Always pass explicit `chans` arg or
  rely on the ref.
- **TIF/TIFF images**: browsers cannot display `.tif` files. Slide files must be in
  jpg/png/webp/gif (images) or pdf format.
- **PDF in mobile iframe**: mobile browsers download PDFs instead of rendering them inline.
  Use Google Docs Viewer (`docs.google.com/gview?embedded=true&url=...`) for mobile.
- **Firebase Storage CORS config**: bucket `soundcheck-1f16b.firebasestorage.app` has CORS
  configured (`cors.json` in repo root) to allow `GET` from any origin. This enables `fetch()`
  for the stem mix/share feature and the recording player's `decodeAudioData`.
  Set via `gsutil cors set cors.json gs://BUCKET`.
- **Ta calibration beat-aliasing (v0.257)**: a fixed beat grid can't distinguish a delay `d` from
  `d − beat`. Bluetooth output delay (~300–450 ms) ≈ one 0.5 s beat, so per-beat detection windows
  aliased and reported ~0 ms — the app under-corrected by ~one beat. Fix: slower 0.75 s grid + a
  **global shift search** aligning ALL collected onsets to the grid. Never revert to per-beat
  windows or a 0.5 s grid.
- **Volume keys during mic capture**: with `getUserMedia` active the OS is in *communication* audio
  mode; the volume keys control that stream, and a standalone `<audio>` element (media stream) is
  unaffected. Route playback **through the AudioContext** (`createMediaElementSource → destination`)
  so it rides the communication stream and the volume keys work.
- **Cue-less MediaRecorder webm**: no seek index → `<audio>` can't seek (silence after a jump) and
  `duration` is `Infinity` until seeked to the end. For recordings, decode to an AudioBuffer and
  play via Web Audio (seekable, accurate duration). For other Infinity-duration files, force
  duration by seeking to a huge time then back to 0.
- **Drop-down lists (v0.379)**: on a Lenovo Android tablet every native `<select>` list flew in from the screen's top-left corner.
  A shared plain script (`pickfix.js` from `_local/bass-school-site/tools/soundcheck/`, pasted as a `<script>` before the babel block here, and built
  into `bass.html`) catches the tap/click on any select and shows its own list under it, then sets the value and fires `input`+`change` (React's
  onChange still works). Keyboard uses the native select; `data-native` on a select opts out. Keep using plain `<select>`s; edit pickfix.js and re-paste.
- **Control glyphs render as emoji**: `▶`/`⏸`/`⏹`/`⚙` unicode glyphs render as colored emoji on
  mobile (e.g. a yellow box around play/pause). Use inline **SVG** icons (`fill="currentColor"`)
  for crisp, theme-colored controls.
- **Tap detection on mobile**: prefer the `click` event (canonical tap for mouse+touch, suppressed
  after a real drag) over a hand-rolled `touchend` handler, which was unreliable on phones.
- **`sc_stem` vs `sc_stemrec`**: the practice Stem Player and the StemRec Player persist to separate
  keys; don't let recording/stem-rec state contaminate the practice mix (guard the persist effect).
- **PPTX cannot be rendered client-side well**: dropped in-browser PPTXjs (poor quality). Convert to
  PDF first with `tools/pptx2pdf.py` (LibreOffice headless, or PowerPoint COM on Windows), then let
  the app turn the PDF into tall slide JPEGs.

## Key helper functions

- `songReadiness(s)` — 0–1 average of all 5 instrument scores for a song.
- `score(status)` — maps todo→0, learning→0.33, practicing→0.66, ready→1.
- `meterColor(pct)` — red/amber/green gradient based on 0–1 readiness.
- `fmtDate(iso)` — "Thu, Mar 25" style.
- `fmtTime(iso)` — locale time string, hour + minute.
- `fmtTimeRange(iso, dur)` — "9:00 PM–11:00 PM" using start time + duration in hours.
- `fmtDuration(d)` — "2h 30m" from decimal hours.
- `fmtSecs(s)` — "3:45" from seconds (for recording/playback timers).
- `isRehLive(r)` — checks if current time is within rehearsal window.
- `songRehCount(songId, rehearsals)` — count of done rehearsals that covered this song.
- `logAct(state, text)` — appends to activity feed, capped at 40.
- `useWide(bp)` — responsive hook using `matchMedia`, default breakpoint 900px.
- `uid()` — short random ID generator.
- `stemCatFromName(name)` — detects instrument from filename (vocals/drums/bass/guitar/keys/metronome/other).
- `stemRename(origName, cat)` — renames stem file to `[song title] [Instrument] stem.[ext]`.
- `isMyInstr(id)` — true if no instruments set OR if id is in `MY_INSTRS`.
- `setMyInstrs(ids)` — sets `MY_INSTRS` array, persists comma-separated to localStorage.
- `useBackHandler(active, closeFn)` — registers a modal close function for the phone back button.
- `encodeWav(audioBuffer)` / `encodeMp3(buf, kbps)` — WAV / MP3 (lamejs, lazy CDN) encoders.
- `SlideViewer({children, autoOn, navMode, applyRef, captureRef, onTap})` — zoom/pan viewer for the
  practice slide; drives the zoom-position plan and tap-to-switch.
- `fileRow(f, onOpen)` — one Files-modal row (tap-to-open + ⋯ Rename/Download/Share/Delete menu).
- SFU helpers: `sfuScore`/`sfuLev`/`sfuCatFromName`/`sfuFileToBlob`/`sfuPdfToTallJpeg` (Setlist
  Files Update). `matchTaShift`/`detectTaOnsets` (recording sync). `loadScript` (lazy CDN loader).
- Attendance (app): `attState`/`attLabel`/`attGlyph`/`rehAllApproved`/`rehAnyDeclined`; components
  `AttPop` (✓/?/✕ picker), `ApprovalBadge`, `AttendanceAnswer` (Stage self-answer).
- `FocusTags({songs,learn,practice,onGoSong})` — shared rich focus view (colored group boxes).
- `DrawSlide` — image + canvas freehand overlay for the practice slide (SlideViewer `drawMode`).
- `TelegramCard({state,user})` — Setup-tab Telegram linking (self-contained).
- Manager backend (`functions/index.js`): `runManagerLoop` (shared agent loop),
  `buildManagerContextNode`, `applyManagerTool`/`applyOpToBoard`, `songFilesDetail` (per-section
  file inventory), `resolveWhen`/`nextRunMs`/`nextFutureRunMs`/`normalizeRepeat` (scheduled-task
  timing + recurrence), `createScheduledTask`/`loadPendingTasks`, `pushToOwner`, Telegram helpers.

## AI Manager (Admin tab + Cloud Functions backend)

The band has a conversational **AI manager**. Two Anthropic surfaces:
- **In-app planner** (browser-side): the "Plan Rehearsals" flow uses the owner's own Anthropic key
  from `localStorage` `sc_ai_key` (`anthropic-dangerous-direct-browser-access`). Structured output.
- **Manager chat + all autonomous actions** (server-side, `functions/index.js`): uses the
  `ANTHROPIC_KEY` **secret** — never in any browser. Model **`claude-sonnet-5`** (`const MODEL`;
  was Opus, briefly Haiku which was too weak — flip to `claude-opus-4-8` if reasoning is lacking).
  Manual agentic loop with prompt caching on the tools+system prefix.

### Admin tab (app)
- Home for the manager: chat (`ChatPanel` — rich text via `{color:...}`/**bold**, copy per message,
  clear history), collapsible **Manager settings** (owner-only: guidelines, chat allowlist,
  Telegram bot username, per-band banner note), and the **Rehearsal plan** panel (`managerPlan`,
  with owner-only Clear + apply-to/create-rehearsal).
- **Chat draft** persists across tab switches via `localStorage` `sc_chat_draft_[board]`, BUT a
  **sent** prompt is cleared **synchronously** (`removeItem`) on send — not just via `setText('')` —
  so it can't re-paste if the component unmounts during the 30–120s call (v0.330). On a send
  **error** the message stays in the transcript and is **not** restored into the input box.
- **Gated**: only the owner (`ADMIN_EMAIL`) + emails in `managerChatAllow` see the tab and can chat.
  Per-band banner image `admin-banner-<bandName>.jpg` (falls back to `-Default.jpg` then generic).

### Cloud Functions (`functions/index.js`) — 2nd gen, us-central1, Node 24
- `managerChat` (onCall, **timeoutSeconds:540, memory:512MiB**) — the interactive chat. Enforces the
  allowlist. Builds context via `buildManagerContextNode(board, show, {nowMs, tasks})` and runs
  `runManagerLoop(...)`. Persists chat + applies board `ops` in a transaction. Logs `actions/ops`.
  **Client callable timeout raised to 540000ms** in the app (`httpsCallable('managerChat',{timeout})`)
  — a plan turn can take 30–120s.
- `rehearsalReminders` (onSchedule hourly) — ~24h pre-rehearsal note, DM'd to the owner on Telegram.
- `weeklyReport` (onSchedule, Mon 09:00) — weekly readiness → Telegram to owner.
- `managerTasks` (onSchedule, **every 5 min**, 540s/512MiB) — runs due **scheduled tasks** (below).
- `managerSweep` (onSchedule, **twice daily** `0 8,20 * * *`, 540s/512MiB) — proactive auto-pilot.
  Opt-in per band (`board.managerAutoPilot`). Runs `runManagerLoop` with a proactive
  review prompt on the **cheap** `MODEL_SWEEP` (`claude-haiku-4-5`; chat stays on `MODEL`):
  flags missing docs, chases unanswered attendance/polls, warns on slipping readiness,
  sets focus on unplanned rehearsals. Anti-nag via `managerState.sweepLast.summary` fed
  back in each run; only leaves a chat note when it actually did/flagged something.
- `telegramWebhook` (onRequest) — Telegram updates: `/start <code>` linking + poll `callback_query`.
- Secrets: `ANTHROPIC_KEY`, `TELEGRAM_BOT_TOKEN`. TZ `Asia/Jerusalem`. **FCM push is gone** —
  `pushToOwner(bandId, title, body)` now DMs the owner on Telegram (`sendTelegramToMember 'me'`).

### `runManagerLoop` — agent loop (hard-won gotchas)
- `max_tokens: 32000` — it's a CEILING (pay for what's generated). A full plan (`show_plan` with many
  sessions) is big JSON; low ceilings truncated it → `stop_reason:'max_tokens'` with only a partial
  tool_use / a `thinking` block → empty "(no reply)". **Do not lower it.**
- **Never append a partial tool_use to the conversation.** On a non-tool (or truncated) turn, append
  ONLY the text blocks — a dangling `tool_use` with no matching `tool_result` makes every later
  request 400 (`tool_use ids ... without tool_result`). Step cap `MAX_STEPS=12`.
- `fmtWhen(iso)` runs bare wall-clock stamps (`2026-08-16T20:00`) through `resolveWhen` — parsing as
  UTC then rendering in TZ shifted every time by +3h.

### Manager tools (`MANAGER_TOOLS`, run inside `runManagerLoop`)
Board-mutating (collected as `ops`, applied via `applyOpToBoard`): `save_guideline`,
`set_song_status`, `apply_focus`, `create_rehearsal`, `show_plan`, `set_approval`
(status `yes/no/maybe/clear`). Side-effecting: `send_telegram` (DM a linked member; "me"=owner),
`ask_members`/`get_poll_results` (Telegram polls), `schedule_task`/`list`/`cancel`. (`send_notification`
was **removed** with FCM.) Context includes OWNER GUIDELINES, CURRENT TIME, all shows, the setlist
with per-player status + notes, the **full per-song file inventory** (`songFilesDetail`, flags
`*** MISSING ***`), READINESS (per-player + weakest), UPCOMING + PAST rehearsals, RECENT ACTIVITY,
and T-numbered scheduled tasks.

### Rehearsal plan (`managerPlan` = `{summary, risk, sessions[], updatedAt}`)
- **`show_plan`** posts a plan to the Admin "Rehearsal plan" panel. System prompt REQUIRES calling
  `show_plan` (not chat-only prose) for any plan/schedule/what-to-practice/how-to-prepare request.
- A plan is an **ORDERED, UNDATED list** — sessions titled `"Rehearsal 1".."N"`, no dates. The
  manager sizes N from the guidelines (per-week cadence × weeks-to-show − cancellation rate + near-show
  ramp). Each session names SPECIFIC song titles. **`risk`** = `none|low|medium|high` from spare
  capacity. NEVER lump ranges/"ongoing weekly".
- App panel: risk badge + **Apply all** (fills existing upcoming rehearsals in order, then creates the
  rest at a default weekly day/time/place copied from the latest rehearsal) + per-session apply/create
  (default schedule, no datetime picker). Sessions render via `FocusTags` (art+names) + `NeededDocs`.

### Scheduled manager tasks (v: this session)
- The manager can **run timed actions even with the app closed**. `schedule_task` stores a doc in
  the `managerTasks` collection: `{bandId, showId, runAtMs, whenText, instruction, title, repeat,
  status:'pending', ...}`. `managerTasks` (every 5 min) claims due pending tasks atomically and
  re-invokes `runManagerLoop` with the stored instruction (autonomous prompt prefix), so it actually
  sends notifications/Telegram/polls or updates the board. Each run drops a "⏰ Scheduled task ran"
  note into the chat; failures push an alert to the owner + a ⚠️ chat note.
- **Time parsing** (`resolveWhen`): full ISO with Z/offset used as-is; a bare `YYYY-MM-DDTHH:mm` is
  interpreted in TZ (Asia/Jerusalem) via `tzOffsetMs` (DST-correct).
- **Recurrence is guaranteed in code**, not by the model: `repeat` = `{unit:'hour'|'day'|'week'|
  'month', interval}`. After each run the scheduler re-arms the SAME task doc to its next occurrence
  (`nextFutureRunMs` → skips missed runs, no catch-up storm). `nextRunMs` keeps wall-clock fixed
  across DST for day/week/month (hourly = real elapsed); **month-end is clamped** to the last valid
  day (Jan 31 → Feb 28/29). Recurring tasks re-arm even after a failed run. The model is told NOT to
  self-reschedule recurring tasks.

### Firestore collections (function-written; client rules restrict/deny — see `firestore.rules`)
`managerChat/{bandId}` (deny client), `managerState/{bandId}` (admin), `managerTasks/{id}` (deny
client), `notifyTokens/{token}` (admin — now UNUSED, was FCM), `telegramLinks/{code}` (member-create
own),  `telegramChats/{bandId}` (member-read), `telegramPolls/{id}` (deny client). Firestore rules
are project-wide (staging + prod at once).

### FCM push — REMOVED (v0.316)
Web push was nothing but trouble on mobile (FCM kept falling back to a root-scope default SW that
404s on the `/soundcheck/` subpath; iOS Safari can't push outside an installed PWA; in-app browsers
can't register SWs). It was **fully removed** in favour of Telegram: deleted `firebase-messaging-sw.js`,
the messaging SDK script, VAPID key, enable/disable flow, push-toast, and the Setup section. The app
now **unregisters any leftover service worker on load**, and functions no longer import `getMessaging`
or use `notifyTokens`. If reviving notifications, use Telegram, not FCM.

## Cloud Functions deploy gotchas

- **Runtime lives in TWO places**: `firebase.json` → `functions.runtime` AND `functions/package.json`
  → `engines.node`. **`firebase.json` wins.** Changing only `engines` does nothing.
- **`firebase deploy` skips functions whose SOURCE hash is unchanged** ("Skipped (No changes
  detected)") — a runtime-only change in `firebase.json` is silently skipped and the OLD runtime
  stays live, while the CLI still prints a green "Deploy complete!". Touch `functions/index.js` to
  change the hash, and **always verify with `firebase functions:list`** (it prints the real runtime)
  rather than trusting the deploy output.
- Current: **Node 24** (GA; deprecation 2028-04-30, decommission 2028-10-31), `firebase-functions@7`,
  `firebase-admin@13`.
- **`firebase-admin` is pinned to 13.x on purpose**: `firebase-functions@7` peer-requires
  `^11 || ^12 || ^13`, so v14 fails `npm install` with ERESOLVE. Don't `--force` it. Admin is already
  imported via the **modular** entry points (`firebase-admin/app|firestore|messaging`) because v14
  removes the legacy `admin.*` namespace — so the v14 bump is a version change once functions@8
  allows it.
- Deploying needs the `ANTHROPIC_KEY` + `TELEGRAM_BOT_TOKEN` secrets to already exist
  (`firebase functions:secrets:set NAME` — the name is the arg, the value is typed at the prompt).

## _local/ (not in Git)
`_local/` is git-ignored and holds everything that must not be published (copyrighted audio, working files): `songs/<Song Name>/`
(`original/`, `stems/`, `bass-school/`, `slide/`, `sheets/`), `bass-school-site/` (source of `bass.html` + the old Cloudflare site),
`slide-examples/`. See `_local/README.md`. Keep project data here on D:, never under `C:\Users\Administrator`. Never commit it.

## tools/
- `tools/pptx2pdf.py` (+ `.bat`, `README.md`) — batch-converts every `.pptx`/`.ppt` under a folder
  to PDF (LibreOffice headless, else PowerPoint COM on Windows). Double-click runs it in its own
  folder. Not part of the web app; used before the Setlist Files Update.

## CSS architecture

- CSS variables defined in `:root` — colors, fonts. Instrument colors: keys=#8B7CF6, drums=#F2545B,
  guitar=#F4A93C, bass=#2DD4BF, vocals=#EC6FA9. Other=#5BC0EB. Metronome=#948FA6.
- Font stack: Space Grotesk (display), Space Mono (mono), Inter (body), Heebo (Hebrew).
- Modals/overlays use fixed positioning with backdrop blur/dim. Bottom-sheet pattern:
  `border-radius:18px 18px 0 0`, `max-height:82vh`, safe-area padding.
- `.topbar` is `position:sticky;top:0;z-index:20` with gradient fade-out at bottom.
- `.tabbar` is `position:fixed;bottom:0` with backdrop blur.
- Tab icons use inline SVGs with `ICONS` path map.
- `.stem-player` and `.tabbar` are `position:fixed;bottom:0`, now **full frame width**
  (`max-width:none`, v0.227/0.242). Practice slide (`.practice-full`) at z-59, player at z-60,
  bounded above the measured bar height (`stemBarH`).
- `.stem-btns` buttons are size-uniform (`flex:1`; content-sized + centered on phones ≤640px).
  The CONFIG channel panel (`.stem-channels`) is an opaque absolute overlay above the bar.
- Wide-screen stem channels use a 4-column grid via `@media(min-width:900px)`.
