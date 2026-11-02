The app reads NARA's public-use NUMIDENT release. Each set ships as files numbered 01 to 20, named `<SET>NN_PU.txt` in any case, inside a folder named after the set. The source for the layouts is the NARA PDFs in [`docs/nara/`](https://github.com/scotCW/NUMIDENT-viewer/tree/master/docs/nara).

## Getting the files

The data files aren't in this repository, and this project doesn't know of a current official download. NARA released these files, but it may no longer host them.

The files used to develop this app came from [sortedbyname.com](https://sortedbyname.com/sources/numident.html). **This project is not affiliated with that site and has not vetted it.** It currently publishes CSV files rather than the `.txt` files it used to distribute. The app reads only the `.txt` format described below, so CSV files must be converted first with [`numident-cli convert`](Command-Line-Tools#converting-csv-files).

## Record sizes

Every record in a set is the same length, so record *i* starts at byte *i* × record size.

| Set | Contents | Characters per line | Terminator | Record size |
|---|---|---:|---|---:|
| NUMSS5 | SS-5 applications and changes | 500 | LF | 501 |
| NUMCLM | Life and death benefit claims | 499 | LF | 500 |
| NUMDEATH | Death records with up to 3 postings | 487 | CRLF | 489 |

A file whose size isn't a whole number of records is flagged as a truncated copy.

## Field layouts

Columns are 1-based and inclusive. `Layout.swift` is the authoritative definition.

**All sets:** reference number 1–11, SSN 13–21, entry code 27, cycle date 29–36, first name 37–51, middle name 53–67, last name 69–88, suffix 90–93, date of birth 97–104, sex 105.

**NUMSS5 adds:**
- Interview code 12, citizenship 22, district office code 23–25, form code 26, print code 28, race 106
- Mother's name 107–121, 123–137 and 139–158
- Father's name 164–178, 180–194 and 196–215
- Birth city 221–232, state or country 234–235, foreign-born flag 236
- Other name 237–251, 253–267 and 269–288
- Signature name 297–311, 313–327 and 329–348
- Signature code 354, date-of-birth-changed flag 362, prior date of birth 363–370
- Conversion indicator 498, entry subcode 499, delete flag 500

**NUMCLM adds:**
- Parents and birthplace in the same columns as NUMSS5
- Field office address 237–281, which is not a birthplace
- Claim date 282–289, date of onset 290–297, death date from the claim 298–305
- Conversion indicator 498, delete flag 500

**NUMDEATH** has three repeating postings at offsets 0, 150 and 300 from the block below, then the number of postings at column 487. The names here include overflow columns, so they differ slightly from the shared layout.
- Name 37–52, 53–68 and 69–89, suffix 90–93, date of birth 97–104, sex 105
- Other number (CAN/HUN) 107–115, record ID 116, proof of death 117, program 118
- Residence ZIP 119–127, lump-sum ZIP 128–136, source of death 142–143, verified EDR 144
- **Date of death 145–152**, death certificate number 153–178, posting date 179–186

## Quirks

- **Partial dates:** date of birth, death and claim dates are `MMDDCCYY`; cycle and posting dates are `CCYYMMDD`. Either may have `X` for an unknown part, such as `06XX1974` or `193611XX`. `PartialDate` keeps these, displays them like `1974-06-??`, and still matches them in year searches.
- **Sort order:** files aren't globally sorted by SSN. Each has a short out-of-order leading block of 17–54 records, then one long sorted run. Every file spans the full SSN range, so you can't choose a file by SSN.
- **Separator records:** all-`Z` records sit between batches and appear where SSNs are masked.
- **Several records per SSN:** one SSN can have several records, with different names, across all three sets. Merging them is the job of `PersonSummary`.
- **Filesystem clutter:** on exFAT drives macOS leaves `._*` and `.DS_Store` files. The catalog ignores them.

## Health checks

`Catalog.inspect` flags these problems, and the app's banner reports them:

- Missing files or folders, or an unmounted volume
- Empty or unreadable files
- Files much smaller than their siblings
- A last line with no newline, or a size that isn't a whole number of records
- A first line in the wrong format
