# Compliance Scoring System

## Overview

The scanner uses two different grading approaches depending on the audience and purpose.

---

## Automated Reports (generate_summary.py)

**Used for:** Production compliance monitoring, automated scans, regulatory documentation

**Grading Scale:**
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