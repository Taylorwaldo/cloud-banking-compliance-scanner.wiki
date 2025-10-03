# API Reference

## Core Scripts

### `banking_compliance_scanner.sh`

Main orchestration script for running compliance scans.

**Usage:**
```bash
./scripts/banking_compliance_scanner.sh <framework>
```

**Parameters:**
- `framework` - Compliance framework to scan against
  - `ffiec` - Federal Financial Institutions Examination Council
  - `pci-dss` - Payment Card Industry Data Security Standard
  - `sox` - Sarbanes-Oxley / SOC2
  - `cis` - CIS AWS Foundations Benchmark 2.0
  - `quick-test` - Fast test with 3 checks
  - `all-banking` - Run all banking frameworks
  - `list` - Show available frameworks

**Returns:**
- OCSF JSON report: `reports/<framework>_<timestamp>.ocsf.json`
- HTML report: `reports/<framework>_<timestamp>.html`
- Executive summary: `reports/executive_summary_<timestamp>.md`

**Example:**
```bash
./run_scanner.sh ffiec
```

---

### `generate_summary.py`

Processes raw Prowler OCSF output into executive reports.

**Usage:**
```bash
python3 scripts/generate_summary.py --reports-dir <path> --timestamp <timestamp>
```

**Parameters:**
- `--reports-dir` - Directory containing Prowler reports (required)
- `--timestamp` - Scan timestamp identifier (required)

**Key Functions:**
- `parse_prowler_ocsf_json(json_file)` - Parses NDJSON format findings
- `calculate_risk_score(findings)` - Returns 0-100% compliance score
- `categorize_banking_findings(findings)` - Groups by banking domain
- `get_compliance_grade(score)` - Converts score to letter grade

**Returns:**
- `executive_summary_<timestamp>.json` - Machine-readable summary
- `executive_summary_<timestamp>.md` - Human-readable summary

---

### `view_report.sh`

Report management utility.

**Usage:**
```bash
./scripts/view_report.sh <command>
```

**Commands:**
- `list` - Show all available reports
- `open` - Open latest HTML report in browser

---

## GitHub Actions Workflow

**File:** `.github/workflows/compliance-scan.yml`

**Triggers:**
- Schedule: Every Monday at 2 AM UTC
- Push to main branch
- Manual dispatch via GitHub UI

**Outputs:**
- Downloadable artifacts in Actions tab
- Reports stored for 90 days

---

## Environment Requirements

**Prerequisites:**
- Python 3.x with virtual environment
- AWS CLI configured with credentials
- Prowler 5.12.0+

**Setup:**
```bash
./setup.sh
```