# Cloud Banking Compliance Scanner - Technical Documentation

## Project Overview

This project is an automated security scanner that evaluates AWS cloud infrastructure against banking regulations including PCI-DSS, SOX, and FFIEC. The scanner identifies security vulnerabilities, generates comprehensive reports, and demonstrates measurable security improvements through before/after comparisons.

---

## Core Scripts (`scripts/` directory)

### 1. `banking_compliance_scanner.sh` - Main Orchestrator

The primary orchestration script that coordinates all scanning operations and report generation.

**Key responsibilities:**
- Displays project banner and validates prerequisites
- Verifies installation of required tools (Prowler, AWS CLI)
- Executes security scans against multiple compliance frameworks
- Manages scan outputs with timestamp-based organization
- Triggers Python-based report generation

**Supported compliance frameworks:**
- `pci-dss` - Payment Card Industry Data Security Standard
- `sox` - Sarbanes-Oxley Act (SOC2)
- `ffiec` - Federal Financial Institutions Examination Council
- `quick-test` - Limited scope test (3 checks)
- `all-banking` - Comprehensive multi-framework scan

**Code example - Framework execution:**
```bash
case $framework in
    "ffiec")
        $PROWLER_CMD aws \
            --compliance ffiec_aws \
            --output-formats json-ocsf html \
            --output-directory "$REPORTS_DIR" \
            --output-filename "$output_name" 
        ;;
esac
```

**Usage pattern:**
```bash
./run_scanner.sh ffiec
```

This command initiates an FFIEC compliance scan, storing results in the `reports/` directory with timestamp identification.

---

### 2. `generate_summary.py` - Report Generator

A Python-based data transformation engine that converts raw Prowler scan data into executive-readable formats.

**Core functionality:**

#### Parsing OCSF JSON Data
The script processes Prowler's OCSF (Open Cybersecurity Schema Framework) output in NDJSON format:

```python
def parse_prowler_ocsf_json(self, json_file):
    """Parse Prowler OCSF JSON output (NDJSON format)"""
    findings = []
    with open(json_file, 'r') as f:
        for line_num, line in enumerate(f, 1):
            if line.strip():
                try:
                    finding = json.loads(line)
                    findings.append(finding)
                except json.JSONDecodeError as e:
                    print(f"Skipping line {line_num}: {e}")
    return findings
```

Each line represents a single security check with fields like `status_code` (1=Pass, 2=Fail) and `severity_id`.

#### Risk Score Calculation
The scanner calculates a compliance percentage based on pass/fail ratios:

```python
def calculate_risk_score(self, findings):
    """Calculate risk score for banking environment"""
    passed = sum(1 for f in findings if f.get('status_code') == 1)
    failed = sum(1 for f in findings if f.get('status_code') == 2)
    total = passed + failed
    
    if total == 0:
        return 100
    
    risk_score = (passed / total) * 100
    return round(risk_score, 2)
```

#### Banking-Specific Categorization
Findings are organized into industry-relevant domains:

```python
categories = {
    'Data Protection': [],      # S3, backups, databases, RDS, EBS
    'Access Control': [],        # IAM, MFA, passwords, policies
    'Encryption': [],            # KMS, TLS, SSL, certificates
    'Audit & Logging': [],       # CloudTrail, CloudWatch, Config
    'Network Security': [],      # VPC, security groups, firewalls
    'Incident Response': []      # GuardDuty, alarms, detective controls
}
```

The categorization uses keyword matching:

```python
keyword_map = {
    'Data Protection': ['s3', 'backup', 'snapshot', 'rds', 'ebs'],
    'Access Control': ['iam', 'mfa', 'password', 'access', 'role'],
    # ... additional mappings
}
```

#### Compliance Grading
The system assigns letter grades based on compliance scores:

```python
def get_compliance_grade(self, score):
    if score >= 95:
        return 'A+ (Exceeds Banking Standards)'
    elif score >= 90:
        return 'A (Meets Banking Standards)'
    elif score >= 80:
        return 'B (Acceptable with Improvements Needed)'
    elif score >= 70:
        return 'C (Significant Gaps - Regulatory Risk)'
    else:
        return 'F (Critical - Immediate Action Required)'
```

**Output formats:**
- **JSON** - Machine-readable data for integrations
- **Markdown** - Human-readable executive summaries

---

### 3. `generate_before_after.py` - Visual Comparison Generator

Creates an HTML visualization demonstrating security transformation achieved through remediation efforts.

**Important:** This script generates a **static HTML template** with hardcoded metrics. The values must be manually updated to reflect actual scan results from your environment.

