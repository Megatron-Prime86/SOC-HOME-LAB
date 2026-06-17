🛡️ SOC Home Lab
Blue Team Detection & Response Environment
A fully functional Security Operations Center (SOC) home lab built on WSL 2 (Ubuntu) to simulate real-world Tier 1 analyst workflows.
This project demonstrates hands-on experience in log ingestion, network monitoring, intrusion detection, automated response, and AI-assisted alert triage, using industry-standard tools.

🏗️ Architecture
Plain Text┌─────────────────────────────────────────────────────────┐│                    SOC HOME LAB                         ││                  WSL 2 — Ubuntu                         ││                                                         ││  ┌─────────────┐     ┌─────────────┐                   ││  │   Suricata  │     │    Zeek     │  ← Network Layer  ││  │    (IDS)    │     │  (Traffic   │                   ││  └──────┬──────┘     │  Analysis)  │                   ││         │            └──────┬──────┘                   ││         ▼                   ▼                          ││  ┌─────────────────────────────────┐                   ││  │         Rsyslog + Filebeat      │  ← Log Shipping   ││  └──────────────┬──────────────────┘                   ││                 ▼                                     ││  ┌─────────────────────────────────┐                   ││  │     Elasticsearch + Kibana      │  ← SIEM Layer     ││  └──────────────┬──────────────────┘                   ││                 ▼                                     ││  ┌─────────────────────────────────┐                   ││  │ AI Triage (Python + Claude API) │  ← Analysis       ││  │ → MITRE ATT&CK Mapping          │                   ││  └─────────────────────────────────┘                   ││                                                         ││  ┌─────────────┐                                        ││  │  Fail2ban   │  ← Automated Response                  ││  └─────────────┘                                        │└─────────────────────────────────────────────────────────┘Show more lines

🧰 Tech Stack

SIEM: Elasticsearch, Kibana
Log Collection: Filebeat, Rsyslog
Detection: Suricata (IDS), Zeek (Network Analysis)
Response: Fail2ban
Analysis: Python + Anthropic Claude API


🔍 Features
📥 Log Ingestion & Correlation

Centralized log pipeline using Rsyslog + Filebeat
Ingests:

System logs (auth.log)
Suricata EVE JSON logs


Real-time analysis in Kibana dashboards


🚨 Intrusion Detection — Suricata

Signature-based detection engine
Detects:

Port scanning
Brute-force attempts
Known malicious traffic


Outputs structured logs for SIEM ingestion


🌐 Network Traffic Analysis — Zeek

Behavioral and protocol-level visibility
Generates:

conn.log (connections)
dns.log (DNS queries)
http.log (web traffic)


Complements IDS with context-rich telemetry


🔒 Automated Response — Fail2ban

Monitors authentication logs
Detects repeated SSH login failures
Automatically blocks attacker IPs
Mapped to:

MITRE ATT&CK T1110 — Brute Force




🤖 AI-Assisted Alert Triage

Python-based integration with Claude API
Automates:

Alert severity classification
MITRE ATT&CK mapping


Simulates SOC decision-support tooling


🗂️ Project Structure
Shellsoc-home-lab/├── README.md├── logs/                 # Sample logs for analysis├── pcaps/                # Packet captures for Zeek/Wireshark├── scripts/│   └── ai_triage.py      # AI triage script├── rules/                # Custom Suricata rules├── reports/              # Incident reports└── projects/    └── project1-log-analysis/Show more lines

📁 Projects
🧪 Project 1 — Log Analysis (Windows & Linux)
Status: In Progress
SOC investigation focused on authentication-based attacks:

T1078 — Valid Accounts
T1110 — Brute Force
T1136 — Create Account

Scope:

Log analysis & correlation
Detection of suspicious login behavior
Incident documentation


🗺️ MITRE ATT&CK Coverage






























TechniqueIDDetection MethodBrute ForceT1110auth.log + Fail2ban + SuricataValid AccountsT1078Filebeat → Elasticsearch → KibanaCreate AccountT1136Log analysisNetwork Service ScanningT1046Suricata + Zeek

👥 Lab Roles

soc-analyst → Log monitoring, investigation, triage
lab-attacker → Simulated threat actor
soc-admin → Tool configuration & tuning


🔗 Related Projects

PhishTrace-Intelligence — Phishing threat intelligence platform


⭐ Why This Project Stands Out

End-to-end SOC pipeline (Detection → Analysis → Response)
Uses real enterprise security tools
Demonstrates hands-on blue team skills
Integrates AI into SOC workflows
Practical MITRE ATT&CK mapping
