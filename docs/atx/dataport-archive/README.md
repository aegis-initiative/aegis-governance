# ATX-1 IEEE DataPort record archive

This directory holds a copy of every file served by the five ATX-1 dataset
records on IEEE DataPort, downloaded on 2026-12-09 by the record owner.

IEEE announced on 2026-12-09 that DataPort becomes read-only on 10 February
and is retired at the end of March 2027. IEEE states that the dataset DOIs
will be preserved. This archive is the owner's copy of what was deposited.

## Contents

Each zip holds the files of one DataPort record exactly as served. The
dataset files sit at the top level under the file names DataPort gave them.
The two documentation files of each record are under `documentation/`.
`SHA256SUMS` lists the SHA-256 of every file inside the zips.

| Version | DOI | Archive | Dataset files | Documentation files |
|---|---|---|---|---|
| v1.0 | [10.21227/f87b-1d57](https://doi.org/10.21227/f87b-1d57) | `atx-1-v1.0-dataport-record.zip` | 4 | 2 |
| v2.1 | [10.21227/015v-9641](https://doi.org/10.21227/015v-9641) | `atx-1-v2.1-dataport-record.zip` | 7 | 2 |
| v2.2 | [10.21227/7c9p-6150](https://doi.org/10.21227/7c9p-6150) | `atx-1-v2.2-dataport-record.zip` | 8 | 2 |
| v2.3 | [10.21227/jr43-0571](https://doi.org/10.21227/jr43-0571) | `atx-1-v2.3-dataport-record.zip` | 11 | 2 |
| v2.4 | [10.21227/edxj-ka42](https://doi.org/10.21227/edxj-ka42) | `atx-1-v2.4-dataport-record.zip` | 10 | 2 |

The zips were assembled locally from the downloaded files. DataPort serves
v1.0, v2.1 and v2.2 as individual files only. The v2.3 and v2.4 records also
serve a complete bundle zip, which is kept inside the matching archive.

## Differences between the records and the repository

These were observed while assembling the archive. Nothing on DataPort or in
the repository was changed.

- **v2.2 has no ATX-1 STIX bundle on DataPort.** The link labelled "STIX 2.1
  Bundle" delivered `acf-1-bundle.json`. The ATX-1 bundle for v2.2 is in this
  repository at tag `atx-1-v2.2`.
- **v2.3 and v2.4 have no separate schema file on DataPort.** The link
  labelled "JSON Schema for technique validation" delivered
  `atx-1-techniques_0.json`, which is identical to the technique database
  file of the same record. The schema is inside the complete bundle zip.
- **v2.4 has no separate ATX-1 STIX bundle link.** The bundle is inside the
  complete bundle zip.
- **The deposited bundle zips are not the zips in `docs/atx/v2/`.** The
  `atx-1-v2.3.zip` and `atx-1-v2.4.zip` served by DataPort differ in checksum
  from the files of the same name in this repository. The deposited v2.3 zip
  has 14 entries and no ACF-1 bundle.

Every version's content can also be rebuilt from the `atx-1-v*` tags.
