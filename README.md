# Applied Data Science with Python: From Fundamentals to Machine Learning

<div align="center">
  <h2>Learn by exploring. Build by doing.</h2>
  <p>A practical, notebook-first path from Python fundamentals to data science and machine learning applications.</p>
  <p>Created and maintained by <strong>Rodrigo Rodríguez Galindo</strong>.</p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10 or later">
    <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter notebooks">
    <img src="https://img.shields.io/badge/Focus-Data%20Science%20%7C%20ML-2E8B57" alt="Data science and machine learning">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
  </p>
</div>

> **Independence notice:** This is a personal, community-oriented learning repository. It is not an official product, course, publication, endorsement, certificate, or partnership of GCI World 2026, Tokyo University, or any other institution. Prior learning materials are inspiration only; no institutional affiliation or endorsement is claimed.

## Overview

This repository organizes practical notebooks into a progressive learning path, from Python fundamentals through data preparation, visualization, supervised learning, evaluation, and portfolio projects. It is intended for self-study, experimentation, and community contributions—not as a credential or a substitute for a formal course.

The notebooks include guided exercises and exploratory projects. Some exercises originated in a personal learning journey; their presence here does not imply ownership of, or endorsement by, any course provider. Original handouts and source packages are intentionally kept out of the published repository. Check the source and redistribution terms of any third-party material before sharing or reusing it.

## Learning objectives

- Write and understand clear Python for data work.
- Load, inspect, clean, transform, and visualize tabular data.
- Build supervised learning workflows and evaluate model performance appropriately.
- Engineer useful features while avoiding leakage and unsupported conclusions.
- Translate analytical findings into practical business questions and recommendations.
- Develop reproducible notebooks and communicate assumptions, limits, and results.

## Skills covered

**Python** · **NumPy** · **pandas** · **Matplotlib** · **scikit-learn** · **SQL** · **Jupyter** · exploratory data analysis · data cleaning · visualization · supervised learning · model evaluation · feature engineering · marketing analytics · churn analysis · classification · reproducible analysis · responsible data handling

## Learning roadmap

| Stage | Topic | What you will practice |
|---|---|---|
| 01 | [Python Fundamentals](./01-Python-Fundamentals/) | Core syntax, data types, control flow, functions, and debugging |
| 02 | [Data Manipulation](./02-Data-Manipulation/) | Efficient array and table operations with NumPy and pandas |
| 03 | [Data Cleaning](./03-Data-Cleaning/) | Missing values, inconsistent records, and data-quality checks |
| 04 | [Data Visualization](./04-Data-Visualization/) | Exploratory plots and communicating patterns with Matplotlib |
| 05 | [Supervised Learning](./05-Supervised-Learning/) | Framing prediction tasks and fitting supervised models |
| 06 | [Model Evaluation](./06-Model-Evaluation/) | Validation, metrics, and interpreting model performance |
| 07 | [Feature Engineering](./07-Feature-Engineering/) | Transforming raw fields into useful model inputs |
| 08 | [Business and Marketing Analytics](./08-Business-and-Marketing-Analytics/) | Applying analysis to customer and marketing questions |
| 09 | [SQL Fundamentals](./09-SQL-Fundamentals/) | Relational databases, filtering, aggregation, joins, and running SQL from Python |
| A | [Capstone Project](./A-Capstone-Project/) | Telecom churn analysis and value-oriented retention planning |
| B | [Industry Challenge](./B-Industry-Challenge/) | A Home Credit default-risk modeling exercise |

## Repository structure

```text
Applied_Data_Science_with_Python/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── .gitignore
├── requirements.txt
├── requirements-capstone.txt
├── requirements-challenge.txt
├── 01-Python-Fundamentals/
│   └── python-fundamentals.ipynb
├── 02-Data-Manipulation/
│   └── numpy-efficient-data-manipulation.ipynb
├── 03-Data-Cleaning/
│   └── pandas-data-cleaning.ipynb
├── 04-Data-Visualization/
│   └── data-visualization-with-matplotlib.ipynb
├── 05-Supervised-Learning/
│   └── supervised-learning.ipynb
├── 06-Model-Evaluation/
│   └── model-evaluation.ipynb
├── 07-Feature-Engineering/
│   └── feature-engineering.ipynb
├── 08-Business-and-Marketing-Analytics/
│   └── marketing-analytics.ipynb
├── 09-SQL-Fundamentals/
│   └── sql-fundamentals.ipynb
├── A-Capstone-Project/
│   ├── README.md
│   ├── dataset-overview.md
│   └── telecom-churn-retention-analysis.ipynb
└── B-Industry-Challenge/
    ├── README.md
    └── home-credit-risk-modeling.ipynb
```

