# Chatgaiya (Chittagonian) – Standard Bangla Parallel Dataset

A parallel dataset of **36,963 cleaned pairs** (33,913 sentence pairs, plus words and clauses) in **Chatgaiya / Chittagonian** (চাটগাঁইয়া, ISO 639-3: `ctg`) and **Standard Bangla** (`bn`). It combines our own collection, *Chatgaiya Kotha*, with seven published datasets. Each source is kept in its own file.

**Useful for:** machine translation in both directions, dialect normalization, lexicon building, dialect identification.

## 1. Files

| Folder | What it holds |
|---|---|
| `cleaned/` | **Use this for training.** Cleaned and normalized, one file per source. |
| `raw/` | Separated by source, text before cleaning (only phone numbers were taken out: three Chatgaiya Kotha rows removed, one BIDWESH number masked). Use this to reproduce published benchmarks. |
| `reports/change_log.xlsx` | Every word-level edit (before / after / rule) and every removed row. |
| `reports/reviewed_rows.xlsx` | Rows flagged during cleaning and then reviewed and approved by the dataset owners, plus sentences shared between datasets. For Chatga-Boli, BIDWESH and ChattoBan: `new_files_overlap` lists the shared sentences. |

## 2. Sizes

| File | Sheet | Source | Raw | Removed | Cleaned | Unique standard side |
|---|---|---|---:|---:|---:|---:|
| `chatgaiya_kotha.xlsx` | sentences | Our own collection | 13,292 | 487 | **12,805** | 12,385 |
| `vashantor.xlsx` | sentences | Vashantor (Chittagong part) | 2,500 | 1 | **2,499** | 2,498 |
| `kothon.xlsx` | sentences | Kothon (Chittagonian part) | 8,099 | 14 | **8,085** | 8,040 |
| `chatgaiya_alap.xlsx` | sentences | ChatgaiyyaAlap sentences | 4,011 | 2 | **4,009** | 4,008 |
| `chatgaiya_alap.xlsx` | dictionary | ChatgaiyyaAlap dictionary | 1,546 | 24 | **1,522** | 1,509 |
| `onubad.xlsx` | sentences | ONUBAD sentences (Chittagong) | 980 | 70 | **910** | 889 |
| `onubad.xlsx` | words | ONUBAD words (Chittagong) | 1,540 | 141 | **1,399** | 1,209 |
| `onubad.xlsx` | clauses | ONUBAD clauses (Chittagong) | 130 | 1 | **129** | 128 |
| `chatga_boli.xlsx` | sentences | Chatga-Boli | 2,163 | 9 | **2,154** | 2,116 |
| `bidwesh.xlsx` | sentences | BIDWESH (Chittagong part) | 3,061 | 16 | **3,045** | 3,045 |
| `chatto_ban.xlsx` | sentences | ChattoBan (matched pairs only) | 407 | 1 | **406** | 400 |
| **Total** | | | **37,729** | **766** | **36,963** | |

Removed rows are repeated pairs within the same sheet (both sides equal, ignoring punctuation), plus three rows with an empty side, 14 BIDWESH rows whose two sides did not match, three Chatgaiya Kotha rows containing a phone number (`CK-05263`, `CK-08201`, `CK-08773`; also removed from `raw/`, so that file has 13,289 rows), and 30 added rows removed after review (1 wrong pair and 29 untranslated sentences). The phone number in one other sentence (`BW-00426`) was masked as `০১৭XXXXXXXX`.

**Repeated Standard Bangla is intentional.** Chatgaiya has no standard orthography, so one Bangla sentence can be written in several valid ways, and every variant is kept. For example, `কিভাবে সময় কাটান?` appears with `সম কেন গরি শেষ গরন দে?` and `সম কেন গরি হাডন দে?`. In `chatgaiya_kotha.xlsx`, 361 Bangla sentences have more than one Chatgaiya version (781 rows). Do not remove duplicates using the Bangla column alone.

