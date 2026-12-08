# #1223 reader check: Assamese and Punjabi (Team 2, Data B)

One sheet per language, 150 documents each: 50 drawn at random from each of the language's three packs, mixed so the
packs do not come in blocks. This is the native-reader check of `teams/02-data-b/supply/new_langs_v1.md` §4, with the
columns of the task 0 sheet (#1060).

| Sheet | Language | Packs |
|---|---|---|
| [`as_reading_sheet.csv`](as_reading_sheet.csv) | Assamese | `ind-as-fw2`, `ind-as-sangraha-v`, `ind-as-indiccorp` |
| [`pa_reading_sheet.csv`](pa_reading_sheet.csv) | Punjabi | `ind-pa-fw2`, `ind-pa-sangraha-v`, `ind-pa-indiccorp` |

## What to fill in

Read each row's `text` and fill the four columns on the right. Please read on your own; don't discuss rows with others
until you have finished.

| Column | Write |
|---|---|
| `language` | the language the document is mostly in, e.g. `Assamese`, `Bengali`, `English`, `Hindi`; `can't tell` if you can't |
| `mostly_english` | `yes` if most of it is English, otherwise `no`; `can't tell` if unsure |
| `romanised` | `yes` if the language is written in Latin letters (e.g. Assamese typed in English letters), otherwise `no` |
| `notes` | optional: mixed with another language, a list or menu, broken text, anything odd |

## Please keep

- The `row` column as it is: answers are matched back by `row`. Don't sort, add or delete rows.
- `doc_id` and `chars` as they are. A spreadsheet may show a few `doc_id`s as numbers; that's fine, `row` is the key.
- The `text` is the document as stored (no clean-up, zero-width joiners kept), cut at 1,500 characters; `chars` is the
  full length. Phone numbers in the Assamese sheet are replaced with `<PHONE>`.

## Send it back

Attach the filled CSV in a comment on [issue #2](https://github.com/shankarpandala/era-v5-lab/issues/2) of this fork, with the date you read it
(not in the lab repo or a chat channel). Questions: ask Shankar.

The sheets are random samples from public datasets on Hugging Face (FineWeb-2, Sangraha, IndicCorpV2). They are kept on
this branch for the readers only; it is not part of the lab repo.
