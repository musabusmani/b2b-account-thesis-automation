# B2B Account Thesis & Buying-Group Automation

An automated GTM, RevOps, and Account Strategy pipeline built with **n8n**, **Google Apps Script**, **Jina Reader**, and **Gemini API**. Given a list of target financial institutions in Google Sheets, the workflow extracts live website signals, evaluates operational and regulatory triggers, maps multi-departmental buying groups, and writes structured account playbooks back into the tracker.

![n8n Workflow Overview](screenshots/n8n-workflow.png)

## Architecture & Data Flow
1. **Incremental Account Queue (`GET` Webhook):** Reads target rows (`company`, `website`, `region`) from Google Sheets via a lightweight Google Apps Script REST bridge, automatically skipping rows where `initiative_score` is already populated.
2. **Live Signal Extraction (`Jina Reader`):** Fetches and normalizes live homepage and product copy into clean text for downstream synthesis.
3. **Enterprise Strategist Synthesis (`Code` + `Gemini API`):** Scores initiative urgency (`0–100`) and generates a structured JSON dossier covering:
   - **Why You / Why Now:** Scale, multi-jurisdictional regulatory exposure (BaFin, EBA, ACPR, FCA, DORA), and growth triggers.
   - **Solution Thesis:** Operational bottlenecks tied to automated risk, credit underwriting, and KYB/KYC/AML decision orchestration.
   - **Buying-Group Map:** Tailored hooks across Business, Risk/Compliance, Tech/Data, and Procurement stakeholders.
   - **Pod Execution Plan & Outreach Pack:** Multi-threaded sequence plus personalized LinkedIn DM and cold email copy.
4. **Tracker Sync (`POST` Webhook):** Writes structured dossiers back into the matching company row in Google Sheets.

![Populated Account Tracker](screenshots/sheets-output.png)

## Repository Contents
- `workflow.json` — Importable n8n workflow definition (API keys and webhook URLs redacted).
- `apps-script-bridge.js` — Google Apps Script `doGet`/`doPost` web app connector for Google Sheets.
- `b2b_account_strategy_sample.xlsx` — Sample exported tracker showing generated dossiers across European fintechs (Solaris, Qonto, Trade Republic, N26, Raisin, Clark, Iwoca, Mollie, Scalable Capital).
- `screenshots/` — Visual overview of the n8n execution graph and spreadsheet output.

## Quick Setup
1. Create a Google Sheet with tab `Sheet1` and headers: `company`, `website`, `region`, `initiative_score`, `why_you_why_now`, `solution_thesis`, `buying_group`, `pod_plan`, `outreach_pack`.
2. Open **Extensions → Apps Script**, paste `apps-script-bridge.js`, and deploy as a **Web App** (`Execute as: Me`, `Who has access: Anyone`).
3. Import `workflow.json` into `n8n`, insert your Apps Script `/exec` URL into the `GET` and `POST` HTTP Request nodes, add your Gemini API key to `4. Gemini Account Strategist`, and click **Execute workflow**.
