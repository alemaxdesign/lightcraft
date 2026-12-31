---
name: nas-refresh
description: Refresh a LightCraft library from its folder on the NAS - scan first (changes nothing), show the counts, then on the user's OK import the new photos in place, relink moved ones and build their previews, keeping missing photos and writing nothing to the NAS. Use when the user asks to refresh, update or sync a LightCraft library from the NAS, to pick up new photos or folders (a new year, a new month), or to bring a family library up to date.
---

# nas-refresh

Brings a LightCraft library up to date with a folder on the NAS (`/Volumes/Multimedia/…`). LightCraft does the
work, driven through its MCP server (`lightcraft` tools: `command_run {id, params}`, or the `cmd_*` tools), with the
app running on `--control 18731`. No script walks the NAS or imports file by file: the scan, the import and the
previews are the app's own commands, and its activity stack shows their progress.

## Rules

- **The NAS is read-only.** Photos are referenced in place (`mode: "add"`); nothing is copied, moved, renamed or
  deleted there, and no XMP is written: check `library.xmpPreferences {}` → `autoWrite: false` before applying and
  stop if it is on. A synchronize does not read sidecars again (`readMetadata: false`); a new photo's sidecar or
  embedded XMP is read once when it comes in, as for any import.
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
3. **Scan (changes nothing).** First `catalog.query {filter: {folder: "<NAS folder>", subfolders: true}, limit: 1}`:
   - `total` > 0, the library already has photos there → `folder.scanChanges {path: "<NAS folder>", mode: "full"}`:
     `new`, `duplicates`, `unreadable`, `changed`, `missing`, `moved`, `metadata`.
   - `total` = 0, an empty library or a NAS folder never imported → `library.importPreview {paths: ["<NAS folder>"]}`:
     `candidates` (with `duplicate?` and `error?`), `skipped.unsupported`, `skipped.unreadable`, `scanLimited`.

   Save the answer to `/Volumes/PhotoEditing/lightcraft-work/tmp/nas-refresh-<library>/scan.json`, with
   `library.info` (photo count) at the time of the scan.
4. **Show the user the counts:** new photos by format and by top folder, missing, moved, changed, unreadable (name
   them: e.g. videos saved under a photo extension), unsupported files left out (videos, documents). Ask whether to
   apply.
5. **Apply** on the user's OK, and only if `library.info` still shows the photo count of the scan (otherwise scan
   again):
   - After `folder.scanChanges`: `folder.synchronize {path: "<NAS folder>", mode: "full", scanned: true,
     importNew: true, relinkMoved: true, removeMissing: false, readMetadata: false}`. With `scanned: true` it uses
     the scan the user saw and refuses if the folder changed since; one undo step.
   - After `library.importPreview`: `library.import {paths: ["<NAS folder>"], mode: "add"}`.
   - Watch `activity.list` until the import's row is gone, then build the previews of the folder's photos:
     `catalog.query {filter: {folder: "<NAS folder>", subfolders: true}}` (paged with `offset`/`limit`) for the ids,
     then `library.buildPreviews {ids, size: "standard", queue: true}`. Photos with previews already are skipped,
     so only the new ones are built; never build the whole library. Follow it with `library.previewProgress`.
   - Save the results (imported, relinked, failed, previews built) to `result.json` next to `scan.json`.
## Notes

- Videos (.mov, .mp4, .wmv, …) are reported unsupported by the import preview or come in as unreadable: LightCraft
  does not decode them. Report them; don't retry.
- A request answered "the app drew no frame for 5 s, so the request was not run" did not run: send it again.
- `catalog.query` without a filter lists only the current view; pass a `filter` (`{}` for the whole catalog).
- `changed` originals (same path, different size) are not updated by a synchronize: report them, and
  `photo.reload {ids}` them only on the user's OK.
- The raw control channel (no MCP) takes `{"id":1,"method":"engine.execute","params":{"command":"<id>","params":{…}}}`;
  `app.quit` is sent as its own method.
- The first refresh of a big NAS folder can take hours (about 5 photos a second for the import and 4–5 for the
  previews): report progress if asked, from the app's activity or `library.previewProgress`.
