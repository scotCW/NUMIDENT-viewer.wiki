`NumidentViewer` is a SwiftUI app that needs macOS 13 or later. All of its state is in one `ObservableObject`.

| File | Contents |
|---|---|
| `NumidentViewerApp.swift` | App entry point, menu commands, the About panel, settings |
| `AppModel.swift` | `AppModel`, stored settings, and `FilterText` for the results filter |
| `ContentView.swift` | Health banner, sidebar, search form, progress panel, results table, filter bar |
| `PersonView.swift` | The person sheet, raw record view and copy actions |
| `DebugHooks.swift` | Environment variables for scripted checks |

## AppModel

`AppModel` runs on the main actor and owns:

- **Dataset:** the health report and the selected files
- **Search:** the query, progress, results and summary
- **Results display:** filter text, sort order and the filtered, sorted `displayed` list
- **Index:** the open index and any build in progress
- **Person sheet:** the current request and merged `PersonSummary`

Sorting and filtering work only on results already in memory, so they never touch the drive. The table shows 500 rows at a time with *Load more*.

Settings are stored in `UserDefaults` under the keys in `Defaults`.

## Results filter

`FilterText` parses what's typed in the ⌘F bar. Every word must appear, in any order and any case. A plain word matches anywhere in the record. These prefixes limit a word to one field: `first:` `middle:` `last:` `name:` `father:` `mother:` `place:` `born:` `died:` `ssn:` `set:`.

## Person view

Opening a person runs an SSN lookup across the selected files, then `PersonSummary` merges the records:

- Each name, date and place is shown with the record it came from.
- Conflicts between records are highlighted.
- A timeline covers applications, claims and all three death postings.
- `Coverage.notes` warns when missing files make an absence inconclusive.

The copy actions use `Pasteboard`. `grampsCitation` produces the form the [Gramps forms](https://github.com/scotCW/NUMIDENT-viewer/tree/master/gramps-forms) expect, where the number after `@` is the byte offset:

```text
Reference No.: 65008336075, File: NUMCLM01_PU.txt @ 2500
```

Some death records have no reference number, which reads `none`.

## Older Macs

The app has to run on Intel Macs using OpenCore Legacy Patcher, where Electron-based apps glitch and GPU-heavy drawing is a risk. So:

- Use only standard controls, with no Electron, web views, Metal, custom drawing or animations.
- Keep all I/O off the main thread.
- Keep UI updates to at most 4 a second during a scan.

## Debug hooks

`DebugHooks.swift` reads these variables, and only for scripted checks:

| Variable | Effect |
|---|---|
| `NUMIDENT_DATA` | Data folder to use. **This is saved to the app's settings, so delete it afterward.** |
| `NUMIDENT_SEARCH_LAST` | Last name to search for on launch |
| `NUMIDENT_PERSON` | SSN to open in the person view |
| `NUMIDENT_EXPAND` | Expand the raw records in the person view |
| `NUMIDENT_SNAPSHOT` | PNG path to save the window to |
| `NUMIDENT_SNAPSHOT_DELAY` | Seconds to wait before the snapshot |
| `NUMIDENT_QUIT` | Quit after the snapshot |
