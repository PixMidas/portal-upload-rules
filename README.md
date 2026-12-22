# Portal upload rules

File upload limits read from official government, exam and university portals, one row per rule, each with the official document it came from and the date we read it.

When an application portal rejects a photo or a PDF, the reason is almost always a number: a maximum (or minimum) file size, a format, or a pixel size. Those numbers are scattered across PDF notices, FAQs and user manuals, and blog summaries often get them wrong. This dataset collects the numbers we could read in a primary source, and says plainly when the source states no limit.

- **Rows:** 79 rules, 17 countries, 53 organisations (last rule read 2026-12-22)
- **Files:** [`portal-upload-rules.csv`](portal-upload-rules.csv) and [`portal-upload-rules.json`](portal-upload-rules.json) (same content)
- **Browse it as a table:** https://www.pixmidas.com/portal-upload-rules/
- **Licence:** [CC BY 4.0](LICENSE). Credit "PixMidas, Portal upload rules" and link to https://www.pixmidas.com/portal-upload-rules/

## Columns

| Column | Meaning |
|---|---|
| `id` | Stable row identifier |
| `country`, `organization` | Who sets the rule |
| `process`, `document` | Which application and which upload (photo, signature, PDF...) |
| `accepted_formats` | Formats the source names, separated by `; ` (empty if none named) |
| `limit_type` | What kind of limit the row has. See the values below |
| `min_size_kb`, `max_size_kb` | Size limits in KB as written by the source (1 MB is stored as 1000) |
| `max_files`, `max_total_kb` | Count and combined-size limits, when stated |
| `dimensions` | Pixel or printed size, when stated |
| `notes` | The exact wording and any caveat (scope, ambiguity, dead link) |
| `source_title`, `source_url`, `source_date` | The primary source and the date printed on it |
| `last_verified` | The date we last read the source |

### Values of `limit_type`

| Value | Meaning |
|---|---|
| `max` | The source sets a maximum file size |
| `min` | The source sets a minimum file size only |
| `range` | The source sets both a minimum and a maximum |
| `none-stated` | We read the source and it gives no file size |
| `no-upload` | No photo file is uploaded: it is captured live or taken in person |
| `unverified` | We could not confirm a size in the official source, so none is given. Check the source link |

## Rules for adding a row

1. The number must come from the official document or portal page, never a blog, forum or coaching site.
2. Quote the wording in `notes` when it is ambiguous ("less than 25KB", "up to 1 MB").
3. If the source states no limit, record `none-stated`. Do not fill in a number from elsewhere.
4. Record the date printed on the source and the date you read it.

Corrections are welcome: open an issue with the source link.

## Caveats

This is a growing list, not a complete one. Rules change with every notice, so check the current document before you submit anything. It is not legal or official advice.

## Who maintains it

[PixMidas](https://www.pixmidas.com), a set of free image and PDF tools that run in the browser without uploading files. We are not neutral (our tools help people meet these limits), so every row links to its source for you to check. The site's copy of this data is the canonical one; this repository mirrors it.