| Source | Avg words (Bangla) | Avg words (Chatgaiya) | Longest (Bangla) | Vocabulary (Bangla) | Vocabulary (Chatgaiya) |
|---|---:|---:|---:|---:|---:|
| Our own collection | 4.96 | 5.33 | 36 | 9,481 | 14,832 |
| Vashantor (Chittagong part) | 6.65 | 6.68 | 19 | 3,110 | 4,510 |
| Kothon (Chittagonian part) | 7.01 | 7.06 | 34 | 11,136 | 13,234 |
| ChatgaiyyaAlap sentences | 5.33 | 5.32 | 14 | 2,708 | 2,882 |
| ChatgaiyyaAlap dictionary | 1.01 | 1.01 | 3 | 1,519 | 1,508 |
| ONUBAD sentences (Chittagong) | 3.64 | 3.73 | 10 | 600 | 758 |
| ONUBAD words (Chittagong) | 1.01 | 1.04 | 2 | 1,211 | 1,347 |
| ONUBAD clauses (Chittagong) | 2.09 | 1.98 | 4 | 173 | 186 |
| Chatga-Boli | 6.23 | 6.21 | 32 | 2,821 | 4,431 |
| BIDWESH (Chittagong part) | 10.70 | 10.15 | 52 | 8,211 | 8,520 |
| ChattoBan (matched pairs only) | 4.39 | 4.75 | 11 | 870 | 1,059 |

Words are split on spaces. The Chatgaiya vocabulary is larger partly because the dialect has no fixed spelling.

## 3. Columns

| Column | Meaning |
|---|---|
| `id` | Stable ID, the same in `raw/` and `cleaned/`. Prefixes: `CK` Chatgaiya Kotha, `VS` Vashantor, `KT` Kothon, `CA` / `CAD` ChatgaiyyaAlap sentences / dictionary, `ONS` / `ONW` / `ONC` ONUBAD sentences / words / clauses, `CB` Chatga-Boli, `BW` BIDWESH, `CTB` ChattoBan |
| `standard_bangla_sentence` (`_word`, `_clause`) | Standard Bangla |
| `chatgaiya_sentence` (`_word`, `_clause`) | Chatgaiya, in Bangla script |
| `subset` | `chatgaiya_kotha` only: which part of the collection (section 4) |
| `split` | `vashantor` and `chatga_boli`: the official train / validation / test split |
| `matched_by`, `source_row_bangla`, `source_row_chatgaiya` | `raw/chatto_ban.xlsx` only: how the pair was matched, and its two rows in `ChattoBan(Original).xlsx` |
| `source_file` | `raw/` only, Kothon, ONUBAD sentences and Chatga-Boli: whether the row came from our uploaded file or from the published dataset |
| `source_row` | `raw/` only: Excel row in that source file |

**Examples from `chatgaiya_kotha.xlsx`**

| id | Standard Bangla | Chatgaiya |
|---|---|---|
| CK-00005 | এই মিষ্টি থেকে অর্ধেক আমাকে দাও। | এই মিষ্টির তুন আদা আঁরে দে। |
| CK-01361 | সুখতারা কে কি কি লাগবে জিজ্ঞেস করলে এটা ওটার বাহানা দিয়ে এদিক সেদিক লুকিয়ে যায়। | সুখতারাত্তুন কি কি লাইব পোচার গইল্যে ইঁয়ান-উইয়ানর আঁরা দি ইক্কা-উইক্কা লুয়াই যায়। |
| CK-04007 | খালু, গ্রামের বাড়ি যাবেন কবে? | অহালু, গ্রামর বাড়িত হত্তে যাইবেন? |
| CK-05184 | হ্যাঁ, শুক্রবারে যাই | অয়অ, শুক্কুরবাদ্দিন যাইদি |

## 4. Origin

The uploaded files had no source labels. Sources were found by comparing every row with the published originals (downloaded from Mendeley Data and Hugging Face). Everything that is not from a published dataset is our own collection, as confirmed by the dataset owners.

| Uploaded file | Rows (in order) | Source | Evidence |
|---|---|---|---|
| `Chatgaiya-4K` | all 4,004 | Our own | About 50 Bangla sentences also appear in the Mendeley datasets checked. About 225 Chatgaiya sentences, mostly story passages, also appear in Chatga-Boli (Hugging Face, 2026), usually with a different Bangla translation |
| `Chatgaiya-8K` | all 8,732 | Our own | About 20 sentences also appear in public datasets |
| `Chatgaiya-12K` | 1–2,500 | Vashantor | All 2,500 rows match, in the official train → validation → test order |
| `Chatgaiya-12K` | 2,501–3,056 | Our own | 556 rows, no match in any public dataset checked |
| `Chatgaiya-12K` | 3,057–8,159 | Kothon | About 98% of the Bangla sentences match |
| `Chatgaiya-12K` | 8,160–12,170 | ChatgaiyyaAlap | All 4,011 rows, in the published order |
| `chatgaiya_word_merged` | 1–1,540 | ONUBAD words | All rows match, in order |
| `chatgaiya_word_merged` | 1,541–3,086 | ChatgaiyyaAlap dictionary | All rows match, in order |
| `Clause` | all 130 | ONUBAD clauses | All rows match |

