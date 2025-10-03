# Compliance Frameworks

This scanner evaluates AWS environments against banking and financial industry regulations.

> [!TIP]
> **To see available frameworks:**
> ```bash
> prowler aws --list-compliance
> ```

## Supported Frameworks

### FFIEC (Federal Financial Institutions Examination Council)
**Purpose:** Guidelines for financial institutions' information security programs

**Key Requirements:**
- Multi-factor authentication for privileged access
- Comprehensive audit logging and monitoring
- Data encryption at rest and in transit
- Regular security assessments and vulnerability management

**AWS Services Checked:** IAM, CloudTrail, CloudWatch, AWS Config, KMS

---

### PCI-DSS 3.2.1 (Payment Card Industry Data Security Standard)
**Purpose:** Protects cardholder data and payment processing systems

**Key Requirements:**
- Strong access control measures
- Encrypted storage of sensitive authentication data
- Network segmentation and firewall controls
- Regular security testing and monitoring

**AWS Services Checked:** IAM, S3, RDS, VPC, Security Groups, CloudTrail

---

### SOX / SOC2 (Sarbanes-Oxley Act)
**Purpose:** Financial reporting integrity and internal controls

**Key Requirements:**
- Audit trail for all configuration changes
- Separation of duties and least privilege access
- Backup and disaster recovery procedures
- Change management controls

**AWS Services Checked:** CloudTrail, AWS Config, IAM, S3, EBS encryption

---

### CIS 2.0 (Center for Internet Security Benchmarks)
**Purpose:** Industry-accepted security configuration best practices

**Key Requirements:**
- Secure account and IAM configurations
- Storage and logging protections
- Monitoring and alerting mechanisms
- Network access controls

**AWS Services Checked:** IAM, S3, CloudTrail, VPC, KMS, GuardDuty

---

## Compliance Scoring

The scanner calculates compliance as:
```
Compliance Score = (Passed Checks / Total Checks) × 100%
```

**Grading Scale:**
- **A+ (95-100%)** - Exceeds Banking Standards
- **A (90-94%)** - Meets Banking Standards
- **B (80-89%)** - Acceptable with Improvements Needed
- **C (70-79%)** - Significant Gaps - Regulatory Risk
- **F (<70%)** - Critical - Immediate Action Required

---

## Framework Selection

**Quick Test:** `./run_scanner.sh quick-test`
- Limited checks (IAM root MFA, S3 public access)
- Fast execution (~1 minute)
- Good for smoke testing

**Single Framework:** `./run_scanner.sh ffiec`
- Targeted compliance assessment
- ~5 minutes execution
- Framework-specific reporting

**Comprehensive:** `./run_scanner.sh all-banking`
- All banking frameworks (PCI-DSS, SOX, FFIEC)
- ~15 minutes execution
- Complete compliance picture