**Visual elements:**
```python
html = """
<div class="before">
    <h2>BEFORE</h2>
    <div class="score">0%</div>
    <p><strong>Grade: F</strong></p>
    <div class="metrics">
        <div class="metric-item">❌ 29 Total Failures</div>
        <div class="metric-item">🔴 2 Critical Issues</div>
        <div class="metric-item">⚠️ No CloudTrail</div>
        <div class="metric-item">⚠️ No Root MFA</div>
    </div>
</div>

<div class="after">
    <h2>AFTER</h2>
    <div class="score">61.29%</div>
    <p><strong>Grade: C</strong></p>
    <div class="metrics">
        <div class="metric-item">✅ 38 Checks Passing</div>
        <div class="metric-item">✅ Critical Issues Fixed</div>
        <div class="metric-item">✅ CloudTrail Enabled</div>
    </div>
</div>
"""
```

**Note:** This is a static HTML template. Metrics must be manually updated to reflect actual scan results.

**Impact metrics displayed:**
- Compliance score improvement (61% increase)
- Security controls remediated (38 fixes)
- Scan execution time (5 minutes)
- Remediation effort (45 minutes)

---

### 4. `generate_html_dashboard.py` - Interactive Dashboard Creator

Generates a professional, animated compliance dashboard with real-time visual indicators.

**Dashboard components:**

#### Circular Progress Indicator
```python
<svg width="200" height="200">
    <circle cx="100" cy="100" r="90" fill="none" stroke="#e2e8f0" stroke-width="20"/>
    <circle cx="100" cy="100" r="90" fill="none" stroke="#f56565" stroke-width="20"
            stroke-dasharray="565.48" stroke-dashoffset="565.48"
            transform="rotate(-90 100 100)"/>
</svg>
<div class="score-value">0%</div>
```

#### Severity Badge System
```css
.badge.critical { background: #f56565; }  /* Red */
.badge.high     { background: #ed8936; }  /* Orange */
.badge.medium   { background: #f6ad55; }  /* Yellow */
.badge.low      { background: #48bb78; }  /* Green */
```

#### Service Breakdown Display
```python
<div class="service-row">
    <div class="service-name">CloudTrail</div>
    <div class="severity-badges">
        <span class="badge high">17 HIGH</span>
    </div>
</div>

<div class="service-row">
    <div class="service-name">IAM</div>
    <div class="severity-badges">
        <span class="badge critical">2 CRITICAL</span>
        <span class="badge medium">5 MEDIUM</span>
        <span class="badge low">1 LOW</span>
    </div>
</div>
```

#### Critical Alert Animation
```css
@keyframes pulse {
    0% { opacity: 1; }
    50% { opacity: 0.5; }
    100% { opacity: 1; }
}

.critical-alert {
    animation: pulse 2s infinite;
}
```

**Output:** `compliance_dashboard.html` - A fully self-contained HTML dashboard

---

### 5. `parse_prowler_output.py` - Console Output Parser

Alternative parsing method for scenarios where JSON output is unavailable. Extracts structured data from Prowler's ASCII table output.

**Regex pattern matching:**
```python
# Extract failure statistics
failed_match = re.search(r'(\d+\.?\d*)%\s+\((\d+)\)\s+Failed', content)
if failed_match:
    results['failed_percentage'] = float(failed_match.group(1))
    results['failed_count'] = int(failed_match.group(2))

# Parse service breakdown table
service_pattern = r'│\s+aws\s+│\s+(\w+)\s+│\s+FAIL \((\d+)\)\s+│\s+(\d+)\s+│\s+(\d+)\s+│\s+(\d+)\s+│\s+(\d+)'
services = re.findall(service_pattern, content)

for service in services:
    service_name = service[0]
    fail_count = int(service[1])
    critical = int(service[2])
    high = int(service[3])
    # ... process severity counts
```

**Use case:** When scan output is redirected to a text file:
```bash
./run_scanner.sh ffiec 2>&1 | tee scan_output.txt
python3 scripts/parse_prowler_output.py scan_output.txt
```

---

### 6. `debug_ocsf.py` - JSON Structure Analyzer

Diagnostic utility for troubleshooting OCSF format parsing issues.

**Inspection capabilities:**
```python
def analyze_ocsf(filename):
    with open(filename, 'r') as f:
        for i, line in enumerate(f):
            if i >= 3:  # Examine first 3 lines
                break
            obj = json.loads(line)
            print(f"Line {i+1} structure:")
            print(f"  Keys: {list(obj.keys())}")
            print(f"  status_code: {obj.get('status_code')}")
            print(f"  severity_id: {obj.get('severity_id')}")
            
            if 'finding_info' in obj:
                finding = obj['finding_info']
                print(f"  finding_info.title: {finding.get('title')[:50]}")
```

**Statistical analysis:**
```python
# Count pass/fail across entire file
passed = sum(1 for obj in findings if obj.get('status_code') == 1)
failed = sum(1 for obj in findings if obj.get('status_code') == 2)

print(f"Total lines: {total_lines}")
print(f"Passed: {passed}")
print(f"Failed: {failed}")
```

**Usage:**
```bash
python3 scripts/debug_ocsf.py reports/ffiec_20251002_130435.ocsf.json
```

---

### 7. `view_report.sh` - Report Management Utility

Convenience script for listing and accessing generated compliance reports.

