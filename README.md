# Clinical Dataset of Endogenous and Exogenous Factors Associated with Diabetes Mellitus among Patients in Osun State, Nigeria

# 1. Dataset overview

This repository contains a clinical survey dataset collected from adult patients who attended selected healthcare facilities in Osun State, South-Western Nigeria, for consultation and assessment relating to diabetes mellitus (DM). The dataset brings together socio-demographic characteristics, lifestyle-related information, anthropometric measurements, reported clinical symptoms, comorbidities and laboratory measurements.

The resource is intended to support reproducible academic research, exploratory data analysis, descriptive epidemiology, statistical modelling and the development and evaluation of machine-learning methods for studying diabetes-related patterns in a clinical-survey setting.

*The dataset is a research resource, not a clinical diagnostic instrument.* Its records should not be used to diagnose, treat or make individual clinical decisions about patients.

# 2. Dataset facts

| Attribute | Description |
|---|---|
| Dataset title | Clinical Dataset of Endogenous and Exogenous Factors Associated with Diabetes Mellitus among Patients in Osun State, Nigeria |
| Data file | `NEW_DIABETES_DATA(5).csv` (the filename may be changed to a repository-friendly name such as `diabetes_clinical_survey_osun.csv`) |
| Format | Comma-separated values (CSV) |
| Observations | 1,349 |
| Columns | 58 in total |
| Substantive variables | 57, excluding the serial-number field (`S/N`) |
| Study population | Adult patients aged 18 years and above, as described in the accompanying manuscript |
| Study location | Osun State, South-Western Nigeria |
| Study design | Cross-sectional clinical survey |
| Sampling approach | Convenience/consecutive recruitment during clinical visits, as described in the manuscript |
| Main outcome | `Diabetic_Status` |
| Data source | Clinical survey and clinical/laboratory assessments at four healthcare facilities |
| Missing data | Present in multiple fields; the outcome is missing for six records |
| Associated repository record | Mendeley Data, DOI: [10.17632/brzz6v9cgm](https://doi.org/10.17632/brzz6v9cgm) |
| Related dataset record | [Mendeley Data – Dataset record](https://data.mendeley.com/datasets/brzz6v9cgm/2) |

The counts above describe the CSV supplied with this repository. The manuscript describes the study and its collection procedures; the CSV is the authoritative source for the exact column names, stored values and missingness in this particular file version.

# 3. Abstract

Diabetes mellitus is a chronic metabolic disorder whose occurrence and clinical presentation may be associated with demographic, lifestyle, anthropometric, symptomatic and biochemical characteristics. This dataset was assembled to provide a clinical-survey resource for examining endogenous and exogenous factors associated with diabetes mellitus among patients in Osun State, Nigeria.

The dataset contains records for 1,349 patients and 57 substantive variables, in addition to a serial-number field. The variables cover age, gender, marital status, family history, smoking, alcohol use, obesity, reported symptoms, blood pressure, lipid measures, renal-function-related measurements, blood glucose measures, HbA1c, urine test results and haemoglobin. The outcome field records diabetes status, with a small number of records lacking an observed outcome.

The dataset can support exploratory and descriptive analyses, association studies, classification experiments, model benchmarking and methodological research. Its clinical-survey origin and combination of demographic, clinical and laboratory information make it useful for investigating how alternative predictor sets and modelling strategies perform in this particular study population.

# 4. Research context and objectives

The accompanying manuscript presents the dataset as a clinical survey resource for understanding factors associated with diabetes mellitus and supporting future statistical and machine-learning investigations.

The broad objectives of making the data available are to:

- describe the demographic, lifestyle, anthropometric, clinical and laboratory characteristics recorded among the surveyed patients;
- facilitate examination of the distribution of recorded characteristics across diabetes-status groups;
- support exploratory investigation of factors associated with diabetes status;
- provide data for developing and evaluating statistical and machine-learning classification approaches;
- support methodological comparisons, including analyses that distinguish potential predisposing characteristics from manifestations or complications of disease; and
- provide a research resource that can be used as a reference point in subsequent studies, subject to the limitations of the sampling design.

These objectives do not imply that every recorded variable is an antecedent cause or independent risk factor for diabetes. The conceptual distinction between potential predisposing factors and disease manifestations is important when specifying an analysis.

# 5. Study setting and data collection

According to the accompanying manuscript, the survey was conducted in four healthcare facilities in Osun State:

1. State Hospital, Asubiaro, Osogbo;
2. State Hospital, Isale-Agunjin, Ikirun;
3. General Hospital, Oke-Egan Cottage, Ede; and
4. Wesley Guild Hospital/OAU Teaching Hospital, Ilesa.

The manuscript describes a cross-sectional clinical survey involving consenting adult patients aged 18 years and above who attended the participating facilities. A structured survey instrument was used to collect socio-demographic, lifestyle and symptom information. Clinical examinations and laboratory investigations were undertaken by trained healthcare personnel using standard procedures.

The recorded measurements included anthropometric information, blood pressure and pulse rate, as well as laboratory measures such as fasting plasma glucose, random blood glucose, HbA1c, triglycerides, total cholesterol, serum creatinine and haemoglobin. The manuscript reports ethical approval reference **OSHREC/PRS/569T/1315** from the Osun State Ministry of Health.

The manuscript describes convenience sampling and also refers to recruitment in relation to routine clinical visits. The resulting dataset should therefore be interpreted as a facility-based clinical sample, not as a probability sample of all adults in Osun State or Nigeria.

# 6. Dataset structure and variable groups

The CSV has 1,349 rows and 58 columns. `S/N` is a record sequence field; the other 57 columns contain substantive information.

For documentation and analysis, the substantive variables can be considered in the following broad groups. These are practical groupings based on the field names and the conceptual discussion in the manuscript; they should not be interpreted as a definitive clinical ontology.

# 6.1 Record identifier

| Variable | Description |
|---|---|
| `S/N` | Sequential record number in the supplied file. It is an administrative row identifier, not a clinical predictor. It should ordinarily be excluded from model features. |

# 6.2 Socio-demographic and anthropometric variables

| Variable | Description / interpretation |
|---|---|
| `Age` | Age of the participant, recorded numerically. |
| `Gender` | Recorded gender category. The file contains `Female`, `Male`, and abbreviated forms (`F`, `M`); see data-quality notes. |
| `Marital_Status` | Marital-status category, including Married, Single, Widowed and Divorced in the observed data. |
| `Height_cm` | Height in centimetres. |
| `Weight_kg` | Body weight in kilograms. |
| `Obesity` | Obesity indicator recorded numerically in the supplied file. Confirm the coding definition against the study data-collection codebook before analysis. |

# 6.3 Lifestyle and potential predisposing characteristics

| Variable | Description / interpretation |
|---|---|
| `Family_History_DM` | Recorded family history of diabetes mellitus. |
| `Smoking` | Smoking history/status; observed categories include Never, Former and Current, with a case-format variation. |
| `Alcohol` | Recorded alcohol-use response; the file contains mixed representations that require harmonisation. |
| `Poor_diet` | Indicator relating to poor dietary practice. |
| `High_Cholestrol` | Recorded high-cholesterol indicator. The spelling is retained exactly as it appears in the CSV. |
| `Hypertension` | Recorded hypertension status. |

# 6.4 Symptoms and clinical characteristics

The following fields record symptoms, signs or clinical characteristics. The precise operational definition and ascertainment method for each field should be checked against the original questionnaire or study codebook where available.

| Variable | Description / interpretation |
|---|---|
| `Weakness` | Reported weakness. |
| `Dizziness` | Reported dizziness. |
| `Poor_sleep` | Poor sleep. |
| `Body_Pain` | Body pain. |
| `Fever` | Fever. |
| `Peppery_Sensation` | Peppery sensation. |
| `Vibrating_Sensation` | Vibrating sensation. |
| `Excess_Sweating` | Excessive sweating. |
| `Swelling` | Swelling. |
| `Foot_Pain` | Foot pain. |
| `Headache` | Headache. |
| `Sleepless_Night` | Sleepless night. |
| `Distributed_urine` | Field retained under the supplied name; confirm its intended clinical meaning from the questionnaire before assigning a more specific interpretation. |
| `Heart_palpitation` | Heart palpitation. |
| `Muscle_spasticity` | Muscle spasticity. |
| `Osteoarthritis` | Osteoarthritis. |
| `Swollen_Face` | Swollen face. |
| `Heart_Failure` | Heart failure. |
| `Pruritus` | Itching/pruritus. |
| `Retinopathy` | Retinopathy. |
| `Polyphagia` | Excessive hunger. |
| `Polydipsia` | Excessive thirst. |
| `Polyuria` | Excessive urination. |
| `Dehydration` | Dehydration. |
| `Insomia` | Field retained with the spelling used in the CSV; apparently intended to refer to insomnia, but the original field name is not silently corrected here. |
| `Backache` | Backache. |
| `Kneepain` | Knee pain. |
| `Weak_erection` | Weak erection, as named in the source file. |
| `Weight_loss` | Weight loss. |
| `Swollen_Leg` | Swollen leg. |
| `Peppery_Feeling` | Peppery feeling. |
| `Ankle_Pain` | Ankle pain. |

# 6.5 Blood pressure, pulse and biochemical/laboratory variables

| Variable | Unit / description |
|---|---|
| `Systolic_BP_mmHg` | Systolic blood pressure, millimetres of mercury (mmHg). |
| `Diastolic_BP_mmHg` | Diastolic blood pressure, mmHg. |
| `Triglycerides_mg_dl` | Triglyceride concentration, mg/dL. |
| `Serun_creatinine_mg_dl` | Serum creatinine field, mg/dL. The spelling `Serun` is retained as stored in the CSV. |
| `Pulse_Rate_bpm` | Pulse rate, beats per minute (bpm). |
| `Fasting_Plasma_Glucose_mg_dL` | Fasting plasma glucose, mg/dL. |
| `Random_Blood_Glucose_mg_dL` | Random blood glucose, mg/dL. |
| `HbA1c_percent` | Glycated haemoglobin (HbA1c), percentage. |
| `Total_Cholesterol_mg_dL` | Total cholesterol, mg/dL. |
| `Urine_Glucose` | Urine glucose test result; observed values include Negative and Positive. |
| `Urine_Protein` | Urine protein test result; observed values include Negative, Trace and Positive. |
| `Haemoglobin_g_dL` | Haemoglobin concentration, g/dL. |

# 6.6 Outcome variable

| Variable | Description |
|---|---|
| `Diabetic_Status` | Main outcome field. The supplied file contains diabetic and non-diabetic labels, including differences in capitalisation and trailing whitespace, as well as a small number of non-standard/missing outcome entries. Harmonise and validate the labels before modelling. |

# 7. Outcome distribution and missing observations

The accompanying manuscript reports 653 diabetic observations, 690 non-diabetic observations and six records with missing diabetes-status information. The supplied CSV is consistent with these totals when its outcome labels are interpreted after accounting for formatting variants.

In the CSV, outcome labels are not perfectly standardised: for example, `Diabetic` and `Diabetic ` occur separately, as do `Non-diabetic` and `Non-Diabetic`; one record is labelled `No`. Six outcome values are missing. Researchers should inspect and resolve such values using the study documentation and an explicit, reproducible rule. Do not automatically assume that an unfamiliar label represents either class.

Missing values also occur in several predictor fields. Missingness is particularly substantial in `Insomia` and is present in demographic, anthropometric and laboratory variables. The missingness profile should be assessed before selecting a complete-case analysis, imputation strategy or modelling procedure.

# Missing-value counts in the supplied CSV

The following counts are based on actual blank/NA values read from the supplied CSV, not on estimates from the manuscript.

| Variable | Missing observations |
|---|---:|
| `Age` | 27 |
| `Height_cm` | 146 |
| `Weight_kg` | 106 |
| `Gender` | 28 |
| `Marital_Status` | 27 |
| `Family_History_DM` | 24 |
| `Smoking` | 71 |
| `Retinopathy` | 18 |
| `Polyphagia` | 3 |
| `Insomia` | 830 |
| `Alcohol` | 292 |
| `Hypertension` | 56 |
| `Systolic_BP_mmHg` | 63 |
| `Diastolic_BP_mmHg` | 40 |
| `Triglycerides_mg_dl` | 131 |
| `Serun_creatinine_mg_dl` | 160 |
| `Pulse_Rate_bpm` | 112 |
| `Fasting_Plasma_Glucose_mg_dL` | 134 |
| `Random_Blood_Glucose_mg_dL` | 178 |
| `HbA1c_percent` | 230 |
| `Total_Cholesterol_mg_dL` | 167 |
| `Urine_Glucose` | 84 |
| `Urine_Protein` | 67 |
| `Haemoglobin_g_dL` | 65 |
| `Diabetic_Status` | 6 |


A blank cell/NA should be treated as missing information, not automatically as a negative symptom, a normal laboratory result or absence of disease. The fact that a field has no blank values does not, by itself, establish that all its values are valid or consistently coded.

# 8. Important data-quality and interpretation notes

A preliminary structural inspection of the supplied CSV identified the following issues that users should address transparently in any analysis:

1. *Inconsistent category formatting.* `Gender`, `Family_History_DM`, `Smoking`, `Weakness`, `Alcohol`, `Hypertension` and `Diabetic_Status` include variations in case, abbreviations or representation. For example, gender includes `Female`/`F` and `Male`/`M`; smoking includes `Current` and `current`; and some binary-looking fields contain both numeric-like and text values.
2. *Outcome harmonisation.* The diabetes outcome includes trailing spaces and alternative capitalisation. A single record is labelled `No`. Verify this record against the original study record or codebook before deciding how to classify it.
3. *Substantial missingness in selected fields.* `Insomia` has extensive missingness in the supplied file. Missingness should be described and investigated rather than silently converted to zero or a negative response.
4. *Potential range and plausibility checks.* The supplied file contains values that merit verification before analysis, including an age value above the 18–90 range stated in the manuscript, zero weight entries, and unusual or negative laboratory values. These are data-audit flags, not proof that a particular observation is erroneous. Check against source records where possible and document any exclusions or corrections.
5. *Variable-name irregularities.* Names such as `Insomia`, `Serun_creatinine_mg_dl`, `High_Cholestrol`, `Kneepain` and `Distributed_urine` are retained exactly as supplied. Renaming may be convenient for analysis, but preserve a documented mapping to the original fields.
6. *Conceptual distinction between predictors and manifestations.* The manuscript distinguishes exogenous characteristics that may predispose an individual to diabetes from endogenous manifestations, complications or outcomes associated with the disease process. Including manifestations such as glucose measures, HbA1c, polyuria or retinopathy in a model may be appropriate for some classification tasks, but it changes the prediction question and may create information leakage if the intended use is early risk prediction before clinical testing.
7. *Cross-sectional data.* The data represent observations from a cross-sectional survey. Associations do not establish temporal order or causation.

Researchers should publish their preprocessing decisions, variable transformations, exclusions, missing-data strategy and final analysis sample size.

# 9. Recommended research applications

Subject to the study design and data-quality considerations, the dataset may be used for:

- exploratory data analysis and descriptive summaries;
- cross-tabulation of demographic and clinical characteristics by diabetes status;
- association analysis using appropriate categorical and continuous-variable methods;
- logistic regression and other statistical classification approaches;
- machine-learning classification and model benchmarking;
- feature-selection and variable-importance investigations;
- comparison of models using demographic/lifestyle predictors alone versus models that additionally include clinical or laboratory indicators;
- missing-data analysis and sensitivity analysis;
- reproducibility studies and teaching in biostatistics, epidemiology, statistical learning and health data science.

# Suggested analytical distinction

For an **early-risk prediction** question, define the prediction time point and use only information that would genuinely be available at that point. Consider excluding diagnostic measurements or manifestations that directly reveal or closely determine the outcome. For a **clinical classification** question using information collected during assessment, laboratory and symptom variables may be included, but the task should be described as classification using contemporaneous clinical information rather than as purely antecedent risk prediction.

For robust model evaluation, consider stratified train/validation/test partitions or nested cross-validation, appropriate handling of class labels and missing values, leakage prevention, calibration assessment and external validation on an independent population. Report sensitivity, specificity, precision, F1-score, ROC-AUC and, where class imbalance or decision thresholds matter, precision-recall performance and calibration. These are recommendations for future users, not claims that the dataset itself has undergone these analyses.

# 10. Downloading the dataset

Once this repository is public, users can download the CSV directly from GitHub.

# 10.1 Download using `curl`

Replace `GITHUB_USERNAME` and `REPOSITORY_NAME` with the actual GitHub username and repository name. Replace the filename if it is renamed in the repository.

```bash
curl -L \
  "https://raw.githubusercontent.com/GITHUB_USERNAME/REPOSITORY_NAME/main/NEW_DIABETES_DATA(5).csv" \
  -o diabetes_clinical_survey_osun.csv
```

# 10.2 Download using Python

```python
import pandas as pd

url = (
    "https://raw.githubusercontent.com/GITHUB_USERNAME/"
    "REPOSITORY_NAME/main/NEW_DIABETES_DATA(5).csv"
)

data = pd.read_csv(url)

print("Dataset shape:", data.shape)
print(data.head())
print(data.info())
```

Alternatively, after downloading the file:

```python
import pandas as pd

data = pd.read_csv("diabetes_clinical_survey_osun.csv")
```

# 10.3 Download using R

```r
data_url <- paste0(
  "https://raw.githubusercontent.com/GITHUB_USERNAME/",
  "REPOSITORY_NAME/main/NEW_DIABETES_DATA(5).csv"
)

diabetes_data <- read.csv(data_url, stringsAsFactors = FALSE)

dim(diabetes_data)
head(diabetes_data)
str(diabetes_data)
```

# 10.4 Clone the repository

```bash
git clone https://github.com/GITHUB_USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```

# 11. Basic data inspection in Python

```python
import pandas as pd

df = pd.read_csv("NEW_DIABETES_DATA(5).csv")

# Dimensions and variable names
print("Rows and columns:", df.shape)
print(df.columns.tolist())

# Data types and non-missing counts
df.info()

# Missing observations by variable
missing = df.isna().sum().sort_values(ascending=False)
print(missing[missing > 0])

# Inspect the outcome labels before recoding
print(df["Diabetic_Status"].value_counts(dropna=False))

# Inspect category variations in selected fields
for col in ["Gender", "Smoking", "Alcohol", "Hypertension", "Diabetic_Status"]:
    print(f"\n{col}")
    print(df[col].value_counts(dropna=False))
```

The code above is intended for initial inspection. It deliberately does not recode outcome labels or impute missing values automatically.

# 12. Ethics, privacy and responsible use

The accompanying manuscript reports ethical approval reference **OSHREC/PRS/569T/1315** and states that informed consent was obtained from the relevant government authority and study participants.

Users should:

- use the data for legitimate research, education and methodological purposes;
- avoid attempting to identify or re-identify individual participants;
- avoid combining the data with other sources for re-identification;
- protect downloaded copies and derived files appropriately;
- report findings accurately and avoid unsupported causal claims;
- acknowledge the original dataset authors and cite the dataset record and associated publication when available; and
- comply with applicable institutional, national and journal requirements for secondary use of clinical data.

The CSV includes a sequential `S/N` field. It should not be interpreted as a participant name or as evidence that the dataset contains no re-identification risk. Users should follow the data provider's terms and any applicable restrictions.

# 13. Limitations

The manuscript identifies several limitations relevant to secondary analysis:

- **Non-probability sampling:** convenience sampling at selected healthcare facilities may limit representativeness and generalisability to the wider adult population of Osun State or Nigeria.
- **Cross-sectional design:** the data cannot establish temporal or causal relationships between recorded characteristics and diabetes status.
- **Missing observations:** missing values may reduce the effective sample size and introduce bias if not handled appropriately.
- **Mixed predictor concepts:** potential predisposing characteristics are recorded alongside clinical manifestations, complications and diagnostic laboratory indicators. These should not be treated as interchangeable predictors.
- **Facility-based population:** people who did not attend the participating healthcare facilities are not necessarily represented.

These limitations should be considered when interpreting prevalence-like summaries, associations and predictive performance.

# 14. Authorship and attribution

The accompanying manuscript identifies the following authors:

- **Nureni O. ADEBOYE** - Department of Statistics, Faculty of Basic and Applied Sciences, Osun State University, Osogbo, Nigeria.
- **Timothy A. OGUNLEYE** - Department of Mathematics and Statistics, Kampala International University, Western Campus, Uganda.
- **Kehinde A. BASHIRU** - Department of Statistics, Faculty of Basic and Applied Sciences, Osun State University, Osogbo, Nigeria.
- **Folasade ADEBISI** - Department of Mathematical Sciences, Faculty of Basic and Applied Sciences, Osun State University, Osogbo, Nigeria.

Corresponding author email reported in the manuscript: `timothy.ogunleye@kiu.ac.ug`.

The manuscript's CRediT statement attributes data curation, methodology, software, visualisation and investigation contributions to Timothy A. OGUNLEYE, among other contributions by the co-authors. Please consult the final published manuscript for the definitive author-contribution statement.

# 15. How to cite this dataset

The accompanying manuscript lists the Mendeley Data record as:

> Adeboye, N. O., Ogunleye, T. O., Bashiru, K. A., & Adebisi, F. A. (2026). *Dataset of Clinical Survey of Diabetes Mellitus Infection Based on Some Diagnosed Symptoms in Osun State, South-Western Nigeria*. Mendeley Data, Version 2. https://doi.org/10.17632/brzz6v9cgm

/Please verify the final bibliographic metadata and publication status on the repository record before citing. If a related journal article describing the dataset is published, cite that article as well.

# 16. License and reuse

**A reuse licence has not been specified in this README.** Before making the GitHub repository public, the dataset owners should select and add an appropriate licence, and confirm that the selected licence is consistent with the terms under which the clinical data were collected and deposited in Mendeley Data. Do not assume that public visibility automatically grants unrestricted reuse.

If reuse permission is conditional, state the conditions clearly in a `LICENSE` or `DATA_USE` file. Users should consult the Mendeley Data record and the data owners' terms.

# 17. Suggested repository organisation

A simple repository structure is:

```text
diabetes-clinical-survey-osun/
│
├── data/
│   └── diabetes_clinical_survey_osun.csv
│
├── README.md
├── CITATION.cff
├── LICENSE
└── .gitignore
```

If the CSV is stored inside the `data/` directory, adjust the raw GitHub download URL accordingly:

```bash
curl -L \
  "https://raw.githubusercontent.com/GITHUB_USERNAME/REPOSITORY_NAME/main/data/diabetes_clinical_survey_osun.csv" \
  -o diabetes_clinical_survey_osun.csv
```

A `CITATION.cff` file can provide machine-readable citation information. Add a licence only after the data owners have confirmed the applicable reuse permissions.

# 18. Disclaimer

This dataset is supplied for research, education and methodological development. It is not a substitute for professional medical assessment, laboratory confirmation or clinical judgement. Analyses based on this dataset should be interpreted in light of its sampling approach, cross-sectional design, missing observations, data-quality considerations and study setting.

---

**Dataset source:** [Mendeley Data – Clinical Survey Dataset](https://data.mendeley.com/datasets/brzz6v9cgm/2)  
**DOI:** [10.17632/brzz6v9cgm](https://doi.org/10.17632/brzz6v9cgm)  
**Correspondence:** timothy.ogunleye@kiu.ac.ug
