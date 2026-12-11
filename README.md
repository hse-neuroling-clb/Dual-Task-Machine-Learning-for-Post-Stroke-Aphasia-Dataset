## Predicting Aphasia Severity and Type Post-Stroke Using Structural MRI and Machine Learning

# Overview
This study introduces a machine learning framework designed to predict post-stroke speech and language disorder profiles from structural MRI (sMRI) data. By operating within Luria’s neuropsychologically grounded taxonomy, the work addresses critical gaps in the field, offering a theoretically informed approach to prognostication.

# Objectives
The study pursued two primary objectives:

1. Prognostic Modeling: Develop and validate a robust machine learning model capable of predicting overall aphasia severity and syndrome types according to Luria’s classification.

2. Neural Correlates: Identify the specific gray and white matter integrity metrics most critical to these predictions.

# Dataset
The study utilized a large and unique cohort comprising 304 Russian-speaking individuals with chronic aphasia and dysarthria. The validation cohort comprised 41 individuals with speech and language disorders. Quantitative metrics of gray and white matter integrity were extracted from structural MRI data and integrated with key demographic variables.

The clinical-demographic data and GM and WM metrics extracted from sMRI are presented here.

# Deidentified Derived Feature Matrices

This folder contains the deidentified derived feature matrices used in the manuscript:

`Dual-Task Machine Learning for Post-Stroke Aphasia`

The shared files are tabular derivative data only. Raw MRI data, lesion masks, and individual clinical records are not included in this package.

## Files

- `ML_training cohort.csv`: primary cohort (`n = 304`)
- `ML_validation_cohort.csv`: independent validation cohort (`n = 41`)
- `data_dictionary.csv`: column-level variable dictionary and header harmonization map
- `README.md`: this file

## File Format

- Delimiter: `;`
- Recommended encoding: `cp1251`
- Rows: one participant per row
- Columns per file: `89`
- Predictors per file: `79`
  - `42` gray-matter lesion proportion features
  - `36` white-matter lesion proportion features
  - `1` total lesion volume variable

The remaining columns are the anonymized participant ID, demographic/clinical variables, and task labels.

## Cohort Summary

Primary cohort (`ML_training cohort.csv`)

- `n = 304`
- Sex: `190 m`, `114 f`
- Stroke type: `267 ischemic`, `37 hemorrhagic`
- Severity distribution (levels `0-5`): `39, 62, 75, 43, 35, 50`
- Type distribution:
  - `Complex motor = 101`
  - `Sensory = 56`
  - `Dynamic = 40`
  - `Efferent motor = 37`
  - `Acoustic-mnestic = 31`
  - `Dysarthria = 22`
  - `Afferent motor = 17`

Validation cohort (`ML_validation_cohort.csv`)

- `n = 41`
- Sex: `31 m`, `10 f`
- Stroke type: `33 ischemic`, `8 hemorrhagic`
- Severity distribution (levels `0-5`): `10, 2, 14, 4, 5, 6`
- Type distribution after harmonizing spelling/case variants:
  - `Complex motor = 17`
  - `Efferent motor = 11`
  - `Dysarthria = 5`
  - `Sensory = 4`
  - `Acoustic-mnestic = 2`
  - `Dynamic = 1`
  - `Afferent motor = 1`

## Variable Groups

- `ID`: anonymized participant identifier
- Demographic/clinical variables:
  - `Sex`
  - `Age`
  - `Post onset`
  - `N of strokes`
  - `Stroke type`
  - `Handedness`
- Labels:
  - `Aphasia Type`
  - `Fluency type` or `Fluency`
  - `Aphasia_severity` or `Severity`
- Lesion-derived predictors:
  - gray-matter regional damage proportions
  - white-matter tract damage proportions
  - total lesion volume

Lesion-derived regional variables are proportions of each structure/tract affected by the lesion and are expected to fall between `0` and `1`. The `Lesion volume` column is a separate numeric output exported from the original FSL-based pipeline.

## Known Header Differences Between Files

The two CSV files contain the same data schema at the conceptual level, but the raw headers are not fully harmonized.

- Training uses `Fluency type`; validation uses `Fluency`
- Training uses `Aphasia_severity`; validation uses `Severity`
- Many imaging feature headers differ only by spaces or hyphens:
  - `CinMid - GM` vs `CinMid-GM`
  - `Face U - WM` vs `FaceU-WM`
  - `Handmid U - WM` vs `HandmidU-WM`
- The `PHC` gray-matter column contains an encoding artifact in the raw source headers
- Validation `Aphasia Type` values contain case and spacing variants such as `Acoustic-Mnestic`, `Efferent Motor`, and `Efferent Motor `
- Validation `Stroke type` uses shorthand labels (`ischem`, `hemorr`) instead of the training-file labels (`ischemic`, `hemorrhagic`)

Use `data_dictionary.csv` as the canonical mapping table when harmonizing the two files.

## Recommended Import

Python / pandas:

```python
import pandas as pd

train = pd.read_csv("ML_training cohort.csv", sep=";", encoding="cp1251")
valid = pd.read_csv("ML_validation_cohort.csv", sep=";", encoding="cp1251")
dictionary = pd.read_csv("data_dictionary.csv")
```

R:

```r
train <- read.csv("ML_training cohort.csv", sep = ";", fileEncoding = "CP1251")
valid <- read.csv("ML_validation_cohort.csv", sep = ";", fileEncoding = "CP1251")
dictionary <- read.csv("data_dictionary.csv")
```

## Notes for Reuse

- This package is intended to support transparency and reproducibility for the published analyses.
- The files preserve the original exported naming conventions where possible.
- For cross-file harmonization, use the `canonical_name` column in `data_dictionary.csv`.
- Any public citation of this dataset should cite the associated manuscript and its Zenodo record.
