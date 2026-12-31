# Intelligent Cybersecurity Threat Hunting and Attack Pattern Analysis Platform

## Project Overview

This project focuses on cybersecurity threat hunting and attack pattern analysis using cybersecurity log data.

The project uses Python and Pandas to collect, process, normalize and analyze cybersecurity logs, engineer event frequency features, and validate the processed data.

## Dataset

**Dataset:** Synthetic Cybersecurity Logs for Anomaly Detection

**Source:** Kaggle

**Publisher:** fcWebDev

**Dataset Link:** https://www.kaggle.com/dsv/10211131

**Dataset File:** `advanced_cybersecurity_data.csv`

The dataset contains 10,000 synthetic cybersecurity log records representing HTTP requests and related activities.

## Technologies Used

- Python
- Pandas
- Google Colab
- Jupyter Notebook

## Project Files

| File | Description |
|---|---|
| `Threat_Hunting.ipynb` | Python implementation and practical work for Weeks 01–03 |
| `Threat_Hunting_Project_Documentation.pdf` | Complete project documentation for Weeks 01–03 |

## Work Completed

### Week 01 — Data Collection and Investigation Scenarios

- Collected the public synthetic cybersecurity dataset.
- Identified event fields and existing anomaly labels.
- Defined cybersecurity investigation scenarios.
- Reserved independent session groups for evaluation using Session_ID.
- Verified that no sessions overlapped between the evaluation and remaining groups.

### Week 02 — Log Parsing and Normalization

- Parsed timestamps and standardized them to UTC.
- Normalized HTTP event types.
- Mapped IP addresses to host identifiers.
- Created a normalized schema.
- Implemented malformed-record quarantine.
- Verified sample conversions.

### Week 03 — Event Frequency and Time-Window Aggregates

- Prepared and sorted validated event records by host and timestamp.
- Built host-level rolling event counts.
- Compared 5-minute, 15-minute and 30-minute time windows.
- Calculated inter-event intervals in seconds.
- Audited exact duplicate records and repeated events.
- Checked for missing timestamps.
- Completed feature validation.

## Dataset Limitation

The dataset contains simulated cybersecurity records. Its anomaly labels represent synthetic anomalies and do not indicate verified real-world cyberattacks.

IP addresses are used as available host identifiers and do not necessarily represent permanent physical devices.

## Author

**Deep Audich**

MCA — Silver Oak University
