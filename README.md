# Chatgaiya–Bangla: A Benchmark Dataset Collection for Chittagonian Dialect Translation

![Pairs](https://img.shields.io/badge/cleaned_pairs-36%2C963-blue)
![Sources](https://img.shields.io/badge/sources-8-green)
![Languages](https://img.shields.io/badge/languages-ctg_%7C_bn-orange)
![Licence](https://img.shields.io/badge/licence-per_source-lightgrey)

**36,963 cleaned parallel pairs** in **Chatgaiya / Chittagonian** (চাটগাঁইয়া, ISO 639-3: `ctg`) and **Standard Bangla** (`bn`), both in Bangla script. The collection brings together eight sources in one format: our own corpus, [**Chatgaiya_Kotha**](https://doi.org/10.17632/w9pynks476.1), and seven published datasets.

**Use it for:** machine translation in both directions, dialect normalization, lexicon building and dialect identification.

> ⚠️ **Content warning:** some files contain vulgar and insulting language. About half of `bidwesh.xlsx` is labelled hate speech by its authors. Filter it before any public-facing use.

## Examples

| ID | Standard Bangla | Chatgaiya |
|---|---|---|
| CK-00005 | এই মিষ্টি থেকে অর্ধেক আমাকে দাও। | এই মিষ্টির তুন আদা আঁরে দে। |
| CK-04007 | খালু, গ্রামের বাড়ি যাবেন কবে? | অহালু, গ্রামর বাড়িত হত্তে যাইবেন? |
| CK-05184 | হ্যাঁ, শুক্রবারে যাই | অয়অ, শুক্কুরবাদ্দিন যাইদি |

## Datasets

| File | Source | Cleaned pairs | Licence |
|---|---|---:|---|
| `chatgaiya_kotha.xlsx` | [Chatgaiya_Kotha](https://doi.org/10.17632/w9pynks476.1) (**ours**) | 12,805 | CC BY 4.0 |
| `kothon.xlsx` | [Kothon](https://doi.org/10.17632/2fv6vf9v2z.4), Chittagonian part | 8,085 | CC BY 4.0 |
| `chatgaiya_alap.xlsx` | [ChatgaiyyaAlap](https://doi.org/10.17632/wtms9xbkkw.1) | 4,009 sentences + 1,522 words | CC BY 4.0 |
| `bidwesh.xlsx` | [BIDWESH](https://doi.org/10.17632/bpkrvf882k.1), Chittagong part | 3,045 | CC BY 4.0 |
| `vashantor.xlsx` | [Vashantor](https://doi.org/10.17632/bj5jgk878b.2), Chittagong part | 2,499 | CC BY 4.0 |
| `onubad.xlsx` | [ONUBAD](https://doi.org/10.17632/6ft99kf89b.2), Chittagong part | 910 sentences + 1,399 words + 129 clauses | CC BY 4.0 |
| `chatga_boli.xlsx` | [Chatga-Boli](https://huggingface.co/datasets/parves776/Chatga-Boli) | 2,154 | **CC BY-NC 4.0** |
| `chatto_ban.xlsx` | [ChattoBan](https://doi.org/10.17632/mfsg573r9t.1), pairs matched by us | 406 | CC BY 4.0 |
| **Total** | | **36,963** (33,913 sentences) | |

## Repository structure

```text
├── README.md
├── Dataset_Description.md    # statistics, sources and licences
├── cleaned/                  # use this for training: one file per source
├── raw/                      # text before cleaning, same IDs
└── reports/
    ├── change_log.xlsx       # every word-level edit and removed row
    └── reviewed_rows.xlsx    # reviewed rows and overlaps between datasets
```

## Columns

| Column | Meaning |
|---|---|
| `id` | Stable ID, the same in `cleaned/` and `raw/` |
| `standard_bangla_sentence` | Standard Bangla text |
| `chatgaiya_sentence` | Chatgaiya text, in Bangla script |
| `subset` | Chatgaiya_Kotha only: `A_social`, `B_daily_dialogue` or `C_daily_life` |
| `split` | Vashantor and Chatga-Boli only: the official train / validation / test split |

Word and clause sheets use `_word` or `_clause` in place of `_sentence`. `raw/` has extra columns that trace each row to its source.

## Quick start

```bash
pip install pandas openpyxl
```

Run from the repository root:

```python
import pandas as pd

df = pd.read_excel("cleaned/chatgaiya_kotha.xlsx", sheet_name="sentences")
print(df[["standard_bangla_sentence", "chatgaiya_sentence"]].head())

# Split by Bangla sentence, so variants of one sentence stay on the same side
sentences = df["standard_bangla_sentence"].drop_duplicates()
test_sentences = sentences.sample(frac=0.1, random_state=42)
is_test = df["standard_bangla_sentence"].isin(test_sentences)
train, test = df[~is_test], df[is_test]
```

## Before you train or evaluate

- **Keep the repeated Bangla sentences.** Chatgaiya has no standard spelling, so one Bangla sentence can have several valid Chatgaiya versions.
- **Remove overlaps before merging files.** Some sentences appear in more than one source, and Chatga-Boli overlaps heavily with the others. See `reports/reviewed_rows.xlsx`.
- **Only Vashantor and Chatga-Boli have official splits.** For the other files, publish the split you use.
- **To compare with published Vashantor scores,** use `raw/vashantor.xlsx`.
- **Report results per source,** because style and spelling differ between files.

## Cleaning and limitations

Rule-based scripts, written with the help of an AI assistant, normalized Unicode, punctuation, spacing, digits and Standard Bangla spelling. Chatgaiya spelling variants were not merged. There are 2,595 logged edits and 766 removed rows.

Flagged rows were reviewed by the dataset owners; the other rows were not checked one by one during cleaning. The ChattoBan pairs were matched with the help of an AI assistant and have not been checked by a native speaker.

See [Dataset_Description.md](Dataset_Description.md) for statistics, sources and licences.

## Licence

**There is no single licence for this repository.** Each file keeps the licence of its source, shown in the table above.

- **Chatgaiya_Kotha** is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Chatga-Boli** is [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Leave out `chatga_boli.xlsx` for commercial use.
- The files here are **changed versions** of the published datasets. Credit the original authors and say that the text was changed.

## Citation

If you use Chatgaiya_Kotha, please cite:

```bibtex
@misc{rana2026chatgaiyakotha,
  author    = {Rana, Md Nurnabi and Akter, Sabrina and Dipon, Shomitra Dey},
  title     = {{Chatgaiya\_Kotha}: A Parallel Corpus of Chittagonian ({Chatgaiya}) and Standard {Bangla} for Dialect Translation and Normalization},
  year      = {2026},
  publisher = {Mendeley Data},
  version   = {1},
  doi       = {10.17632/w9pynks476.1}
}
```

If you use any other file, **cite its original dataset too**. Authors and DOIs are in [section 4.2 of the description](Dataset_Description.md#42-published-sources).

## Authors

Md Nurnabi Rana, Sabrina Akter and Shomitra Dey Dipon, Premier University

Questions or corrections: please open an issue in this repository.
