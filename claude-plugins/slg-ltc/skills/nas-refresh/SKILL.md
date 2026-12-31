---
name: nas-refresh
description: Refresh a LightCraft library from its folder on the NAS - scan first (changes nothing), show the counts, then on the user's OK import the new photos in place, relink moved ones and build their previews, keeping missing photos and writing nothing to the NAS. Use when the user asks to refresh, update or sync a LightCraft library from the NAS, to pick up new photos or folders (a new year, a new month), or to bring a family library up to date.
---

# nas-refresh

Brings a LightCraft library up to date with a folder on the NAS (`/Volumes/Multimedia/…`), through the running
app's control channel. Script: `nas_refresh.py` in this skill's base directory (in the repository,
`claude-plugins/slg-ltc/skills/nas-refresh/`). Run it from the LightCraft repository root (it uses
`target/release/lightcraft-cli`, or `$LIGHTCRAFT_CLI`).

## Rules

- **The NAS is read-only.** Photos are referenced in place (`mode: add`); nothing is copied, moved, renamed or
  deleted there, no XMP is written (autoWrite stays off) and none is read (`readMetadata: false`).
- **Nothing is removed from the library.** Photos whose file is gone stay, marked missing (`removeMissing: false`).
  Removing them is a separate decision for the user.
- **Scan, show, then ask.** The scan changes nothing. Apply only after the user agreed to the counts it showed;
  the apply step refuses if the library changed since the scan.
- No rating, flagging, keywording or editing. Never touch the `*.pldb`, `gazetteer.sqlite` or `store-backup.log`
  files of the pictures-library session, on the NAS or next to the libraries.
- Work files go in `/Volumes/PhotoEditing/lightcraft-work/tmp/nas-refresh-<library>/`, never `/private/tmp`.

## Steps

1. **Pick the library and the NAS folder.** The libraries are listed in
   `/Volumes/PhotoEditing/lightcraft-work/libraries.md` (path, photos, originals). Check that the NAS folder is
   mounted (`ls`) and see what it holds (file types, folders, size) so the counts can be checked.
2. **Open the library in LightCraft.** If the app runs on another library, quit it cleanly first (control channel
   `{"method":"app.quit"}`, the same as Cmd+Q) once `library.info` shows `unsavedOps: 0`, then launch it in the
   background from the repository root:
   `./target/release/lightcraft --library "<library>" --no-demo --control 18731`, and keep the Mac awake with
   `caffeinate -i -m -s -w <app pid>` (a long import must survive a locked screen).
3. **Scan (changes nothing):**
   `python3 <skill dir>/nas_refresh.py scan --library "<library>" --nas "<NAS folder>" --out /Volumes/PhotoEditing/lightcraft-work/tmp/nas-refresh-<name>`
   - Library already has photos under the folder → `folder.scanChanges`: new, missing, moved, unreadable files,
     sidecars changed elsewhere.
   - Library has none there yet (an empty library, or a NAS folder never imported) → `library.importPreview`:
     the photos it would add, duplicates, unreadable files, unsupported files skipped.
4. **Show the user the counts:** new photos by format and by top folder, missing, moved, unreadable (name them:
   e.g. videos saved under a photo extension), unsupported files left out (videos, documents). Ask whether to
   apply.
5. **Apply** on the user's OK: `python3 <skill dir>/nas_refresh.py apply --plan <out>/nas-refresh-plan.json`. It
   synchronizes or imports in place, waits for the photo count to settle, then builds the standard previews of the
   new photos only (never the whole library) and writes `nas-refresh-result.json`.
6. **Check and record:** `library.info` shows the new count and `unsavedOps: 0`. Update the library's row in
   `libraries.md` (photos, size, last refresh). If the pictures-library session asked to be told, send it the
   counts, the new id range and the files left out.

## Notes

- Videos (.mov, .mp4, .wmv, …) are reported unsupported by the import preview or come in as unreadable: LightCraft
  does not decode them. Report them; don't retry.
- A request answered "the app drew no frame for 5 s, so the request was not run" did not run: the script retries it.
- `catalog.query` without a filter lists only the current view; the script passes `filter: {}` for the whole
  catalog.
- The first refresh of a big NAS folder can take hours (about 5 photos a second for the import and 4–5 for the
  previews): report progress if asked, from the app's activity or `library.previewProgress`.