**Added later from the published originals:**

| Added rows | IDs | Taken from |
|---|---|---|
| 2,996 Kothon sentences | `KT-05104` to `KT-08099` | Kothon v4, the rows missing from the uploaded copy |
| 980 ONUBAD sentences | `ONS-00001` to `ONS-00980` | ONUBAD v2, `Sentence.xlsx` (Chittagong column) |
| 2,163 Chatga-Boli sentences | `CB-00001` to `CB-02163` | Chatga-Boli, `train.csv`, `val.csv`, `test.csv` |
| 3,061 BIDWESH sentences | `BW-00001` to `BW-03061` | BIDWESH v1, `Regional Translated Texts.csv` (Standard Bangla and Chittagong columns) |
| 407 ChattoBan pairs | `CTB-00001` to `CTB-00407` | ChattoBan v1, `ChattoBan(Original).xlsx`, matched by us (below) |

**How the ChattoBan pairs were made.** ChattoBan is a language-identification dataset: 6,150 separate sentences labelled Bangla or Chittagonian, with no pair column. However, Bangla rows 2,986 to 3,501 and Chittagonian rows 3,502 to 4,029 list mostly the same phrases in the same order. We aligned these two stretches, then an AI assistant read the candidates and dropped wrong, half-matching and doubtful ones. That gave 399 pairs; 8 more were matched by an identical English translation and the same check. No text was written or translated by us. The other sentences have no counterpart in the dataset and were left out. **These pairs have not been checked by a native speaker.** Some are free or idiomatic translations, or differ in politeness (`আপনি` / `তুই`).

### 4.1 Chatgaiya Kotha (our collection)

| `subset` | Pairs (cleaned) | Content |
|---|---:|---|
| `A_social` | 3,990 | Informal, social-media style: comments, jokes, stories, proverbs. Contains some vulgar language. |
| `B_daily_dialogue` | 8,259 | Short everyday questions and answers: food, travel, family, work, technology. |
| `C_daily_life` | 556 | Short daily-life and weather sentences. |

**How it was collected, translated and validated**

| | `A_social` | `B_daily_dialogue` and `C_daily_life` |
|---|---|---|
| **Source** | Social media comments: Facebook pages, Facebook groups and YouTube | Submissions from Chatgaiya students, and some of our own daily conversations on messaging apps such as WhatsApp and Messenger |
| **Collected and translated by** | Md. Nurnabi Rana, Shomitra Dey Dipon, Sabrina Akter | Students who volunteered to contribute |
| **Validated by** | Md. Nurnabi Rana, Shomitra Dey Dipon, Sabrina Akter | Md. Nurnabi Rana, Shomitra Dey Dipon, Sabrina Akter |

**Collection period:** March to July 2026

**Student contributors:** anonymous. Their number was not recorded.

**Consent:** contribution was voluntary, and all contributors agreed to take part. No contributor identities are included with the data.

