# Input data for *Introduction to Digital Healthcare for Nurses*

**All files in this folder are simulated. They contain no real patient, staff or athlete data.**

Each chapter notebook generates these data itself from a fixed random seed (`SEED = 2026`), so the notebooks do not need this folder to run. The files are provided so that you can open the same data in Excel, R, SPSS, jamovi or another tool, check a result by hand, or reuse the data in class. Each file was written by running the notebook from top to bottom and saving the data at the point where it is created, before any analysis. Some numbers are rounded to 2-4 decimals, so a re-analysis of the CSV can differ from the book in the last decimal place.

Load a file in Python:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/y3korea/ksair-digital-healthcare-for-nurses/main/data/ch02_ehr_flowsheet_raw.csv"
df = pd.read_csv(url)
```

## Files

| File | Rows x columns | Description |
|---|---|---|
| `ch01_app_use_by_experience.csv` | 300 x 3 | Survey of 300 nurses: years-of-experience group and whether they use an mHealth app (trend test). |
| `ch02_ehr_flowsheet_raw.csv` | 720 x 7 | EHR flowsheet, 40 patients x 4-hourly vital signs for 72 h, with deliberately injected data-quality errors (missing RR, HR = 0, unit errors, duplicates) for the cleaning exercise. |
| `ch02_resp_rate_missing_wide.csv` | 200 x 19 | Respiratory rate for 200 patients x 18 time points as recorded, with values missing not at random (blank = not recorded). |
| `ch02_resp_rate_true_wide.csv` | 200 x 19 | The same 200 x 18 respiratory-rate series before any values were removed (the "truth" used to judge imputation methods). |
| `ch03_home_weight_telemonitoring.csv` | 10,800 x 4 | Daily home body weight for 120 heart-failure patients over 90 days; decompensation_day is blank when no event occurred. |
| `ch03_rpm_trial_time_to_event.csv` | 200 x 4 | Simulated RPM vs usual-care trial (n = 200): days to first HF hospitalization, censored at 180 days (event = 1 if hospitalized). |
| `ch04_adherence_weekly.csv` | 1,920 x 4 | Weekly medication adherence (1 = took >= 80% of doses) for 160 patients over 12 weeks, reminder app vs control (long format, for GEE). |
| `ch04_app_retention.csv` | 240 x 4 | Days of app use until stopping for 240 users, app only vs app + nurse check-in, censored at 90 days. |
| `ch05_vital_signs_news2.csv` | 1,500 x 10 | Vital signs, NEWS2 score and band, and 24-h deterioration for 1,500 ward patients. |
| `ch06_deterioration_prediction.csv` | 4,000 x 8 | Seven predictors and a binary deterioration outcome for 4,000 patients (prediction model development and validation). |
| `ch07_ward_staffing_pressure_injury.csv` | 40 x 7 | 40 wards: nursing hours per patient-day, RN proportion, patient-days, pressure-injury counts (pi_od = overdispersed re-simulation). |
| `ch08_fairness_cohort.csv` | 6,000 x 6 | 6,000 patients in groups A/B: latent need, a clinical feature, true high need, and a cost-based proxy label that under-records group B. |
| `ch08_patient_records_k_anonymity.csv` | 1,200 x 4 | 1,200 patient records with quasi-identifiers (age, sex, 5-digit area code, diagnosis) for the k-anonymity exercise. |
| `ch09_eheals_survey.csv` | 400 x 12 | eHEALS item responses (Q1-Q8, 1-5), total score, age and education for 400 adults. |
| `ch10_competency_pre_post.csv` | 120 x 4 | Digital competency scores before and after a course for 60 intervention and 60 control students. |
| `ch11_hospital_at_home.csv` | 600 x 6 | 600 older adults randomized to hospital at home vs inpatient care: length of stay, 30-day readmission, delirium, cost (USD). |
| `ch12_dcbti_engagement.csv` | 400 x 6 | 400 trial participants: arm, baseline ISI, change, modules completed. complier_latent is the simulated (normally unobservable) complier status. |
| `ch12_dcbti_trials_meta.csv` | 10 x 5 | Ten simulated digital CBT-I trials (mean difference in ISI, SE, weight) for the random-effects meta-analysis. |
| `ch13_ai_answer_ratings.csv` | 80 x 4 | 80 AI answers: simulated true category and the ratings of two nurses (Safe / Needs edit / Unsafe). |
| `ch13_ambient_scribe.csv` | 40 x 4 | 40 nurses: documentation minutes per 12-h shift before and after an ambient AI scribe, and AI drafts needing correction (out of 30). |
| `ch14_ehr_downtime_daily.csv` | 730 x 3 | Daily count of EHR downtime events, 2025-01-01 to 2026-12-31, with weekday flag. |
| `ch14_phishing_campaigns.csv` | 12 x 6 | Twelve monthly phishing-simulation campaigns: emails sent, clicks, click rate and Wilson 95% CI. |

## Columns

- `ch01_app_use_by_experience.csv`: `participant_id`, `experience_group`, `app_user`
- `ch02_ehr_flowsheet_raw.csv`: `patient_id`, `hour`, `heart_rate`, `sbp`, `resp_rate`, `spo2`, `temp`
- `ch02_resp_rate_missing_wide.csv`: `patient_id`, `t01`, `t02`, `t03`, `t04`, `t05`, `t06`, `t07`, `t08`, `t09`, `t10`, `t11`, `t12`, `t13`, `t14`, `t15`, `t16`, `t17`, `t18`
- `ch02_resp_rate_true_wide.csv`: `patient_id`, `t01`, `t02`, `t03`, `t04`, `t05`, `t06`, `t07`, `t08`, `t09`, `t10`, `t11`, `t12`, `t13`, `t14`, `t15`, `t16`, `t17`, `t18`
- `ch03_home_weight_telemonitoring.csv`: `patient_id`, `day`, `weight_kg`, `decompensation_day`
- `ch03_rpm_trial_time_to_event.csv`: `patient_id`, `group`, `days`, `event`
- `ch04_adherence_weekly.csv`: `id`, `app`, `week`, `adherent`
- `ch04_app_retention.csv`: `user_id`, `support`, `days_of_use`, `stopped`
- `ch05_vital_signs_news2.csv`: `rr`, `spo2`, `o2`, `sbp`, `hr`, `avpu`, `temp`, `NEWS2`, `band`, `deteriorated_24h`
- `ch06_deterioration_prediction.csv`: `age`, `hr`, `rr`, `sbp`, `spo2`, `lactate`, `wbc`, `deterioration`
- `ch07_ward_staffing_pressure_injury.csv`: `ward`, `nhppd`, `pct_RN`, `patient_days`, `pressure_injuries`, `rate_per_1000`, `pi_od`
- `ch08_fairness_cohort.csv`: `id`, `group`, `need_latent`, `x1_clinical`, `true_high_need`, `proxy_label_cost`
- `ch08_patient_records_k_anonymity.csv`: `age`, `sex`, `zip5`, `dx`
- `ch09_eheals_survey.csv`: `Q1`, `Q2`, `Q3`, `Q4`, `Q5`, `Q6`, `Q7`, `Q8`, `total`, `age`, `education`, `participant_id`
- `ch10_competency_pre_post.csv`: `student_id`, `group`, `pre`, `post`
- `ch11_hospital_at_home.csv`: `group`, `los`, `readmit30`, `delirium`, `cost`, `patient_id`
- `ch12_dcbti_engagement.csv`: `participant_id`, `arm`, `complier_latent`, `baseline_isi`, `isi_change`, `modules_completed`
- `ch12_dcbti_trials_meta.csv`: `Trial`, `n per arm`, `Mean difference`, `SE`, `Weight (%)`
- `ch13_ai_answer_ratings.csv`: `answer_id`, `truth`, `rater1`, `rater2`
- `ch13_ambient_scribe.csv`: `nurse_id`, `doc_minutes_before`, `doc_minutes_after`, `drafts_needing_correction_of_30`
- `ch14_ehr_downtime_daily.csv`: `date`, `weekday`, `events`
- `ch14_phishing_campaigns.csv`: `Campaign`, `Emails sent`, `Clicked`, `Click rate (%)`, `95% CI low`, `95% CI high`

License: same as the repository. If you use these data, cite the book (see `CITATION.cff`).
