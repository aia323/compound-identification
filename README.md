# Compound identification for LC-MS/MS data

A Python pipeline (Google Colab notebooks) that names the compounds in a liquid chromatography–tandem
mass spectrometry (LC-MS/MS) run by matching each measured MS/MS spectrum against a public spectral
library, and gives every answer a **calibrated probability of being right**.

It works on top of the feature lists exported by two widely used open-source tools,
**MS-DIAL** and **MZmine**, and was tested against what those tools identify on their own.

Graduate research project, Lehigh University, Fall 2026.

## What it does

For every feature (one compound signal) in an MS-DIAL or MZmine export, the pipeline:

1. **Finds candidates:** library compounds within 0.01 Da of the feature's precursor m/z, trying the common
   positive-mode adducts ([M+H]⁺, [M+Na]⁺, [M+NH₄]⁺, [M+H–H₂O]⁺), so a feature can match a library
   spectrum recorded as a different ion of the same molecule.
2. **Scores them:** cleans both spectra (noise under 1% removed, at least 3 peaks required) and ranks the
   candidates by **spectral entropy similarity** (Li et al., *Nature Methods* 2021). Cosine similarity is
   reported alongside.
3. **Turns the score into a probability:** an isotonic calibration curve, fit on thousands of
   library-vs-library matches with known answers, maps the entropy score to the chance the pick is right.
4. **Labels each pick:** strong (≥ 90%), likely (70–90%), weak (50–70%) or don't trust (< 50%).
5. **Groups features from the same compound:** features at the same retention time (± 0.03 min) whose m/z
   fits as another ion of a stronger feature's answer take that answer. A pick already labeled strong is
   never overridden, and a borrowed answer keeps its own probability.

## Results

Tested on two public standard-mix datasets (Thermo Q Exactive, positive mode, from MassIVE):

- **43 standards** (MSV000079758): used to develop the method.
- **137 standards** (MSV000079568): the final test, run once. 78 of the standards had a real chromatographic
  peak and an MS/MS spectrum, so 78 can be scored.

The answer key for each dataset was built from m/z (± 0.01) and retention time (± 0.2 min) only, before
looking at any results. Final results on the 137-standard test (78 standards):

| Features from | Pipeline correct | Tool's own answer correct | McNemar p |
|---|---:|---:|---:|
| MZmine | 63 | 50 | 0.002 |
| MS-DIAL | 60 | 64 | 0.39 |

- **Better than MZmine's own annotation, and no significant difference from MS-DIAL's.**
- **Every pick labeled "strong" was right: 46 of 46** (both tools together; 95% CI 0.92–1.00).
- **Machine learning did not beat entropy.** Eight model types (LightGBM ranker, logistic regression,
  linear and RBF SVMs, random forest, a neural network) trained on six spectral-match features all tied
  with entropy alone (best: 56.9% vs 56.3% top-1, p = 0.44). The limit was the information in the
  spectra, not the model, so the final tool uses calibrated entropy.

Main limitations: compounds that give fewer than 3 MS/MS peaks after cleaning are dropped (the largest
source of misses), the tool can only name compounds that are in the library, and the probabilities were
checked on clean standard mixes, not on complex samples.

## The notebooks

| Notebook | What it does |
|---|---|
| `1_Cleaned_Library` | Builds the reference library from MassBank and GNPS (733,541 spectra, 65,455 compounds after cleaning), identified by the first 14 characters of the InChIKey, and checks it holds no copies of the test standards' spectra. |
| `2_Match_and_Score` | Matches and scores the 43-standard features; builds the calibration and ML training data from practice unknowns (library spectra with known answers); develops feature grouping. |
| `2_Match_and_Score_137` | The same matching and scoring on the 137-standard test set. |
| `3_Answer_Key` | Builds the answer keys from m/z and retention time only, and prepares the 137-standard set (compound IDs from PubChem, real-peak check, MS/MS check, library copy check). |
| `4_Evaluate` | Grades the pipeline and the tools against the answer keys, shows where each standard is lost, runs McNemar tests, and fits and tests the calibration. |
| `5_ML_Model_137` | Trains and tests the ML models against entropy, and saves the calibration curve used by the tool. |
| `6_Identify` | **The finished tool:** one tool export in, one table of picks, probabilities and labels out. |
| `OLD_ML_Model_43` | The first ML test, from an earlier version of the pipeline. Kept for reference only; it cannot be re-run. |

