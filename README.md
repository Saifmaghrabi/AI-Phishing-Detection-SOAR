# AI-Powered Phishing Detection SOAR

This project is an n8n workflow for investigating suspicious emails and reducing the amount of manual work required during phishing triage.

The workflow collects an email from Gmail, extracts the sender information and available indicators, checks those indicators against several threat-intelligence services, and sends the combined findings to Groq for an assisted verdict. Confirmed phishing cases are sent to Telegram and stored in PostgreSQL, while non-phishing results are recorded in Google Sheets.

## Workflow

```text
Gmail message
    |
    v
Extract sender, domain and source IP
    |
    +--> VirusTotal
    +--> AbuseIPDB
    +--> URLScan.io
    |
    v
Groq / LLaMA 3.3 70B analysis
    |
    +--> Phishing: Telegram alert + PostgreSQL record
    |
    +--> Not phishing: Google Sheets record
```

## Tools used

- n8n
- Gmail OAuth2
- VirusTotal API
- AbuseIPDB API
- URLScan.io API
- Groq API with LLaMA 3.3 70B
- Telegram Bot API
- PostgreSQL
- Google Sheets
- Docker

## Repository contents

```text
AI-Phishing-Detection-SOAR/
├── README.md
└── workflow/
    └── Phishing_mail.json
```

## Importing the workflow

1. Open n8n.
2. Create a new workflow.
3. Choose **Import from File**.
4. Select `workflow/Phishing_mail.json`.
5. Reconnect the credentials used by each service.
6. Replace any placeholder values before running the workflow.

## Required configuration

The exported workflow does not contain live secrets. The following credentials must be added inside n8n:

- Gmail OAuth2
- VirusTotal API key
- AbuseIPDB API key
- URLScan.io API key
- Groq API key
- Telegram bot credentials and chat ID
- PostgreSQL credentials
- Google Sheets credentials

## Notes

The current export starts with a manual trigger, which made it easier to test individual messages during development. It can be replaced with a Gmail trigger or a scheduled trigger for continuous monitoring.

The workflow is intended as a security automation project and should be tested in a controlled environment before using it with production email accounts.

## Author

Seif Ahmed Maghrabi
