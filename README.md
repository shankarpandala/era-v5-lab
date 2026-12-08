# #1529 reader check: the Bengali-pack row (Team 2, Data B)

The `U+200B` card `DB-A1-003` on #1529 changes one document in sample v0's `ind-bn-sangraha-v`. This sheet shows that
document's two changes, one per row, in the columns of Team 1's reader sheets (#1463).

| Sheet | Pack | Document | Rows |
|---|---|---|---|
| [`bn_reading_sheet.csv`](bn_reading_sheet.csv) | `ind-bn-sangraha-v` | `df2e44b5a7ef9b6a` | 2 |

**Note:** the document is in the Bengali pack, but its text is Hindi in Devanagari (no Bengali letters). Please read it
as Hindi.

## How to read a row

- `before` is the text around the change, with the change between `⟦` and `⟧`. `after` is the same place after the rule.
- Invisible characters show as `<XXXX>` (`<200B>` is the zero-width space the rule deletes); `⏎` is a line break.
- `v14_action` and `rule_then_v14_action` are what the cleaner v1.4 does to the whole document without and with the rule
  (`fix` both times here: the document is kept).

## What to fill in

| Column | Write |
|---|---|
| `label` | `right` if the `after` text is what the writer meant, `harm` if the rule damaged it, `unsure` if you can't tell |
| `note` | optional: why, if `harm` or `unsure` |

Please edit only `label` and `note`, and keep every other column and row as it is.

## Send it back

Attach the filled CSV in a comment on [issue #2](https://github.com/shankarpandala/era-v5-lab/issues/2) of this fork, with the date you read it
(not in the lab repo or a chat channel). The text is from sample v0, which comes
from public datasets; this branch is for the reader only and is not part of the lab repo.