Each notebook starts with a title cell listing its inputs and outputs, and its steps are labeled
(1a, 1b, …) so steps can refer to each other.

## Setup

1. **Google Colab and Google Drive.** Every notebook mounts Google Drive and works inside one folder:
   `MyDrive/compound_project/`. Inputs go at the top level of that folder; results are written to
   `compound_project/outputs/`.
2. **Python packages.** Colab already has pandas, NumPy, scikit-learn, LightGBM and statsmodels. The
   notebooks install the rest themselves: `ms_entropy==1.5.3`, `matchms==0.33.1` and `pyteomics`.
   (The two pinned versions matter: newer matchms releases changed the API.)
3. **Input data** (not included with the notebooks; all public):

   | File or folder in `compound_project/` | What it is |
   |---|---|
   | `libraries/MoNA-export-MassBank-json.zip` | MassBank, from the MoNA downloads page (mona.fiehnlab.ucdavis.edu/downloads) |
   | `libraries/ALL_GNPS_NO_PROPOGATED.msp` | The GNPS spectral library (all spectra, MSP format) |
   | `standards_43.csv` | The 43 standards: name, formula, InChIKey, adduct (hand-checked) |
   | `raw_extraction_43standards.msp` | MS/MS spectra of the 43 standards pulled from the raw files, used only to check the library has no copies of them |
   | `massive_137/QE_137ST/*.mzXML` | The 137-standard raw runs (MassIVE MSV000079568) |
   | `Ordered Standard Molecules TSQ_Alex.csv` | The 137-standard list (MassIVE MSV000079568) |
   | `name_fixes_137.csv` | Hand-chosen PubChem IDs for names PubChem could not match (written by 3n, filled in by hand) |
   | `msdial_outputs/`, `mzmine_outputs/` | MS-DIAL and MZmine exports for the 43-standard runs (MassIVE MSV000079758) |
   | `msdial_outputs_137/`, `mzmine_outputs_137/` | MS-DIAL and MZmine exports for the 137-standard runs |

4. **Running MS-DIAL and MZmine.** The tool exports are made outside the notebooks: MS-DIAL 5.5 (console)
   and MZmine 4.10.6, positive mode, searching the library MSP that notebook 1 writes
   (`clean_library_pos.msp` for the 43-standard runs, `clean_library_no_leak_pos.msp` for the 137-standard
   runs), so the tools and the pipeline use the same library.

## Run order

The notebook numbers follow the logic of the pipeline, not the exact run order. Some steps need files
written by later notebooks, so to reproduce everything from scratch, run:

| # | Notebook | Steps |
|---|---|---|
| 1 | `1_Cleaned_Library` | all (then run MS-DIAL and MZmine with its library, see Setup step 4) |
| 2 | `3_Answer_Key` | all |
| 3 | `2_Match_and_Score` | 2a–2af |
| 4 | `2_Match_and_Score_137` | all |
| 5 | `4_Evaluate` | all except 4z6 |
| 6 | `5_ML_Model_137` | all |
| 7 | `4_Evaluate` | 4z6 |
| 8 | `2_Match_and_Score` | 2ag–2ag9 (feature grouping) |
| 9 | `6_Identify` | all, once per tool (see below) |

## Using the tool on your own data

Only `1_Cleaned_Library` (the library) and `5_ML_Model_137` (the calibration curve,
`outputs/entropy_calibration_curve.csv`) need to have been run. Then, in `6_Identify`:

1. In cell 6a, set `SAMPLE` (a name for your run), `TOOL` (`"msdial"` or `"mzmine"`) and `EXPORT`
   (the path to your MS-DIAL `.mdmsp` or MZmine `.mgf` export, positive mode).
2. Run cells 6a to 6m. Skip the cells after 6m; they only check the results against the 137-standard
   answer key.
3. Results are saved to `outputs/`:
   - `step5_results_{TOOL}_{SAMPLE}.csv`: one row per feature, with its best compound, entropy score,
     probability of being right, label, and the feature it was grouped with (if any).
   - `step5_compounds_{TOOL}_{SAMPLE}.csv`: one row per compound, with the chance it is in the sample.

The saved outputs in `6_Identify` are from the MZmine run on the 137-standard set.

A pick is the best match in the library, not proof of structure. Treat "strong" picks as probable
annotations, and confirm important ones with an authentic standard.
