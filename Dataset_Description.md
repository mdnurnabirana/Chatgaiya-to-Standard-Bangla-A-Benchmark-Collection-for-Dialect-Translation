# Chatgaiya (Chittagonian) – Standard Bangla Parallel Dataset

A parallel dataset of **36,963 cleaned pairs** (33,913 sentence pairs, plus words and clauses) in **Chatgaiya / Chittagonian** (চাটগাঁইয়া, ISO 639-3: `ctg`) and **Standard Bangla** (`bn`). It combines our own collection, *Chatgaiya Kotha*, with seven published datasets. Each source is kept in its own file.

## 1. Sizes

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

## 2. Sentence statistics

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

Words are split on spaces.

## 3. Overlap and content

| Item | Count |
|---|---:|
| Bangla sentences shared by two or more of the first five files | 210 |
| Chatga-Boli pairs that exactly repeat pairs in other files (of 2,154) | 361 |
| Vashantor validation and test sentences also in Chatga-Boli | 69 |
| BIDWESH rows labelled hate speech by its authors (of 3,045) | 1,502 |

## 4. Sources and licences

### 4.1 Chatgaiya Kotha (our collection)

| `subset` | Pairs (cleaned) | Content |
|---|---:|---|
| `A_social` | 3,990 | Informal, social-media style: comments, jokes, stories, proverbs. Contains some vulgar language. |
| `B_daily_dialogue` | 8,259 | Short everyday questions and answers: food, travel, family, work, technology. |
| `C_daily_life` | 556 | Short daily-life and weather sentences. |

Details of this collection are in its Mendeley Data release: [10.17632/w9pynks476.1](https://doi.org/10.17632/w9pynks476.1). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Contact:** Md. Nurnabi Rana, mdnurnabirana.cse@gmail.com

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

The files here are changed versions of these datasets. Credit the original authors and say that the text was changed. Chatga-Boli must not be used commercially.
