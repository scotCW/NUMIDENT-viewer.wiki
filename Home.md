NUMIDENT Viewer is a native macOS app for searching the National Archives' public-use NUMIDENT files directly from their text files, with no import or database. This wiki explains how the code works. To install or use the app, see the [latest release](https://github.com/scotCW/NUMIDENT-viewer/releases/latest) and the [app README](https://github.com/scotCW/NUMIDENT-viewer/blob/master/swift/README.md).

## Pages

| Page | Read it to learn |
|---|---|
| [[Architecture]] | How the code is divided and how a search flows through it |
| [[Data Format]] | The fixed-width files, record layouts and their quirks |
| [[Search Engine]] | Full scans, SSN lookups, concurrency and cancellation |
| [[Last-Name Index]] | The optional index, its file format and when it's used |
| [[App Structure]] | The SwiftUI app: state, views and debug hooks |
| [[Command-Line Tools]] | `numident-cli` and the `numident-gen` test data generator |
| [[Building and Releasing]] | Builds, the icon, notarization and publishing a release |
| [[Testing]] | The unit tests and their data |
| [[Contributing]] | Project rules and common pitfalls |

## Repository layout

| Path | Contents |
|---|---|
| `swift/` | The maintained app, CLI, generator and tests |
| `go/` | An earlier web version, now deprecated |
| `gramps-forms/` | Gramps Form addon definitions for NUMIDENT sources |
| `docs/nara/` | NARA's record layout PDFs |
| `PLAN.md` | The original plan. Parts of it describe the Go version |

The data files aren't in the repository: see [Getting the files](Data-Format#getting-the-files). The code is licensed under the Unlicense. This project is not affiliated with or endorsed by SSA or NARA.
