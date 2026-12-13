# #809 reader audit: `ind-te-sangraha-s` (Team 2, Data B)

The 25 documents of issue [#809](https://github.com/theschoolofai/era-v5-lab/issues/809) of the lab repo: the day-4 draw
(`random.Random(4)`, 25 documents) from the cleaned shard `ind-te-sangraha-s-train-000000`, Sangraha's
machine-translated Telugu. They are the output of the code in the issue text.

| File | What |
|---|---|
| [`read_D4/ind-te-sangraha-s-train-000000/`](read_D4/ind-te-sangraha-s-train-000000) | one `<doc_id>.txt` per document, the text as stored (zero-width joiners kept) |
| [`documents.tsv`](documents.tsv) | `shard`, `doc_id`, `chars` and the sha256 of each text |

## What to do

Follow the issue text of #809: the codes to look for, the file `teams/02-data-b/audit/day_D4_te_sangraha_s.md` in
#527's format (`doc_id | shard | verdict | code | offset | note`), and the pull request ("Refs #809").
Only IDs, codes and offsets go into the lab repo, never document text.

The documents are a random sample of a public dataset on Hugging Face (Sangraha). They are on this branch for the
reader only; it is not part of the lab repo. Questions: ask Shankar.
