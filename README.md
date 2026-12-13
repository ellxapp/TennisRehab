# REHAB v1.2

A zero-dependency, static, mobile-first personal rehabilitation PWA. No Replit agent, API keys, Node backend or third-party tracking. The included programme is a draft for clinician review, not a diagnosis. No automatic progression. Do not push through excessive pain.

## Run locally

From this directory, run `python3 -m http.server 8000` and open `http://localhost:8000`. Or serve this directory using any static HTTPS web host. Opening index.html directly is not supported because the app fetches its programme data.

## Deploy

**GitHub Pages:** Create a repository, upload the contents of this directory (not the enclosing directory), then Settings → Pages → Deploy from a branch → main / (root). Open the resulting HTTPS URL. GitHub Pages publishes site assets publicly; do not commit personal symptom records or identifying medical details. The included starter plan is generic and contains no name, patient ID or symptom logs. A static host is not an authenticated private app. For private hosting use an access-controlled HTTPS host. GitHub Pages can serve all assets using relative paths, including a project URL under a repo name.

**Replit:** Upload the files, run a static HTTP server (e.g. `python3 -m http.server 3000 --bind 0.0.0.0`) in the workspace or use its static hosting option if available. No agent or paid AI coding step is required. Hosting availability/cost depends on the account and service.

**iPhone:** In Safari open the HTTPS URL, Share → Add to Home Screen. First load online; the service worker caches assets for offline use. Keep the screen on during a workout. iOS can suspend audio or timers in the background. The active timer uses wall-clock deadlines to catch up when visible, but does not automatically advance multiple exercises. Reopening or refreshing an active session loses its unsaved session. End the session to save partial work.

## Programme updates with ChatGPT

1. Settings → Export current programme. If useful, Progress → Export progress for review.
2. Share the JSON files with ChatGPT and ask for an updated programme. Ask it to preserve stable exercise IDs, increment revision, and retain phase and active status unless explicitly changed. Review clinical changes with your physiotherapist.
3. Settings → Import programme JSON. Choose the file or paste JSON, review, Apply. This replaces programme data but preserves history. The last ten previous versions can be restored. No coding or deployment necessary.
4. Settings → Export full backup occasionally. Restore on another device manually. Backups and progress exports contain private health information; handle them accordingly.

The initial programme is `programme.json`. Once imported, the locally saved version takes precedence over that seed. Updating the hosted seed does not silently overwrite an existing personal programme. The first version uses manual import rather than a live ChatGPT-to-app connector. No remote database or account sync. Future optional private sync could use a secured backend or Google Sheets integration, with explicit authorisation and review.

## Data schema (v1)

Root: `schemaVersion: 1`, `revision`, `title`, `notes`, `sources` (HTTPS clinical URLs), `exercises`, `programmes`.

Exercise: `id` (stable unique slug), `name`, `area`, `category`, `kind` (`timed` or `reps`), `sets`, `seconds` (duration per timed set), `reps` (per set), `rest` (seconds between sets/sides), `sides` (boolean: alternate left/right), `days` (0=Sunday, 1=Monday ... 6=Saturday), `figure` (optional built-in diagram key), `instructions`, `avoid`, `painLimit` (0–10). For stretching, 0 means no joint/tendon pain, not absence of normal mild muscle tension. Repetition sets are manually confirmed; timed sets count down automatically. Optional treatments can use `timed` or `reps`. Schedule deduplicates shared exercise IDs; for different dosage use distinct IDs. Later phase dosage is illustrative; tailor with clinician.

Programme: `id`, `name`, `area`, `active`, `phase` (selected phase ID), `phases` list of `{id,name,description,items}` with `items` containing exercise IDs. Changing phases requires user confirmation; no calendar-driven changes.

## Privacy and limitations

All health records are localStorage on the current browser/origin. Not encrypted independently of the device, not backed up automatically. Do not host personally identifying data in the repository. Clearing site data or changing origin may remove access to the records. There is no login, cloud database, Apple Health integration, native background notification, per-programme dosage override or automatic medical decision engine. Diagrams are simple schematic guides for selected exercises, not clinically validated media. Clinical references are included in Settings.

## Files

- `index.html`, `style.css`, `app.js`: full source
- `programme.json`: editable starter programme
- `manifest.webmanifest`, `sw.js`, icons: PWA install and offline support

## Percussion gun (v1.1)

Four timed muscle treatments, with left/right switching, safety instructions, simple target-area diagrams and a zero-pain limit. The optional percussion plan is inactive by default pending physiotherapist review. Enable in Plans; scheduled Mon/Wed/Fri. Trial one area first and exclude or skip the others. The starting dose (30 seconds per side, lowest setting, soft round head) is a conservative usability default, not a validated tendon treatment protocol. Do not apply to the patellar tendon or knee. See the clinical reference in Settings and follow the device manual. The app does not control the massage gun.

Existing installations: export your current programme and a full backup before updating. Import the supplied programme JSON only if you are still on the original starter plan; this replaces the programme (not your history). If you have personalised phases or exercises, merge the new percussion entries and plan into your exported programme instead. Updating the hosted files alone does not replace the stored plan.

## Guided session improvements (v1.2)

Tap the timer circle to start, pause or resume. For rep-based sets, tap the circle to begin and confirm completion. Detailed instructions are expanded before each set and available afterwards. The pain rating excludes normal gentle stretching tension and ordinary muscle effort, but includes actual pain anywhere. Pain above the exercise limit blocks further loading of that exercise; stopping or finishing with a high rating records a pain-limited result without blocking the next exercise. Only continue with comfortable exercises. Existing stock instruction text is upgraded by stable exercise ID when it matches the old wording exactly; custom wording, schedules, dosage, phase, settings and history are preserved. No pain-limit changes.
