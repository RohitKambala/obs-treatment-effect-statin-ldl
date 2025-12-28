# Observational Treatment Effect Analysis: Statin Use and LDL Cholesterol

## Overview
This project evaluates the association between current statin use and low-density lipoprotein (LDL) cholesterol levels using nationally representative observational data from NHANES (2017–2018). The analysis is framed as a real-world treatment-effect study, emphasizing confounding control, robustness checks, and careful interpretation rather than causal certainty.

The project is designed to mirror analytic workflows commonly used in pharmacoepidemiology and health outcomes research.

---

## Research Question
**Is current statin use associated with lower LDL cholesterol levels among U.S. adults after adjustment for demographic and clinical confounders?**

Secondary objectives include:
- Assessing whether the association varies by age group (effect modification)
- Evaluating robustness of results through sensitivity analyses
- Comparing relative importance of predictors using standardized coefficients

---

## Data Source
- **Dataset:** National Health and Nutrition Examination Survey (NHANES) 2017–2018  
- **Population:** U.S. adults aged ≥20 years  
- **Design:** Cross-sectional, observational  

NHANES combines interview, examination, and laboratory data and is widely used for real-world evidence analyses.

---

## Study Design
- **Exposure:** Current statin use (binary; self-reported prescription medications)
- **Outcome:** LDL cholesterol (mg/dL), obtained from NHANES laboratory data
- **Confounders (pre-specified):**
  - Age
  - Sex
  - Race/ethnicity
  - Body mass index (BMI)
  - Diabetes status
  - Smoking status
- **Exclusions:** Pregnant participants; missing covariate data (complete-case analysis)

---

## Analytic Approach
1. Descriptive comparison of statin users vs non-users  
2. Unadjusted linear regression  
3. Multivariable-adjusted regression controlling for confounders  
4. Supplementary analysis using standardized coefficients for continuous predictors  
5. Effect modification analysis by age group  
6. Sensitivity analysis excluding extreme LDL values  

Model interpretation focuses on coefficient stability, adjusted R², and consistency across analytic specifications.

---

## Key Findings
- Statin use was consistently associated with lower LDL cholesterol levels.
- Adjustment for confounders increased model explanatory power relative to unadjusted analyses.
- Standardized coefficients indicated that statin use had one of the strongest associations with LDL relative to other predictors.
- Sensitivity analyses demonstrated that results were robust and not driven by extreme observations.

---

## Limitations
- Cross-sectional design limits causal inference and temporal interpretation.
- Residual confounding is possible due to unmeasured factors (e.g., adherence, treatment duration).
- Statin use is self-reported, and LDL cholesterol is calculated rather than directly measured.

---

## Reproducibility
The analysis is fully reproducible using R. All code and documentation are included in this repository.

---

