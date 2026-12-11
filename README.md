# NVD Explorer

NVD Explorer is a web application for finding and prioritising vulnerabilities. It searches the National Vulnerability Database (NVD) by Common Platform Enumeration (CPE) identifier, product keyword, or CVE ID, and retrieves the matching Common Vulnerabilities and Exposures (CVEs).

Each CVE is enriched with real-world context: whether it is actively exploited (CISA KEV), how likely it is to be exploited (FIRST EPSS), which versions are affected, and which version fixes it. The results can be filtered, compared, tracked over time, and exported to Excel, CSV, JSON, or a standalone HTML report.

---

## Features

### Search

- Search by **CPE** (exact version, or product-level wildcard such as `cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*`)
- Search by **keyword** (e.g. `log4j`, `openssl heartbleed`)
- Search by **CVE ID** in the same box as the keyword (jumps straight to the CVE detail page)
- **Product finder**: type a product name, pick the vendor/product and a version, and the CPE is built for you
- **Bulk search**: paste or upload (`.txt`, `.csv`, `.list`) a list of CPEs (up to 30) and get one merged result set
- Filters: severity, published date range, CWE, "actively exploited (KEV) only", "has a fix", minimum EPSS, and "new since last check"
- Shareable URLs: every search and filter combination is a plain `GET` URL

### Context for every CVE

