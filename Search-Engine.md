`SearchEngine.run` in `SearchEngine.swift` chooses how to read each file. There are three methods, and the first that applies is used:

| Query | Method | Typical cost |
|---|---|---|
| Contains a valid SSN | Binary search within sorted runs | A few reads per file |
| Contains a last name, index supplied and cheaper | Read candidate records with `pread` | One read per candidate |
| Anything else | Full scan | Every byte of every selected file |

Files the query can't apply to are skipped, with a reason. For example, SS-5 records have no death date.

## Full scans

`LineScanner` in `Scanner.swift` handles the scan:

1. Each worker reads 4 MB chunks with `read()` into one reusable `ScanBuffer`. Buffers come from a `BufferPool`.
2. It splits lines with `memchr` and carries any partial line into the next chunk. It handles either terminator.
3. `CompiledQuery.matches(_:kind:)` compares fixed columns directly in the buffer, with no allocation per line.
4. A `NumidentRecord` is built only for a match.

Memory use stays around concurrency × 4 MB, plus the results.

## SSN lookups

`SSNIndex` can't simply binary-search a whole file, because of the out-of-order leading block described in [[Data Format]]. Those SSNs can fall inside the main run's range, so sampling alone can't see them. On first use it builds a `RunMap` for the file:

1. Read the first 16,384 records in full and record every drop in SSN.
2. Sample the rest at 1,024 points. Where the SSN drops between two samples, read that window to find the exact boundary.
3. Cache the result in `~/Library/Caches/NumidentViewer/runmaps-v2.json`.

Lookups then binary-search each run by record index, skipping separator records.

| Situation | What happens |
|---|---|
| More than 64 runs | Not searchable this way, so it falls back to a full scan |
| Variable-length lines, still sorted | Binary search that resyncs to the next newline |
| Variable-length lines, not sorted | Full scan |

**If you change run detection, bump `runMapVersion`** so stale cached maps are discarded.

## Concurrency

- Files are processed by a `TaskGroup`, with blocking I/O on a dedicated queue.
- Full scans are limited by `SearchOptions.concurrency`, default 2. On a spinning disk 1 is faster, because parallel reads make the head seek.
- SSN and index lookups read little, so they run at least 8 files at once.
- Files served by the index go first, so their results appear immediately.

The drive is usually the limit, not the parser. With files already in memory, the scanner reads 5.4 GB/s on one thread on an M3 Pro.

## Progress, cancellation and limits

- A ticker emits `.matches` and `.progress` events every 0.25 seconds. The app never gets more than about 4 UI updates a second from this.
- `CancelToken` is checked between chunks, so a scan stops within one chunk and keeps its matches so far.
- `SearchOptions.resultCap`, default 10,000, stops the search once reached.
- A failed file doesn't stop the search: it's recorded as a `FileOutcome`, and `.fileFailed` is emitted.