The challenge input data, capstone CSV data, generated submissions, and original source handouts are not part of this GitHub tree. The `.gitignore` keeps local copies out of Git by default. See each project README for expected local file paths and data-handling guidance.

## Technologies

- Python 3.10 or later
- JupyterLab / Jupyter Notebook
- NumPy, pandas, Matplotlib, and Seaborn
- scikit-learn, SciPy, and Requests
- LightGBM and XGBoost for the capstone
- CatBoost and Optuna for the industry challenge

The requirements files separate the core environment from optional project-specific model libraries.

## Get started

### Recommended prerequisites

- Basic computer and command-line familiarity.
- No advanced mathematics is required to begin; algebra, probability, and basic statistics become useful in the modeling sections.
- A working Python 3.10+ installation and enough memory for the datasets used in the projects.

### Installation

Clone or download the repository, then create an isolated Python environment from its root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

On macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

For the advanced projects, install their additional dependencies as needed:

```bash
python -m pip install -r requirements-capstone.txt
# or
python -m pip install -r requirements-challenge.txt
```

In PowerShell, run `python -m pip install -r requirements-capstone.txt` or `python -m pip install -r requirements-challenge.txt` after activating `.venv`.

Open a notebook from the roadmap and select the `.venv` kernel. Some fundamentals cells are intentionally left as learner exercises, marked `# WRITE ME!`; complete them before relying on their results. The notebooks in `03-Data-Cleaning`, `04-Data-Visualization`, `05-Supervised-Learning`, `07-Feature-Engineering`, and `08-Business-and-Marketing-Analytics` expect `MyAnimeList-Database-master/data/anime.csv` relative to the repository root. That dataset is not included. Obtain it only from an authorized source and verify its terms before use. The capstone and challenge datasets are also intentionally excluded; see their project READMEs for paths. Do not commit raw data, private records, credentials, or generated submissions.

## Learning outcomes

By working through the materials and adapting the projects, learners can build experience with:

- structuring a small Python data-analysis workflow;
- explaining cleaning and feature-transformation choices;
- selecting and interpreting evaluation metrics for a prediction task;
- making visual summaries that support, rather than overstate, conclusions;
- connecting model outputs to a decision context and documenting limitations; and
- presenting reproducible work that another person can inspect and extend.

These are learning goals, not guaranteed results, certifications, or professional qualifications.

## Portfolio value

The capstone and challenge provide starting points for demonstrating a complete analytical process: business framing, data exploration, preparation, modeling, evaluation, and communication. Before using any notebook or report as a portfolio piece, make the analysis reproducible, cite data and methods, remove sensitive information, verify redistribution permissions, and clearly distinguish your own work from inspirations or source material.

## Credits and attribution

This repository's curriculum structure, project organization, and accompanying documentation were assembled by **Rodrigo Rodríguez Galindo** as an independent learning initiative. The telecom churn analysis is presented as an individual portfolio project. This credit does not claim authorship or ownership of third-party datasets, referenced research, external images, or learning material that informed the exercises. Sources are credited in the relevant notebooks where known; verify permissions and retain the original attribution before reusing third-party material.

## Contributing

Issues, corrections, and educational improvements are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) and follow the [Code of Conduct](./CODE_OF_CONDUCT.md). Contributions should be original or properly attributed, runnable where practical, and free of datasets or content that you do not have permission to publish.

## License

The MIT License in [LICENSE](./LICENSE) applies to repository contributions that their respective contributors are authorized to license. It does not grant rights to third-party datasets, source materials, trademarks, or other separately licensed content. Confirm the rights and terms for such material independently before use or redistribution.

## Contact

**Maintainer:** Rodrigo Rodríguez Galindo. For project questions or suggested improvements, use the **Issues** or **Discussions** tabs on the GitHub repository page. Please do not post private information, restricted data, or sensitive conduct reports publicly.
