# Introduction to Digital Healthcare for Nurses: Companion Notebooks

Practice notebooks for the textbook **_Introduction to Digital Healthcare for Nurses: Data, Telehealth, Wearables and AI in Nursing Practice_** (1st edition, 2026; Wansuk Choi, Taeseok Choi, Seoyoon Heo, Yusung Jang et al.), published by the **Korean Society for Artificial Intelligence in Rehabilitation (KSAIR)** ([ksair.org](https://ksair.org)).

Each chapter of the book has one Google Colab notebook that reproduces the chapter's tables and figures and lets you change the conditions yourself. No installation is needed: click **Open in Colab** next to a chapter.

## Notebooks

| Ch | Chapter | Methods | Run |
|---|---|---|---|
| 1 | Digital Health Concepts and the Changing Role of Nurses | Wilson confidence intervals; use by experience | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch01_Digital_Health_Concepts_and_the_Changing_Role_of_Nurses.ipynb) |
| 2 | Nursing Informatics, EHR Data and Data Literacy | Vital-sign quality checks; missing-data methods | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch02_Nursing_Informatics_EHR_Data_and_Data_Literacy.ipynb) |
| 3 | Telehealth, Telenursing and Remote Patient Monitoring | Weight-alert rule; Kaplan–Meier; alert thresholds | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch03_Telehealth_Telenursing_and_Remote_Patient_Monitoring.ipynb) |
| 4 | Mobile Health Apps and Patient Engagement | MARS ratings; GEE; continued app use | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch04_Mobile_Health_Apps_and_Patient_Engagement.ipynb) |
| 5 | Wearables, Vital-Sign Monitoring and Early Warning Scores | NEWS2 function; ROC; calling thresholds | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch05_Wearables_Vital_Sign_Monitoring_and_Early_Warning_Scores.ipynb) |
| 6 | Artificial Intelligence and Clinical Decision Support in Nursing | Prediction model; calibration; decision curves | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch06_Artificial_Intelligence_and_Clinical_Decision_Support_in_Nur.ipynb) |
| 7 | Big Data, Population Health and Nursing-Sensitive Outcomes | Poisson regression; funnel plot; overdispersion | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch07_Big_Data_Population_Health_and_Nursing_Sensitive_Outcomes.ipynb) |
| 8 | Privacy, Security, Ethics and Algorithmic Fairness | k-anonymity; fairness audit; privacy–utility trade-off | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch08_Privacy_Security_Ethics_and_Algorithmic_Fairness.ipynb) |
| 9 | Digital Health Literacy and Patient and Caregiver Education | Cronbach's α; item analysis; regression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch09_Digital_Health_Literacy_and_Patient_and_Caregiver_Education.ipynb) |
| 10 | Digital Competency of Nurses and Evaluating Educational Outcomes | Pre–post analysis; ANCOVA; sample size | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch10_Digital_Competency_of_Nurses_and_Evaluating_Educational_Outc.ipynb) |
| 11 | Virtual Nursing and Hospital at Home | Risk differences; Erlang C staffing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch11_Virtual_Nursing_and_Hospital_at_Home.ipynb) |
| 12 | Digital Therapeutics and Software as a Medical Device | IMDRF categories; meta-analysis; ITT vs CACE | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch12_Digital_Therapeutics_and_Software_as_a_Medical_Device.ipynb) |
| 13 | Generative AI and Large Language Models in Nursing | Reference audit; Cohen's kappa; readability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch13_Generative_AI_and_Large_Language_Models_in_Nursing.ipynb) |
| 14 | Cybersecurity, System Downtime and Digital Resilience in Nursing | Phishing trends; downtime rates; risk matrix | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-digital-healthcare-for-nurses/blob/main/notebooks/Ch14_Cybersecurity_System_Downtime_and_Digital_Resilience_in_Nurs.ipynb) |

## How to use

1. Click **Open in Colab** for the chapter you want. You need a Google account.
2. In Colab, choose **File → Save a copy in Drive** so that your changes are kept.
3. Choose **Runtime → Run all**. The first run installs a few packages (about 30 seconds). If Colab warns that the notebook was not authored by Google, review it and choose **Run anyway**.
4. Tables (CSV) and figures (PNG, 300 dpi) are written to the `outputs/` folder in the Colab file panel (folder icon on the left). Download them before the session ends; Colab resets idle sessions.
5. A fixed seed (`SEED = 2026`) gives the same numbers as the book. Change the parameters marked in each notebook to explore.

Each notebook in this repository is saved with its outputs, so you can compare your results with those printed in the book before running it.

### Running locally (optional)

```bash
git clone https://github.com/y3korea/ksair-digital-healthcare-for-nurses.git
cd ksair-digital-healthcare-for-nurses
python -m pip install -r requirements.txt jupyter
jupyter lab notebooks/
```

Tested with Python 3.12 and 3.13.

## About the data

- All notebooks use **simulated data created for teaching** with a fixed seed. Results illustrate methods only and must **not** be cited as research findings.
- The same simulated datasets are also saved as CSV files in [`data/`](data/) (see [`data/README.md`](data/README.md) for a description of every file and column), so you can open them in Excel, R, SPSS or jamovi. The notebooks do not need these files to run.
- Clinical thresholds (for example NEWS2 bands or alert rules) are editable parameters. Local guidelines and institutional protocols take precedence.
- Never upload identifiable patient information to Colab or to this repository. Analyse real data only with institutional approval and after de-identification (see Chapter 8 and Appendix A of the book).

## Versions

| Book | Notebook release |
|---|---|
| 1st edition (2026) | `v1.0` |

Corrections after publication are listed in the [releases](https://github.com/y3korea/ksair-digital-healthcare-for-nurses/releases). The notebooks are tested automatically every month on GitHub Actions.

## Reporting problems

Open an [issue](https://github.com/y3korea/ksair-digital-healthcare-for-nurses/issues) with the chapter number, the cell that failed and the error message.

## Licence and citation

- Code in this repository: MIT Licence (see `LICENSE`).
- The text of the book is protected by copyright and is not part of this repository.
- To cite the notebooks, use the **Cite this repository** button (from `CITATION.cff`).
