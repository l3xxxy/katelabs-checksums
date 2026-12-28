# katelabs archive checksums

Daily SHA-256 checksums of the katelabs news archive (https://katelabs.io). There are no headlines
here, only checksums. They make it possible to show later that archived records were not changed.

## What these checksums prove, and what they do not

A checksum proves that the records of that day have not changed **since the checksum was published**.

The checksums of all days before this repository was created were computed together, on one date, given
in `computed_at`. For those days they prove that nothing has changed since that date. They do not prove
anything about the time before it, and in particular not since 2024, when the archive begins.

## Files

`checksums.csv`, one line per UTC day:

| field | meaning |
|---|---|
| `day` | the UTC day in which the records were saved |
| `rows` | number of records saved that day |
| `day_hash` | SHA-256 of the records of the day |
| `chain_hash` | SHA-256 of the previous line's `chain_hash` followed by this `day_hash`, as text; before the first day stand 64 zeros |
| `computed_at` | the actual time of computation, UTC |

`days/YYYY/YYYY-MM-DD.csv` repeats the line of one day. `days/YYYY/YYYY-MM-DD.csv.ots` is its
[OpenTimestamps](https://opentimestamps.org) proof. A commit date can be forged; a timestamp anchored in
the Bitcoin blockchain cannot. A new proof is completed within about a day, once it is in a block.

    ots verify days/2026/2026-12-28.csv.ots

## How a day is computed

1. Take all records whose `ingested_at` falls in the UTC day. Records later taken out of the working
   archive are kept apart and still count.
2. Write each as one line of JSON without spaces, UTF-8, non-Latin letters not escaped, ending in `\n`,
   with the fields in this order: `id`, `published_at`, `ingested_at`, `domain`, `url`, `title`. Times
   are ISO 8601, UTC, with three digits of milliseconds and `Z`. An empty value is `null`.
3. Sort the lines by `id`, byte by byte, and take SHA-256 of all of them together.

Example, two records:

    {"id":"a1","published_at":"2026-10-29T21:07:39.000Z","ingested_at":"2026-10-29T21:15:01.000Z","domain":"example.com","url":"https://example.com/1","title":"First title"}
    {"id":"b2","published_at":"2026-10-29T21:23:00.000Z","ingested_at":"2026-10-29T21:30:01.000Z","domain":"example.org","url":"https://example.org/2","title":"Второй «заголовок»"}

    day_hash    567849ec8f8110021f34c2aa133d3baffa2d077a20ebcb5446bc34106b53a914
    chain_hash  bcc7aaeea77543d6f1c41e1fead4860ada2a630cb04ddc19daa6625131cb3839

A record is never edited. If one turns out to be wrong, the correction is written down separately, with
its time and reason, and the record and its checksum stay as they are.
