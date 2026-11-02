The Swift package in `swift/` has one library, three executables and a test target. It has no third-party dependencies.

| Target | Role |
|---|---|
| `NumidentCore` | Everything that reads or interprets the data. It has no UI code. |
| `NumidentViewer` | The SwiftUI app |
| `numident-cli` | A command-line front end to `NumidentCore` |
| `numident-gen` | Writes synthetic data in the real format |
| `NumidentCoreTests` | Unit tests for `NumidentCore` |

## NumidentCore files

| File | Responsibility |
|---|---|
| `Layout.swift` | Dataset kinds, record sizes and field definitions |
| `Codes.swift` | Code tables transcribed from NARA's documentation |
| `PartialDate.swift` | Dates with unknown parts, such as `06XX1974` |
| `Soundex.swift` | Soundex codes for names |
| `Catalog.swift` | Finds the files and builds the dataset health report |
| `Query.swift` | `SearchQuery` and the compiled matcher |
| `Record.swift` | `NumidentRecord`, decoded from a raw line on demand |
| `Scanner.swift` | The streaming line scanner and SSN binary search |
| `SearchEngine.swift` | Runs a search and reports its progress |
| `LastNameIndex.swift` | Reads and builds the optional last-name index |
| `CSVConverter.swift` | Rebuilds fixed-width files from CSV |
| `Person.swift` | Merges an SSN's records and writes coverage notes |
| `Synthetic.swift` | The test data generator |

## How a search flows

1. `Catalog.scan(root:)` inspects the data folder and returns a `DatasetHealth`, listing each file and any problems with it.
2. The front end builds a `SearchQuery` and passes it with the selected `CatalogFile`s to `SearchEngine`.
3. `SearchEngine.run` drops the sets that can't contain a queried field and picks a method for each file:
   - **Valid SSN:** binary search.
   - **Last name, with an index supplied:** read only the candidate records, where that's cheaper.
   - **Anything else:** a full scan.
4. `CompiledQuery` tests each record. The raw-bytes version lets a scan reject lines without allocating anything.
5. Results arrive as an `AsyncStream<SearchEvent>`. A ticker emits batched matches and a progress snapshot every 0.25 seconds.

See [[Search Engine]] for the details.

## Design rules

- **The text files are the database.** Nothing is imported, and only the optional [[Last-Name Index]] and a small cache of SSN run maps are ever written.
- **Partial data is normal.** The app works with whatever files are present and reports what's missing.
- **The app must run on older hardware.** It targets Intel Macs using OpenCore Legacy Patcher, which is why it uses only standard controls and limits how often the UI updates. See [[App Structure]].
