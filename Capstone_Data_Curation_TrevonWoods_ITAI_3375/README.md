# Adult Income Data Curation | ITAI 3375
**Trevon Woods · Release 3.1 · December 2, 2026**

## Release status
This package contains the complete original Adult release: 32,561 training records and 16,281 test records. The notebook ran end to end on both files and retained all 48,842 records. It compared 732,630 source-derived fields with the saved CSV and found zero mismatches. The original partitions remain intact. No model training, imputation, synthetic generation or API calls were used.

The 100-record human review is complete: 38 records marked as problems (28 incomplete and 10 exact-match), 62 marked as no problems, and 100 field matches. Human and automated flags agree on all 100 sampled records. The corrected worksheet is preserved.

## Contents
| Location | Purpose |
|---|---|
| `raw/adult.data`, `raw/adult.test` | Original unchanged source partitions |
| `Adult_Curation_Pipeline.ipynb` | Executed and reproducible source-to-output notebook |
| `output/adult_curated.csv` | Complete curated table, 48,842 rows and 33 columns |
| `output/adult_train_curated.csv`, `output/adult_test_curated.csv` | Original partitions in curated form |
| `output/data_dictionary.csv` | Field definitions and types |
| `documentation/01_Data_Sheet.docx` | Module 04 data sheet |
| `documentation/02_Governance_Plan.docx` | Module 12 governance plan |
| `documentation/03_Validation_Record.docx` | Quality, equity, review status and accepted limitations |
| `documentation/04_Short_Write_Up.docx` | Nontechnical summary |
| `validation/` | Source manifest, coverage, issue and transformation logs, profiles, sample and results |
| `CHECKSUM_VERIFICATION.md` | Source hash comparisons and references |
| `LICENSE_DATA.txt` | Source attribution, license and modifications |
| `SHA256SUMS.txt` | Integrity hashes for package files |

## Run in Google Colab
1. Extract the ZIP locally, then upload/open `Adult_Curation_Pipeline.ipynb` in Colab.
2. Upload both `raw/adult.data` and `raw/adult.test` using Colab's Files pane to `/content`. The notebook copies them unchanged to `/content/raw`. Alternatively, set `UPLOAD_FROM_COMPUTER = True` in the first code cell to use the upload picker.
3. Choose Runtime → Run all. No API requests, scraping, installs or GPU are required. Pandas is available in Colab. The included execution was performed locally (Python 3.13.5, pandas 2.2.3), not on Colab.
4. Download the `output/` and `validation/` folders. Use a fresh working directory for a changed source or sample; keep a copy of any completed review before rerunning.

## Completed human review
The completed CSV and original workbook are in `validation/`. To reproduce the human review totals in Colab, upload the completed CSV into `/content/validation/human_review_sample.csv` before running all cells. The notebook preserves the review entries when source hashes and sampled IDs match. Human findings are separate from automated flags; all 10 sampled exact-match records are marked as quality concerns in the corrected review.

## Data semantics and permitted research scope
One row represents one source record; `record_id` is not a person ID. The 15 source attributes are unchanged in substance. Empty source cells represent unknown values. Screening flags identify issues rather than human approval. `is_synthetic` is false for all records. Read with `pd.read_csv('output/adult_curated.csv', keep_default_na=False)` to retain blank values; cast numeric fields as needed using the dictionary. The original survey weight is retained; group rates in the audit are unweighted descriptive counts.

The coverage and income-association files support historical descriptive analysis and complete-case sensitivity checks. The 54 cross-partition feature-match members are potential evaluation contamination, not established duplicate individuals. Do not use metadata or flags as model predictors. Current income estimates, consequential individual decisions, external person linkage, model training, RAG and synthetic augmentation are outside the project scope.

## Preservation
Release 3.1 replaces the earlier training-only package. Keep both original files, notebook and reports together. The project records the original source acquisition failure and its resolution, as well as the completed human review and agreement in problem classification. The blueprint's 14-hour/$350 figure was an estimate, not recorded spending or labor. No continuous refresh or public deployment is planned.
