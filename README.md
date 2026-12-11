# NVD Explorer

NVD Explorer is a web application that allows users to search the National Vulnerability Database (NVD) using Common Platform Enumeration (CPE) identifiers and retrieve all associated Common Vulnerabilities and Exposures (CVEs).

The application provides vulnerability analysis, severity classification, filtering, sorting, and reporting capabilities through an easy-to-use web interface.

---

## Features

- Search vulnerabilities by CPE
- Retrieve CVEs directly from NVD
- Severity Classification
    - Critical
    - High
    - Medium
    - Low
    - Unknown
- CVSS Score Analysis
- Search and Filter Results
- Sort CVEs by Severity, CVSS, or Published Date
- Direct Links to NVD Vulnerability Records
- Responsive Web Interface
- FastAPI Backend
- DataTables Integration

---

## Example

Input CPE:

```text
cpe:2.3:a:python:python:3.8.3:-:*:*:*:*:*:*
```

Output:

```text
Total CVEs: 56

Critical: 7
High: 18
Medium: 22
Low: 3
Unknown: 6
```

---

# What is NVD?

The National Vulnerability Database (NVD) is the U.S. Government repository of standards-based vulnerability management data.

NVD is maintained by:

- National Institute of Standards and Technology (NIST)

Website:

https://nvd.nist.gov

NVD enriches public CVE records with:

- CVSS Scores
- Severity Ratings
- CWE Information
- CPE Information
- References
- Attack Vectors

---

# What is NIST?

NIST stands for:

National Institute of Standards and Technology

NIST develops standards related to:

- Cybersecurity
- Cryptography
- Risk Management
- Software Security
- Zero Trust
- Federal Security Requirements

Many cybersecurity frameworks originate from NIST, including:

- NIST Cybersecurity Framework (CSF)
- SP 800-53
- SP 800-171
- SP 800-207 (Zero Trust)

---

# What is a CVE?

Common Vulnerabilities and Exposures (CVE) is a standardized identifier assigned to publicly disclosed vulnerabilities.

Example:

```text
CVE-2021-44228
```

(Log4Shell)

A CVE identifies a vulnerability but does not necessarily provide risk analysis.

---

# What is a CVSS Score?

CVSS stands for:

Common Vulnerability Scoring System

Severity ranges:

| Score | Severity |
|---------|----------|
| 0.0 | None |
| 0.1 - 3.9 | Low |
| 4.0 - 6.9 | Medium |
| 7.0 - 8.9 | High |
| 9.0 - 10.0 | Critical |

Example:

```text
CVSS: 9.8 Critical
```

---

# What is a CPE?

CPE stands for:

Common Platform Enumeration

A CPE uniquely identifies software, operating systems, firmware, and hardware products.

Example:

```text
cpe:2.3:a:python:python:3.8.3:-:*:*:*:*:*:*
```

Breakdown:

| Field | Value |
|---------|---------|
| Type | Application |
| Vendor | Python |
| Product | Python |
| Version | 3.8.3 |

---

# How the Application Works

```text
User
 ↓
Web UI
 ↓
FastAPI Backend
 ↓
NVD API
 ↓
CVE Retrieval
 ↓
CVE Parsing
 ↓
Severity Analysis
 ↓
Rendered Results
```

---

# Tech Stack

## Backend

- Python
- FastAPI
- Requests
- Jinja2

## Frontend

- HTML
- Bootstrap 5
- DataTables

## Data Source

- NVD API 2.0

---

# Obtaining an NVD API Key

1. Visit:

https://nvd.nist.gov/developers/request-an-api-key

2. Enter your email address.

3. Submit the request.

4. Check your email.

5. Activate the API key.

You will receive:

```text
xxxxxxxxxxxxxxxxxxxxxxxx
```

Create a `.env` file:

```env
NVD_API_KEY=YOUR_API_KEY
```

---

# Installation

Clone repository:

```bash
git clone https://github.com/yourusername/NVD-Explorer.git
```

Enter project:

```bash
cd NVD-Explorer
```

Create virtual environment:

```bash
python -m venv .venv
```

Activate:

Windows:

```bash
.venv\Scripts\activate
```

Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
uvicorn app:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

---

# Security Notice

This project is intended for:

- Vulnerability research
- Security testing
- SBOM analysis
- Product security engineering
- Vulnerability management
- Educational purposes

This application only consumes publicly available data from NVD.

---

# Future Enhancements

- CSV Export
- Excel Export
- JSON Export
- HTML Reports
- CVSS Distribution Charts
- EPSS Integration
- CISA KEV Integration
- SBOM Upload
- SPDX Support
- CycloneDX Support
- Vulnerability History Tracking
- Local CVE Cache

---

# License

MIT License