**Report discovery:**
```bash
# List HTML reports
if ls $REPORTS_DIR/*.html 1> /dev/null 2>&1; then
    echo "HTML Reports:"
    for file in $REPORTS_DIR/*.html; do
        echo "  • $(basename $file)"
    done
fi

# List Executive Summaries
if ls $REPORTS_DIR/executive_summary_*.md 1> /dev/null 2>&1; then
    echo "Executive Summaries:"
    for file in $REPORTS_DIR/executive_summary_*.md; do
        echo "  • $(basename $file)"
    done
fi
```

**Browser detection and launch:**
```bash
open_latest() {
    LATEST_HTML=$(ls -t $REPORTS_DIR/*.html 2>/dev/null | head -n1)
    
    if command -v xdg-open &> /dev/null; then
        xdg-open "$LATEST_HTML"
    elif command -v firefox &> /dev/null; then
        firefox "$LATEST_HTML"
    elif command -v google-chrome &> /dev/null; then
        google-chrome "$LATEST_HTML"
    fi
}
```

**Usage:**
```bash
./scripts/view_report.sh list    # List all reports
./scripts/view_report.sh open    # Open latest HTML in browser
```

---

## GitHub Actions Workflow

The CI/CD pipeline automates compliance scanning on GitHub's infrastructure.

**Workflow file:** `.github/workflows/compliance-scan.yml`

### Trigger Conditions

```yaml
on:
  schedule:
    - cron: '0 2 * * 1'  # Every Monday at 2 AM UTC
  push:
    branches: [ main ]    # On commits to main branch
  workflow_dispatch:      # Manual trigger via GitHub UI
```

### Execution Steps

**Step 1: Repository Checkout**
```yaml
- uses: actions/checkout@v3
```
Downloads the project repository to the GitHub runner.

**Step 2: AWS Credential Configuration**
```yaml
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v2
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-east-1
```
Authenticates with AWS using encrypted secrets stored in repository settings.

**Step 3: Prowler Installation**
```yaml
- name: Install Prowler
  run: |
    pip install prowler
    prowler --version
```

**Step 4: Compliance Scan Execution**
```yaml
- name: Run Banking Compliance Scan
  continue-on-error: true  # Don't fail workflow if scan finds issues
  run: |
    chmod +x scripts/banking_compliance_scanner.sh
    ./scripts/banking_compliance_scanner.sh pci-dss
```

**Step 5: Report Artifact Upload**
```yaml
- name: Upload Reports
  if: always()  # Upload even if previous steps failed
  uses: actions/upload-artifact@v4
  with:
    name: compliance-reports
    path: reports/
```

**Step 6: Result Verification**
```yaml
- name: Check Compliance Results
  if: always()
  run: |
    echo "📊 Compliance scan completed."
    if [ -f reports/compliance/*.csv ]; then
      echo "Reports generated successfully."
    fi
```

### Key Configuration Options

- `continue-on-error: true` - Ensures the workflow completes even when compliance failures are detected
- `if: always()` - Guarantees report upload regardless of scan outcomes
- `runs-on: ubuntu-latest` - Executes on GitHub's latest Ubuntu environment

### Required Secrets

Configured in repository settings (`Settings → Secrets and variables → Actions`):
- `AWS_ACCESS_KEY_ID` - IAM user access key with read-only permissions
- `AWS_SECRET_ACCESS_KEY` - Corresponding secret key

---

## Technology Stack

### Core Technologies

**Prowler 5.12.0**
- Cloud-native security scanner
- Executes 80+ AWS security checks
- Supports multiple compliance frameworks
- Outputs standardized OCSF format

**OCSF (Open Cybersecurity Schema Framework)**
- Vendor-neutral security event schema
- Structured JSON format for security findings
- Fields: `status_code`, `severity_id`, `finding_info`, `resources`

**Bash Scripting**
- Orchestration and automation
- Virtual environment management
- Tool validation and error handling

**Python 3**
- Data parsing and transformation
- Risk score calculations
- Multi-format report generation (JSON, Markdown, HTML)

**GitHub Actions**
- Continuous integration/deployment
- Scheduled security scanning
- Automated report artifact storage

### AWS Services Analyzed

- **IAM** - Identity and Access Management (users, roles, policies, MFA)
- **S3** - Storage security (encryption, public access blocks)
- **CloudTrail** - Audit logging (multi-region, log validation)
- **CloudWatch** - Monitoring and alerting (log groups, retention)
- **AWS Config** - Configuration compliance recording

---

## Project Outcomes

The scanner demonstrates measurable security improvements:

- **Initial state:** 0% compliance, 29 security failures
- **Post-remediation:** 61.29% compliance, 38 controls passing
- **Remediation time:** 45 minutes
- **Scan execution:** ~5 minutes per framework
- **Critical issues resolved:** 100% (2 critical findings eliminated)

**Key capabilities:**
- Automated weekly compliance monitoring
- Executive-ready reporting in multiple formats
- Banking regulation alignment (PCI-DSS, SOX, FFIEC)
- CI/CD integration for continuous security validation