**Published separately:** Mendeley Data, v1, 2026, [10.17632/w9pynks476.1](https://doi.org/10.17632/w9pynks476.1). `chatgaiya_kotha.xlsx` here holds the same pairs as that release.

**Contact:** Md. Nurnabi Rana, mdnurnabirana.cse@gmail.com

**Licence:** `chatgaiya_kotha.xlsx` is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Others may use, share and adapt it, including commercially, if they credit us and say what they changed.

This licence covers only our own collection. The published datasets in section 4.2 keep their own licences: CC BY-NC 4.0 for Chatga-Boli and CC BY 4.0 for the rest. If you use all the files together, credit every source, and do not use Chatga-Boli commercially.

### 4.2 Published sources

| File | Dataset | Authors | DOI | Licence |
|---|---|---|---|---|
| `vashantor.xlsx` | Vashantor (v2, 2024) | Faria, Bin Moin, Al Wase, Sani, Ahmmed, Muhammad | [10.17632/bj5jgk878b.2](https://doi.org/10.17632/bj5jgk878b.2) | CC BY 4.0 |
| `kothon.xlsx` | Kothon (v4, 2026) | Faisal, Sadaf, Chowdhury, Azrof, Tanmay | [10.17632/2fv6vf9v2z.4](https://doi.org/10.17632/2fv6vf9v2z.4) | CC BY 4.0 |
| `chatgaiya_alap.xlsx` | ChatgaiyyaAlap (v1, 2024) | Chowdhury, Remal, Noori, Pasha, Islam | [10.17632/wtms9xbkkw.1](https://doi.org/10.17632/wtms9xbkkw.1) | CC BY 4.0 |
| `onubad.xlsx` | ONUBAD (v2, 2024) | Sultana, Yasmin, Mallik, Uddin | [10.17632/6ft99kf89b.2](https://doi.org/10.17632/6ft99kf89b.2) | CC BY 4.0 |
| `chatga_boli.xlsx` | Chatga-Boli (2026) | Parves | [Hugging Face: parves776/Chatga-Boli](https://huggingface.co/datasets/parves776/Chatga-Boli) | **CC BY-NC 4.0** (non-commercial) |
| `bidwesh.xlsx` | BIDWESH (v1, 2025) | Fayaz, Uddin, Bhuiyan, Sultana, Islam, Paul, Muhammad, Manzoor | [10.17632/bpkrvf882k.1](https://doi.org/10.17632/bpkrvf882k.1) | CC BY 4.0 |
| `chatto_ban.xlsx` | ChattoBan (v1, 2025) | Islam, Symoom, Talukder | [10.17632/mfsg573r9t.1](https://doi.org/10.17632/mfsg573r9t.1) | CC BY 4.0 |

These licences require credit to the authors **and a note that the text was changed**. `cleaned/` is a changed version.

**Our copies differ from the published versions:**

- **Kothon mixes two copies:** `KT-00001` to `KT-05103` come from our uploaded copy, where about 15% of the matching rows have different Chatgaiya text from the published v4. The added rows are the published v4 text. About 40 published rows were not added because they are near-copies of rows already here.
- **ChatgaiyyaAlap was edited before upload:** about 875 Chatgaiya sentences differ, mostly `অ্যাঁই` → `আঁই` and `অ্যাঁর` → `আঁআর`.

### 4.3 What this package adds

This is a cleaned and combined version, not a first release of the seven published datasets. Our contribution is:

- a new collection of 12,805 pairs (*Chatgaiya Kotha*);
- one common format, with stable IDs and every row traced to its source;
- cleaning and normalization of all files, with 2,595 logged edits and 766 removed rows;
- owner review of the rows flagged during cleaning.

The original authors keep full credit for their data. **If you use their files, cite their datasets as well as this one.**

## 5. Cleaning

Cleaning used rule-based scripts written with the help of an AI assistant. No sentences or translations were generated by the scripts. Flagged rows were reviewed by the dataset owners.

Counts are rows affected in the first five files. Chatga-Boli, BIDWESH and ChattoBan were added later. They went through the same mechanical steps, and only word fixes that the change log already applies consistently (103, 743 and 53 logged edits, including 12 of 14 owner-approved spelling corrections in Chatga-Boli; the other 2 rows became duplicates and were removed). In BIDWESH, web links and broken characters were also removed. The "tense decided from the Chatgaiya side" step was not applied to these three files.

### Both languages

| Step | Example | Bangla | Chatgaiya |
|---|---|---:|---:|
| Unicode NFC. `ড়`, `ঢ়`, `য়` were stored in two different ways, so identical words did not match. | `য়` (1 code) → `য়` (2 codes) | 9,587 | 10,653 |
| Punctuation and spacing (leading, trailing, double and non-breaking spaces) | `দে ?` → `দে?`, `,,,` → `,` | 2,617 | 7,524 |
| Quotes and dashes | `’` → `'`, `—` → `-` | 193 | 171 |
| Stretched words and doubled vowel signs | `হ্যালোওওও` → `হ্যালো`, `বিয়াার` → `বিয়ার` | 15 | 51 |
| Invisible characters | zero-width marks removed | 10 | 40 |
| Stray nukta or wrong-script letters | `আ়ছে` → `আছে` | 2 | 36 |
| Digits to Bangla | `50` → `৫০` | 2 | 3 |

`ঘরর` and `কমিশনারর` keep both `র`: that is the Chatgaiya genitive, not stretching. Chatgaiya spelling variants (`আঁই` / `আই`) are **not** merged, because there is no agreed standard.

### Standard Bangla: colloquial to standard

| Pattern | Example | Rows |
|---|---|---:|
| Completed action | `গেছিস` → `গিয়েছিস`, `খাইছি` → `খেয়েছি` | 560 |
| Tense decided from the Chatgaiya side | `নতুন ক্যাফে খুলছে` → `খুলেছে` (dialect: `খুইল্লি`) | 215 |
| Spelling | `কেনো` → `কেন`, `দূর্ঘটনা` → `দুর্ঘটনা` | 213 |
| Colloquial words | `আমারে` → `আমাকে`, `এগুলা` → `এগুলো`, `যাবা` → `যাবে` | 189 |
| Ongoing action | `করতেছি` → `করছি` | 125 |
| Joined or split negatives | `হবেনা` → `হবে না`, `করি নি` → `করিনি` | 183 |
| `নাই` | `টাকা নাই` → `টাকা নেই`, `খাই নাই` → `খাইনি` | 114 |
| `-ছস` endings | `আছস` → `আছিস` | 13 |

**Why `করছে` was not replaced everywhere:** it is correct Standard Bangla for "is doing" and also colloquial for `করেছে` ("has done"). It was changed only where the Chatgaiya verb clearly shows a completed action. Unclear cases were left as they were and are listed in `reviewed_rows.xlsx`.

## 6. Known limitations

1. **Flagged rows were reviewed.** Cleaning was rule-based and flagged 420 rows that are still in the dataset. The dataset owners reviewed and approved all of them, correcting two (`KT-05528`, `KT-06120`). They are listed in `reviewed_rows.xlsx`:

| Reason | Rows | Note |
|---|---:|---|
| both sides identical | 288 | Same text on both sides. Often correct (names, loanwords), sometimes not translated. |
| possible missing space after আঁআর | 49 | Two words may be stuck together, e.g. `আঁআরজুতা`. |
| vulgar language | 35 | Contains a strong swear word. Keyword match only, so not a full list. |
| tense | 31 | `করছে`-type form where the dialect suggests a completed action, but context is unclear. |
| dialect word left in standard side | 17 | A Chatgaiya word was left in the Bangla sentence. |
| length mismatch, check alignment | 7 | One side is much longer; the pair may be misaligned. |

   The three added files had 225 more flagged rows, all now decided by the owners: 14 Chatga-Boli rows with Latin letters inside a Bangla word (e.g. `ওgga` → `ওগ্গা`) were corrected, 14 BIDWESH rows whose two sides did not match were removed, and the other 197 were kept (170 with both sides identical, 20 with vulgar language only, 7 others). The 197 are also in `reviewed_rows`.

2. **The other rows** were cleaned by rule; their translations were not checked one by one during cleaning.
3. **Remaining style variation:** `যাবো` / `যাব`, `কি` / `কী` and `সাথে` / `সঙ্গে` are all accepted and were left as they are. Some first-person grammar errors (`আমি যায়`) may remain.
4. **`গেছে` → `গিয়েছে` is a style choice.** `গেছে` is widely accepted in modern Bangla; the fuller form is used for consistency.
5. **Offensive content:** `A_social` has vulgar and insulting language, and **half of `bidwesh.xlsx` (1,502 of 3,045 rows) is labelled hate speech by its authors**, some of it sexual, violent or against religious groups. The labels are not included here; they are in the original BIDWESH files. Filter it for public-facing uses.
6. **BIDWESH's Bangla side is social-media Bangla,** with typos and colloquial forms, not clean Standard Bangla. ChattoBan's Bangla side also has typos. Cleaning fixed only some of this.
7. **Phonetic marks:** ONUBAD and a few of our rows used a nukta under unusual letters (`গ়রত`), possibly to mark pronunciation. It was removed in `cleaned/` and kept in `raw/`. The letter `ৱ` was left alone.

## 7. Recommended use

- **Avoid test leakage.** In the first five files, 210 Bangla sentences appear in more than one dataset (listed in `reviewed_rows.xlsx`). Of Vashantor's validation and test sentences, 6 also appear in Chatgaiya Kotha, 6 in Kothon, 3 in ONUBAD and 1 in ChatgaiyyaAlap. Remove them from training before testing on Vashantor.
- **ONUBAD sentences overlap with Vashantor:** 114 Bangla sentences are shared, mostly in the training split.
- **Chatga-Boli overlaps heavily with the other files.** Of its 2,154 pairs, 361 are exact repeats of pairs here, 1,005 more share the Chatgaiya sentence and 36 more share only the Bangla sentence; 752 have no match. Most repeats are with ONUBAD (806) and Vashantor (309). They are listed in the sheet `new_files_overlap`; remove them before merging files. BIDWESH (3 rows) and ChattoBan (22 rows) barely overlap.
- **69 Vashantor validation and test sentences also appear in Chatga-Boli.** Remove them from training before testing on Vashantor.
- **Split by sentence, not by row,** so variants of one Bangla sentence stay on the same side.
- **To compare with published Vashantor scores,** use `raw/vashantor.xlsx`. One validation pair was removed as a duplicate in `cleaned/`, and the text was edited.
- **Report results per source.** Style and spelling differ a lot between files.