- **Severity classification**: Critical, High, Medium, Low, Unknown
- **CVSS analysis**: all CVSS versions are kept (v4.0, v3.1, v3.0, v2); the most useful one is shown as the headline score, with a readable breakdown of the metrics (Attack Vector, Complexity, Privileges, ...)
- **CISA KEV**: flags vulnerabilities known to be exploited in the wild, including the due date, required action, and ransomware use
- **EPSS**: exploitation probability and percentile (FIRST.org)
- **Priority score (0-100)** combining CVSS, EPSS, and KEV into Urgent / High / Medium / Low (see [Priority score](#priority-score))
- **CWE** weakness IDs with readable names and links
- **Affected versions** with start/end ranges, and **"Fixed in"** hints. When you search a specific version (e.g. 3.8.3) only the fix for that branch is suggested
- **References** de-duplicated by URL and tagged (Patch, Exploit, Vendor Advisory, ...)

### Pages

| Page | What it does |
|------|--------------|
| **Dashboard** (`/`) | Search box (product finder, CPE, keyword / CVE ID), CVEs published in the last 7 days by severity, recently added KEV entries, and your recent searches |
| **Results** (`/search`) | Summary cards (totals, priority, KEV, fixes available, exploit references), charts (severity, CVSS score distribution, CVEs per year, top CWEs), and a sortable, searchable table |
| **CVE detail** (`/cve/CVE-...`) | Full description, all CVSS scores, KEV/EPSS, CWEs, affected ranges, fixes, and references |
| **Compare** (`/compare`) | Compare two versions of a product: CVEs fixed, newly introduced, and shared |
| **Bulk** (`/bulk`) | Search many CPEs at once from pasted text or an uploaded file |
| **Watchlist** (`/watchlist`) | Track products over time, re-check them, and see only the CVEs that are new since you last reviewed |
| **History** (`/history`) | Re-run any past search, including its filters |

### Export

Every results page, single CVE page, and comparison can be downloaded:

| Format | Contents |
|--------|----------|
| **Excel** (`.xlsx`) | Styled workbook with *Summary*, *CVEs*, *Affected Versions*, and *References* sheets, clickable links, frozen header, and filters. Comparisons add *Only in A*, *Only in B*, and *In both* sheets |
| **CSV** (`.csv`) | One row per CVE, UTF-8 with BOM so Excel opens it correctly |
| **JSON** (`.json`) | Full structured data, ready for scripts and pipelines |
| **HTML report** (`.html`) | Self-contained report (no external scripts or styles) you can email or attach to a ticket |

- Choose to export **all results** or only the **rows currently shown** in the table (after your table search and filters).
- Files are generated in memory and sent as browser downloads with timestamped names, e.g. `nvd-python-python-3-8-3-20261211-195706.xlsx`. Nothing is written to disk on the server.
- Cell values that start with `=`, `+`, `-`, or `@` are neutralised to prevent spreadsheet formula injection.

### Reliability

- Automatic pagination, rate-limit throttling, and retry with backoff against the NVD API
- Local SQLite cache (default 6 hours); if NVD is unreachable, the last cached result is shown with a notice
- Clear, friendly error pages instead of stack traces

---

## Example

Input CPE:

```text
cpe:2.3:a:python:python:3.8.3:-:*:*:*:*:*:*
```

Output (counts at the time of writing; NVD changes daily):

```text
Total CVEs: 53

Critical: 8
High: 25
Medium: 18
Low: 2
Unknown: 0

Priority:  Urgent 2 | High 10 | Medium 26 | Low 15
With a fix available: 51
With public exploit references: 24
```

Data sources used for this search: NVD, CISA KEV, FIRST EPSS.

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

A CVE identifies a vulnerability but does not necessarily provide risk analysis. That is why NVD Explorer adds CVSS, EPSS, and KEV context on top of it.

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

A CVE can carry several scores (CVSS v4.0, v3.1, v3.0, v2). NVD Explorer prefers v3.1, then v4.0, v3.0, and v2, and favours NVD's primary assessment. Newly published CVEs often have no score yet and are shown as **Unknown / Unrated** until NVD analyses them.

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

If the version is `*` (e.g. `cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*`), NVD Explorer treats it as a **product-level** search and returns CVEs for every version of that product.

---

# What is CISA KEV?

The CISA **Known Exploited Vulnerabilities** catalog lists vulnerabilities that are confirmed to be exploited in the wild. A KEV entry means attackers are already using the flaw, so it should be fixed first regardless of its CVSS score.

https://www.cisa.gov/known-exploited-vulnerabilities-catalog

---

# What is EPSS?

The **Exploit Prediction Scoring System** (maintained by FIRST.org) estimates the probability, from 0% to 100%, that a CVE will be exploited in the next 30 days. A "High" CVSS with a tiny EPSS is usually less urgent than a "Medium" CVSS with a high EPSS.

https://www.first.org/epss/

---

# Priority score

CVSS alone says how bad a flaw *could* be. The priority score (0-100) blends in how likely it is to be exploited:

| Signal | Contribution |
|--------|--------------|
| CVSS | up to 50 points (up to 70 if no EPSS is available) |
| EPSS | up to 30 points (an EPSS of 25% or more counts as the maximum) |
| CISA KEV | +20 points, and always **Urgent** (score at least 85) |

| Priority | Rule |
|----------|------|
| **Urgent** | Score of 75 or more, or listed in KEV |
| **High** | Score of 55 or more, or CVSS of 9.0 or more |
| **Medium** | Score of 35 or more |
| **Low** | Everything else |
| **Unrated** | No CVSS, EPSS, or KEV data yet |

Every CVE shows the reason behind its rating (for example *"Actively exploited (CISA KEV); EPSS 94% exploitation probability; CVSS 10"*). The score is a triage aid, not a replacement for your own risk assessment.

---

# How the Application Works

```text
User
 ↓
Web UI (search, filters, bulk, compare, watchlist)
 ↓
FastAPI Backend
 ↓
Local SQLite cache ──(hit)──→ cached CVEs
 ↓ (miss)
NVD API (CVE 2.0 / CPE 2.0)
 ↓
CVE Parsing (CVSS, CWE, affected ranges, fixes, references)
 ↓
Enrichment (CISA KEV + FIRST EPSS + priority score)
 ↓
Filters & Analytics
 ↓
Rendered Results  →  Excel / CSV / JSON / HTML export
```

---

# Tech Stack

## Backend

- Python
- FastAPI + Uvicorn
- Jinja2
- SQLAlchemy (SQLite) for history, watchlist, bulk jobs, and the response cache
- Requests
- openpyxl (Excel export)

## Frontend

- HTML + Jinja2 templates
- Bootstrap 5 (dark theme) and Bootstrap Icons
- jQuery + DataTables
- Chart.js

The front-end libraries are loaded from public CDNs, so the browser needs internet access.

## Data Sources

- NVD CVE API 2.0
- NVD CPE API 2.0
- CISA Known Exploited Vulnerabilities (KEV) feed
- FIRST EPSS API

---

# Obtaining an NVD API Key

An API key is optional but strongly recommended. Without one NVD allows about 5 requests per 30 seconds; with one it allows about 50.

1. Visit: https://nvd.nist.gov/developers/request-an-api-key

2. Enter your email address.

3. Submit the request.

4. Check your email.

5. Activate the API key.

You will receive:

```text
xxxxxxxxxxxxxxxxxxxxxxxx
```

Create a `.env` file in the project root:

```env
NVD_API_KEY=YOUR_API_KEY
```

---

# Configuration

All settings are optional and are read from environment variables or the `.env` file:

| Variable | Default | Description |
|----------|---------|-------------|
| `NVD_API_KEY` | *(none)* | NVD API key. Raises the rate limit roughly tenfold |
| `VERIFY_SSL` | `false` | Set to `true` to verify TLS certificates for outbound requests |
| `RESULTS_PER_PAGE` | `2000` | NVD page size (maximum 2000) |
| `MAX_RESULTS` | `6000` | Safety cap on CVEs fetched for a single query |
| `CACHE_TTL_HOURS` | `6` | How long NVD results are cached locally (`0` disables the cache) |
| `ENABLE_ENRICHMENT` | `true` | Set to `false` to skip the CISA KEV and EPSS lookups |
| `MAX_BULK_CPES` | `30` | Maximum number of CPEs accepted in one bulk search |

Example `.env`:

```env
NVD_API_KEY=YOUR_API_KEY
VERIFY_SSL=true
CACHE_TTL_HOURS=6
```

> `VERIFY_SSL` defaults to `false` so the app works behind corporate proxies that re-sign TLS traffic. If your network does not do that, set it to `true`.

---

# Installation

Requires Python 3.11 or newer (the current FastAPI, SQLAlchemy 2.1, and Starlette releases need it). Developed and tested on Python 3.15.

Clone repository:

```bash
git clone https://github.com/dry5kulll/nvd-explorer.git
```

Enter project:

```bash
cd nvd-explorer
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

The SQLite database (`database/history.db`) and the `logs/` folder are created automatically on first start.

---

# Usage

1. Open the dashboard and choose a search type: **Product finder**, **CPE**, or **Keyword / CVE ID**.
2. Optionally set filters (severity, dates, CWE, KEV only, has a fix, minimum EPSS).
3. Review the summary cards and charts, then sort or search the table.
4. Click a CVE for its full detail page, including affected ranges and fixed versions.
5. Download the results as Excel, CSV, JSON, or an HTML report.
6. Add a product to the **Watchlist** to be told about new CVEs the next time you check.

Searches are plain URLs, so they can be bookmarked and shared:

```text
/search?cpe=cpe:2.3:a:python:python:3.8.3:-:*:*:*:*:*:*&severity=CRITICAL&severity=HIGH
/search?q=log4j&kev=1&min_epss=0.5
/export/xlsx?q=log4j&kev=1
```

| Parameter | Meaning |
|-----------|---------|
| `cpe` | CPE 2.3 string |
| `q` | Keyword search |
| `bulk` | ID of an uploaded bulk job |
| `severity` | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `UNKNOWN` (repeat to select several) |
| `from`, `to` | Published date range (`YYYY-MM-DD`) |
| `cwe` | Only CVEs with this CWE (e.g. `CWE-502`) |
| `kev` | `1` to show only actively exploited CVEs |
| `fix` | `1` to show only CVEs with a known fix |
| `min_epss` | Minimum EPSS, from `0` to `1` |
| `watch`, `new` | Search a watchlist item; `new=1` shows only CVEs not yet reviewed |
| `refresh` | `1` to bypass the cache |

## JSON endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/health` | Health check |
| `GET /api/test-nvd` | Checks that the NVD API is reachable |
| `GET /api/products?q=nginx` | Product finder (vendor/product matches) |
| `GET /api/versions?part=a&vendor=...&product=...` | Known versions of a product (`part` is `a`, `o`, or `h`) |
| `GET /api/dashboard` | Data behind the dashboard |

---

# Project Structure

```text
nvd-explorer/
├── app.py                  # FastAPI app, error handlers, startup
├── config.py               # Settings read from environment / .env
├── web.py                  # Jinja2 setup and template globals
├── requirements.txt        # Python dependencies
├── LICENSE                 # MIT License
├── routers/
│   ├── pages.py            # HTML pages, exports, forms
│   └── api.py              # JSON endpoints
├── services/
│   ├── nvd_client.py       # NVD API access (pagination, throttle, retry)
│   ├── cve_parser.py       # CVSS, CWE, affected ranges, fixes, references
│   ├── enrichment.py       # CISA KEV, EPSS, priority score
│   ├── analytics.py        # Summary statistics for charts
│   ├── query.py            # Search parameters and local filtering
│   ├── cve_service.py      # Search orchestration, compare, dashboard
│   ├── export_service.py   # Excel / CSV / JSON / HTML builders
│   ├── product_service.py  # Product and version finder
│   ├── bulk_service.py     # Bulk CPE upload
│   ├── watchlist_service.py# Watchlist and "new since" tracking
│   ├── history_service.py  # Search history
│   ├── cache.py            # SQLite response cache
│   └── cwe_data.py         # CWE names and links
├── models/                 # SQLAlchemy models
├── database/               # SQLite setup (history.db is created at runtime)
├── templates/              # Jinja2 pages (dashboard, results, detail, ...)
├── static/                 # CSS and JavaScript
├── utils/                  # Logging, CPE validation, formatting helpers
└── tests/                  # Unit tests and offline fixtures
```

---

# Running the Tests

```bash
python -m unittest discover -s tests -t .
```

The tests run fully offline using recorded NVD and KEV samples (including the real CVE-2021-44228 record). They cover the CVE parser, the priority score, filtering, the version logic, and every export format.

---

# Security Notice

This project is intended for:

- Vulnerability research
- Security testing
- SBOM analysis
- Product security engineering
- Vulnerability management
- Educational purposes

This application only consumes publicly available data from NVD, CISA, and FIRST. Search terms and CPE strings are sent to the NVD API, and CVE IDs are sent to the FIRST EPSS API, so do not put confidential information in searches. The app has no login and stores its history locally, so run it on a trusted machine or behind your own access controls rather than exposing it to the public internet.

---

# Future Enhancements

- SBOM Upload
- SPDX Support
- CycloneDX Support
- Scheduled watchlist checks with email or chat notifications
- Docker image
- Offline mode with a full local mirror of the NVD feed

---

# License

MIT License. See the [LICENSE](LICENSE) file for the full text.
