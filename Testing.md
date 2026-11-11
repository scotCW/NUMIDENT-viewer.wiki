The 49 unit tests in `swift/Tests/NumidentCoreTests` cover `NumidentCore`. Run them from `swift/`:

```bash
swift test
```

They need no data drive. They generate their own synthetic data, and also use a few sample lines from the public release. The SwiftUI views have no unit tests.

| Test file | Covers |
|---|---|
| `LayoutTests.swift` | Field layouts, partial dates, Soundex and query matching |
| `CatalogTests.swift` | File discovery and health checks |
| `ScannerTests.swift` | The line scanner and SSN lookups |
| `SearchEngineTests.swift` | Progress, cancellation, result limits, set selection, I/O errors and person merging |
| `LastNameIndexTests.swift` | Building the index and using it in searches |
| `CSVConverterTests.swift` | CSV parsing, record rebuilding, skipped rows and refusing to overwrite |
| `GoldenLines.swift` | Sample lines used by the other tests, not tests itself |

## Test data

- **Prefer synthetic data.** Use `numident-gen` (see [[Command-Line Tools]]) or `Synthetic.swift`. Its names are all made up.
- **Don't add real records.** The existing golden lines come from NARA's public release and check the layouts against the real format. Real data files must never be committed.
- **Keep the generator realistic.** If you discover a new quirk in the real files, add it to the generator and test it.

## Checking against real data

Some problems only appear on the real files. These checks are worth running after changing the scanner, the matcher or the index:

1. Compare a search with and without the index, using `numident-cli search --no-index`. Results must be identical.
2. Look up a sample of known SSNs and confirm that each is found.
3. Run `numident-cli bench` to look for slowdowns.

## Scripted UI checks

The app has no UI tests, but the [debug hooks](App-Structure#debug-hooks) can open a search or person view and save a screenshot of the window. Scripted runs that use `NUMIDENT_DATA` leave that folder in the app's settings, so delete it afterward.
