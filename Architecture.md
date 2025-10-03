```mermaid
flowchart TB
    subgraph Manual["👤 Manual Execution"]
        CMD1["./run_scanner.sh ffiec"]
        CMD2["python3 scripts/generate_summary.py"]
        CMD3["python3 scripts/generate_before_after.py"]
    end
    
    subgraph AWS["☁️ AWS Account"]
        CREDS[("AWS Credentials<br/>~/.aws/credentials")]
        RESOURCES["AWS Resources<br/>IAM | S3 | CloudTrail<br/>CloudWatch | Config"]
    end
    
    subgraph Scanner["🔍 Prowler Scanner"]
        PROWLER["prowler aws<br/>--compliance ffiec_aws<br/>--output-formats json-ocsf html"]
    end
    
    subgraph RawOutput["📄 Raw Scan Output"]
        OCSF["reports/<br/>ffiec_TIMESTAMP.ocsf.json<br/>(NDJSON format)"]
        HTML1["reports/<br/>ffiec_TIMESTAMP.html"]
    end
    
    subgraph Processing["⚙️ Python Processing"]
        PARSER["generate_summary.py<br/>- parse_prowler_ocsf_json()<br/>- calculate_risk_score()<br/>- categorize_banking_findings()"]
    end
    
    subgraph FinalReports["📊 Executive Reports"]
        JSON["reports/<br/>executive_summary_TIMESTAMP.json"]
        MD["reports/<br/>executive_summary_TIMESTAMP.md"]
        DASH["reports/<br/>compliance_dashboard.html"]
        COMPARE["reports/<br/>before_after_comparison.html<br/>(Static - hardcoded values)"]
    end
    
    subgraph Automation["🤖 GitHub Actions"]
        TRIGGER["Triggers:<br/>- schedule: '0 2 * * 1'<br/>- push: main<br/>- workflow_dispatch"]
        WORKFLOW[".github/workflows/<br/>compliance-scan.yml"]
        ARTIFACTS["GitHub Artifacts<br/>(Downloadable reports)"]
    end
    
    CMD1 --> PROWLER
    CREDS -.->|Authentication| PROWLER
    PROWLER -->|Scans| RESOURCES
    PROWLER -->|Generates| OCSF
    PROWLER -->|Generates| HTML1
    
    OCSF -->|Reads| PARSER
    CMD2 --> PARSER
    PARSER -->|Writes| JSON
    PARSER -->|Writes| MD
    PARSER -->|Writes| DASH
    
    CMD3 -->|Creates| COMPARE
    
    TRIGGER -.->|Executes| WORKFLOW
    WORKFLOW -.->|Runs| PROWLER
    JSON -.->|Uploads| ARTIFACTS
    MD -.->|Uploads| ARTIFACTS
    DASH -.->|Uploads| ARTIFACTS
    HTML1 -.->|Uploads| ARTIFACTS
    
    style Manual fill:#fff3cd,stroke:#856404,stroke-width:3px,color:#000
    style AWS fill:#ff9999,stroke:#333,stroke-width:2px,color:#000
    style Scanner fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style RawOutput fill:#e6ccff,stroke:#333,stroke-width:2px,color:#000
    style Processing fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style FinalReports fill:#ffff99,stroke:#333,stroke-width:2px,color:#000
    style Automation fill:#d3d3d3,stroke:#333,stroke-width:2px,color:#000
```