Work on the Swift app in `swift/`. The Go version in `go/` is deprecated and gets no new features. Agents should also read [`AGENTS.md`](https://github.com/scotCW/NUMIDENT-viewer/blob/master/AGENTS.md).

## Project rules

- **Older Macs must keep working.** See the older Macs section of [[App Structure]].
- **No third-party dependencies** without discussing it first.
- **No secrets** in the app or repository.
- **No SSA seal or anything resembling it,** and nothing implying a connection to SSA or NARA. Federal law restricts this: see [42 U.S.C. § 1320b-10](https://www.law.cornell.edu/uscode/text/42/1320b-10).
- **No data files and no new real records.** These are real people's records, even though they're public. See [[Testing]].

Contributions are released under the Unlicense, like the rest of the code.

## Common pitfalls

| If you… | Remember to… |
|---|---|
| Add a source file to the app or `NumidentCore` | Add it to its target in the Xcode project |
| Change how sorted runs are detected | Bump `runMapVersion` |
| Add a searchable surname position | Update `surnameColumns` and bump the index `formatVersion` |
| Assume a file is sorted | Read about leading blocks in [[Data Format]] first |
| Add a field to the matcher | Add it to the raw-line `matches`, which the record version calls |
| Update the UI during a scan | Go through the throttled progress events |
| Use `NUMIDENT_DATA` | Delete the setting it saves afterward |

## Reporting problems

Report security problems privately through the repository's **Security** tab. Use Issues for everything else, and don't paste real records into them beyond what the problem requires.
