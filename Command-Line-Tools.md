Neither tool is in the release DMG. Build them from `swift/`:

```bash
swift build -c release --product numident-cli
swift build -c release --product numident-gen
```

`./build-app.sh` also puts a universal `numident-cli` in `dist/`.

## numident-cli

```text
numident-cli health <data-dir>
numident-cli ssn <data-dir> <SSN> [--sets NUMSS5,NUMCLM,NUMDEATH]
numident-cli search <data-dir> [options]
numident-cli bench <data-dir> [--sets ...] [--concurrency N]
numident-cli index <data-dir>
numident-cli index-info <data-dir>
numident-cli convert <csv|-> <out.txt> --set <SET> [--report FILE]
```

| Command | Purpose |
|---|---|
| `health` | Print the dataset health report |
| `ssn` | Look up one SSN |
| `search` | Run a search |
| `bench` | Measure read speed |
| `index` | Build or rebuild `LASTNAME-INDEX` |
| `index-info` | Show what the index covers |
| `convert` | Rebuild a fixed-width file from a CSV |

### Search options

| Option | Meaning |
|---|---|
| `--last`, `--first`, `--middle` | Name parts |
| `--mode exact\|prefix\|soundex` | How names match |
| `--other-names` | Include SS-5 other and signature names |
| `--dob-from`, `--dob-to` | Birth year range |
| `--death-from`, `--death-to` | Death year range |
| `--city`, `--state` | Birthplace |
| `--father-first`, `--father-last` | Father's name |
| `--mother-first`, `--mother-last` | Mother's name |
| `--sex male\|female\|unknown` | Sex |
| `--sets` | Comma-separated sets to read |
| `--concurrency N` | Files read at once |
| `--limit N` | Stop after this many matches |
| `--quiet` | Reduce output |
| `--no-index` | Ignore the last-name index |

For example:

```bash
numident-cli search /path/to/NUMIDENT --last SMITH --first EDWARD --sets NUMSS5,NUMDEATH
```

### Converting CSV files

```text
numident-cli convert <csv|-> <out.txt> --set NUMSS5|NUMCLM|NUMDEATH [--report FILE]
```

This rebuilds the fixed-width files the app reads from a CSV whose fields, joined together, make a whole record. `CSVConverter.swift` does the work.

- **Safe to rerun:** it never overwrites an existing file, and writes `<out>.partial` until the output is complete. Only one conversion can write a given output at a time.
- **Malformed rows:** rows with the wrong field count or width are skipped and listed by their line number in the CSV, without their contents. An unmatched quote stops the conversion, and so do 1,000 skipped rows with no record written, which usually means the wrong set.
- **Header:** a header row is optional.
- **Unchanged data:** bytes are copied as they are, and the right line ending is added for the set. A CSV with masked records produces masked records.

Name each output `<SET>NN_PU.txt` and put it in that set's folder.

The logic matched real NUMCLM CSV files when first written as a script. The tool itself has been tested only on synthetic data, and CSV files for NUMSS5 and NUMDEATH haven't been seen. Check the output with `numident-cli health`, and compare a few records before relying on it.

## numident-gen

This writes made-up data in the exact real format, including record sizes, line endings, out-of-order blocks, `Z` separators, partial dates and multiple death postings.

```bash
swift run -c release numident-gen /tmp/fixture --fixture
swift run -c release numident-gen /tmp/synth1g --target-gb 1
```

| Option | Meaning |
|---|---|
| `--fixture` | A preset with NUMCLM 02–11 missing and NUMDEATH03 truncated |
| `--target-gb N` | Roughly how much data to write |
| `--persons N` | How many people to generate |
| `--seed N` | Random seed |
| `--missing SET:numbers` | Leave out files, such as `NUMCLM:2-11` |
| `--truncate SET:numbers` | Truncate files, such as `NUMDEATH:3` |
