A last-name search normally reads every file. The optional index in `LastNameIndex.swift` avoids that by mapping each surname to the records that carry it.

**It's never built automatically.** The user starts a build with *Build index…* or `numident-cli index`, and the app's *Use for last-name searches* setting is off by default.

On the full dataset, a build took about 9 minutes and produced 635 MB, covering 2.95 million surnames and 146.8 million records. A surname with 185 matches then took about 0.5 seconds, compared with almost 8 minutes for a full scan.

## On-disk format

The index lives in `LASTNAME-INDEX/` in the data folder.

| File | Contents |
|---|---|
| `manifest.json` | Format version, build date, counts, and each covered file's set, name, size and modification time |
| `names.bin` | Sorted surnames, with where each one's list starts |
| `postings.bin` | The lists of records |

A record is identified by `fileNumber << 32 | byteOffset`. Each surname's list holds these in ascending order as delta-coded varints.

Surnames are collected from every last-name position:
- **NUMSS5:** the card, other and signature names
- **NUMCLM:** the claim name
- **NUMDEATH:** all three death postings

## Lookup

`matchingSurnames` finds the surnames matching a query:

| Mode | How |
|---|---|
| Exact | Binary search of the sorted names |
| Prefix | Binary search, then walk forward while the prefix matches |
| Soundex | A table of each surname's code, computed on first use |

`candidates` then merges their lists, grouped by file. If more than 3,000,000 records would match, it returns `nil` and the search falls back to a full scan.

## Choosing per file

`SearchEngine.indexPlan` decides for each file:

- **Not covered by the index:** a full scan. This applies to any file added or changed since the build, detected by name, size and modification time.
- **More candidates than `size / fetchCost`:** a full scan, since seeking to each one would be slower. `fetchCost` is 50,000.
- **Otherwise:** `SearchEngine.fetch` reads just the candidate records.

## Why results match a full scan

The index only narrows down which records to read. The normal matcher still checks every candidate, including other name conditions. A false candidate is harmless, but a missing one would lose a result, so **the builder must index every surname position the matcher can search**. If you add one to the matcher, add it to `LastNameIndexBuilder.surnameColumns` and bump `formatVersion`.

`numident-cli search --no-index` skips the index, for comparing results.
