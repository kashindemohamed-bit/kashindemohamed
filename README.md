# Intelligent Data Matching Tool

![Version](https://img.shields.io/badge/Version-2.1-2563EB?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/Automated_Tests-17-2EA44F?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Live-2EA44F?style=flat-square)

An independent Python-based application for intelligent record linkage, fuzzy matching, duplicate detection, data validation and data quality management.

## Live Application

[![Live Demo](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://intelligent-data-matching.streamlit.app)

**[Open Live Application](https://intelligent-data-matching.streamlit.app)**

Explore the interactive application using fictional sample datasets. No local installation is required.

## Project Overview

The Intelligent Data Matching Tool is designed to compare two datasets, identify potential matching records, detect duplicates and support structured data validation workflows.

The application combines fuzzy name matching, configurable date-of-birth validation, weighted scoring and duplicate detection to help users identify records requiring further review.

## Key Features

- Interactive Streamlit dashboard
- Excel and CSV file upload
- Flexible dataset column mapping
- Intelligent fuzzy name matching
- Name normalization and reordered-name matching
- Configurable date-of-birth tolerance
- Adjustable matching thresholds and scoring weights
- Candidate ranking and ambiguity detection
- Duplicate record detection
- Automated match classification
- Manual review indicators
- Interactive matching results
- CSV and formatted Excel exports
- Synthetic sample datasets
- Automated testing and performance benchmarking

## Technology Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![RapidFuzz](https://img.shields.io/badge/RapidFuzz-2563EB?style=for-the-badge)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-217346?style=for-the-badge)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## Application Workflow

1. Select the built-in synthetic sample datasets or upload two CSV or XLSX files.
2. Map the relevant name and date-of-birth columns.
3. Configure matching thresholds, weights and date tolerance.
4. Run the matching engine.
5. Review suggested matches, duplicate indicators and alternative candidates.
6. Export the results to CSV or formatted Excel.

The default 14-row sample produces:

| Classification | Records |
|---|---:|
| Confirmed Match | 3 |
| Potential Match | 3 |
| Review Required | 7 |
| No Match | 1 |
| Total | 14 |

## Matching Methodology

Names are normalized for punctuation, case and spacing. Exact normalized token sets, including reordered names and retaining token multiplicity, receive a score of 100.

Other names are compared using normalized Indel similarity across the full string and sorted tokens. RapidFuzz accelerates this calculation, while the Python fallback computes the same Indel similarity.

Date-of-birth scores are 100 for exact dates and decrease by 10 points per day within the selected tolerance. Missing, invalid or out-of-tolerance dates score zero.

The weighted matching score is not a probability of identity.

### Match Classification

| Classification | Description |
|---|---|
| Confirmed Match | Equivalent normalized names and exact DOB, meeting the threshold without detected ambiguity or duplicate concerns. |
| Potential Match | Sufficient matching evidence with a name variation or near-date difference. |
| Review Required | Strong name evidence with DOB discrepancies, missing information, ambiguity, repeated records or duplicate concerns. Missing source names also require review. |
| No Match | Insufficient evidence to establish a suggested match. Alternative candidates may still appear. |

All results preserve the original source columns and provide review reasons.

Overlapping output labels are renamed only when necessary. Separate repeated-input, reference-duplicate and shared-reference flags make overlapping issues visible.

Neither the application nor the matching engine modifies or merges input records.

## Performance & Validation

The Intelligent Data Matching Tool has been evaluated using reproducible synthetic datasets with known reference matches.

### Benchmark Results

| Metric | Small Test | Medium Test | Large Test |
|---|---:|---:|---:|
| Input Records | 100 | 500 | 1,000 |
| Reference Records | 100 | 500 | 1,000 |
| Possible Comparisons | 10,000 | 250,000 | 1,000,000 |
| Processing Time | 0.0544s | 1.3163s | 5.0671s |
| Candidate Precision | 94.44% | 94.65% | 94.44% |
| Candidate Recall | 100% | 100% | 100% |
| Confirmed Match Precision | 100% | 100% | 100% |
| Expected Review Flag Rate | 100% | 100% | 100% |
| Missed Correct Candidates | 0 | 0 | 0 |

### Benchmark Highlights

- Processed one million possible record comparisons in approximately five seconds.
- Evaluated 1,600 input records across three synthetic benchmark runs.
- Completed 1.26 million possible record comparisons.
- Achieved 94.51% combined candidate precision.
- Successfully retrieved all 1,360 known reference matches.
- Correctly classified all 720 confirmed matches.
- Flagged all 320 deliberately constructed review cases.
- Identified 80 reference duplicate flags across benchmark runs.

Benchmarks were conducted on a MacBook Pro using Python 3.12 and RapidFuzz 4.0.1.

Processing times exclude file loading, dashboard rendering and report generation. These results are based on synthetic datasets and do not represent guaranteed accuracy on production data.

## Automated Testing

The project includes 17 automated tests covering:

- Exact and fuzzy name matching
- Name normalization and reordered names
- Date-of-birth validation
- Configurable matching weights
- Duplicate record detection
- Ambiguous candidate handling
- Missing and invalid data
- Output column collision handling
- Excel report formatting
- Spreadsheet formula injection prevention

Run the automated tests:

```bash
python -m pytest -v
```

### Reproduce the Benchmarks

The included benchmarking script generates synthetic datasets with known reference matches.

```bash
python benchmark.py --size 100
python benchmark.py --size 500
python benchmark.py --size 1000
```

## Installation & Local Deployment

### 1. Clone the repository

```bash
git clone https://github.com/kashindemohamed-bit/python-data-matching-tool.git
cd python-data-matching-tool
```

### 2. Create a virtual environment

Use Python 3.12 or a compatible Python environment.

```bash
python3 -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install streamlit pandas rapidfuzz openpyxl pytest
```

### 4. Run automated tests

```bash
python -m pytest -q
```

### 5. Launch the application

```bash
python -m streamlit run app.py
```

Open the local application in your browser using:

http://localhost:8501

## Project Structure

- `app.py`: Streamlit interface, file import/export, column mapping and configurable matching rules.
- `matcher.py`: Independent matching engine and duplicate detection.
- `reporting.py`: Collision-safe output columns, CSV safety and formatted Excel reporting.
- `benchmark.py`: Reproducible synthetic performance and validation benchmarks.
- `requirements.txt`: Python project dependencies.
- `tests/`: Automated matching and reporting tests.
- `.streamlit/config.toml`: Application theme configuration.
- `sample_data/`: Synthetic input and reference CSV datasets.
- `README.md`: Project documentation.
- `LICENSE`: MIT license.

## Reporting & Export

The application supports CSV and formatted Excel exports.

The Excel report includes four worksheets:

- Results
- Candidates
- Settings
- Summary

Reports include filtering, frozen headers and color-coded match classifications.

Select **Prepare formatted Excel** before downloading the formatted report.

## Deployment

The application is deployed on Streamlit Community Cloud and connected to this GitHub repository.

**Application URL:**

https://intelligent-data-matching.streamlit.app

**Current version:** 2.1

**Deployment status:** Live demonstration

## Future Development

- Advanced candidate blocking and indexing
- Large-scale dataset matching
- Parallel processing
- Extended matching criteria
- Enhanced review workflows

## Scope & Data Privacy

This prototype compares every input/reference pair and restricts runs to one million comparisons.

It is an independent portfolio demonstration and not a production identity-resolution system.

Use only fictional or synthetic data when interacting with the public application.

No sensitive or employer-owned data, internal system connections or confidential source code should be published or uploaded.

Review all suggested matches before using the results. Dates are parsed as ISO or the selected DMY/MDY order. Use dates with four-digit years.

## License

This project is licensed under the MIT License.

See the LICENSE file for details.

---

## Developer

**Kashinde Mohamedi Hassani**

Data & BI Specialist | Data Engineering | Software Development

Passionate about transforming complex data into meaningful insights and developing practical digital solutions.

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kashindemohamed-bit)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kashinde_Mohamedi-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kashinde-mohamedi-32539a84/)
