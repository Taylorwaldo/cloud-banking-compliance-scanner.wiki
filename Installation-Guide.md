# Installation Guide

## Prerequisites

- Linux/macOS (or WSL on Windows)
- Python 3.8+
- AWS Account with CLI access
- Git

---

## Quick Setup

### 1. Clone Repository
```bash
git clone https://github.com/Taylorwaldo/cloud-banking-compliance-scanner.git
cd cloud-banking-compliance-scanner
```

### 2. Run Setup Script
```bash
chmod +x setup.sh
./setup.sh
```

This automatically:
- Creates Python virtual environment
- Installs Prowler and dependencies
- Makes scripts executable
- Verifies AWS connection

### 3. Configure AWS Credentials
```bash
aws configure
```

Enter your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-east-1`)
- Output format (leave default)

### 4. Verify Installation
```bash
source venv/bin/activate
prowler --version
aws sts get-caller-identity
```

---

## Run Your First Scan

```bash
./run_scanner.sh quick-test
```

Reports will be saved in `reports/` directory.

---

## Troubleshooting

**"Prowler not found"**
```bash
source venv/bin/activate
pip install prowler-cloud
```

**"AWS credentials not configured"**
```bash
aws configure
```

**"Permission denied"**
```bash
chmod +x setup.sh run_scanner.sh scripts/*.sh
```

---

## GitHub Actions Setup (Optional)

1. Go to repository Settings → Secrets and variables → Actions
2. Add secrets:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
3. Enable Actions in repository settings
4. Workflow runs automatically every Monday at 2 AM