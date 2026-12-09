# LogLens AI — Complete Hackathon Blueprint & Starter Guide

> **Hackathon:** WeMakeDevs Winter Hacks (Bharat Builds Tour × AWS Builder Center)  
> **Dates:** December 17–20, 2026 (Online, Solo Build)  
> **Format:** Serverless Cloud Web Application (Developer Tool + AI Agent)  
> **Total Out-of-Pocket Cost:** ₹0 (AWS Free Tier + AWS Student Credits + Open-Source Tools)

---

## 1. Project Overview: What Is LogLens AI?

**Project Title:** **LogLens AI — Event-Driven Cloud Log Compression & Root-Cause Debugger Agent**

### The Real-World Problem
When a production server, database, or cloud function crashes, it dumps hundreds or thousands of noisy, repetitive log lines (timestamps, IP addresses, request IDs, duplicate stack traces).
* Developers waste hours manually scrolling through logs to find the **actual root cause**.
* Sending raw logs straight to an LLM (like ChatGPT or Bedrock) is **slow, expensive, and hits token limits**, and usually returns a generic wall of text instead of an actionable diagnosis.

### What LogLens AI Does (In 5 Steps)
1. **Zero-Friction Input:** A developer pastes/uploads an error log—or clicks one of **3 built-in real-world incident presets** (e.g., *Java OutOfMemory Crash*, *DB Connection Pool Exhausted*, *API Gateway 502 Timeout Cascade*).
2. **Drain-Style Log Compression (AWS Lambda):** Before calling any AI model, your serverless backend runs a deterministic **Drain-inspired log templating parser** that strips variable noise (timestamps, IPs, IDs) and deduplicates repeating lines—**shrinking raw logs by 70–85%**.
3. **Root-Cause AI Agent (Amazon Bedrock):** The compressed log templates are sent to **Amazon Bedrock** with a structured JSON prompt to identify:
   * Incident Severity (`P1 Critical` to `P4 Low`)
   * Causal Chain (*Trigger Event → Cascading Effect → Root Cause*)
   * Exact Code / Configuration Fix
4. **Interactive Visual Diagnosis (AWS Amplify React UI):** Displays a live **Token & Cost Savings Metric Card**, an interactive **Causal Fault-Timeline Graph** (built with React Flow), and a copy-paste **Remediation Patch**.
5. **Cloud Persistence & Alerting:** Archives the raw log to **Amazon S3**, saves the structured incident report to **Amazon DynamoDB**, and—for `P1/P2` critical incidents—dispatches an instant alert email via **Amazon SNS**.

---

## 2. How LogLens AI Hits All 4 Hackathon-Winning Signals

| Winning Signal | How LogLens AI Delivers It |
| :--- | :--- |
| **1. AWS as the Engine, Not Just Hosting** | Uses **7 AWS services** working together in an event-driven serverless pipeline: **Amplify, API Gateway, Lambda, S3, Amazon Bedrock, DynamoDB, SNS** — secured with a **least-privilege IAM Role** (no hardcoded credentials). |
| **2. Zero-Friction Live Demo** | **No forced login wall.** Judges open your live Amplify HTTPS link, click a single preset button (*"Simulate Production Outage"*), and watch the entire AWS pipeline + interactive fault graph complete in **under 5 seconds**. |
| **3. Measurable Engineering Claim** | Live **Engineering Efficiency Banner** on every analysis showing real computed numbers: *Raw Lines vs. Unique Templates*, *Raw Tokens vs. Compressed Tokens*, **% LLM Cost Saved (70–85%)**, and *End-to-End Lambda Latency (ms)*. |
| **4. System Design Clarity** | Includes the Mermaid architecture diagram below directly in `README.md`, clean modular code (`frontend/` + `backend/`), and authentic daily Git commits from Dec 17 to Dec 20. |

---

## 3. System Architecture Diagram

You can copy this exact Mermaid diagram into your GitHub `README.md` later:

```mermaid
flowchart LR
    User["Developer / Judge Browser"] --> Amplify["AWS Amplify (React + React Flow UI)"]
    Amplify -->|"HTTPS POST /analyze"| APIGW["Amazon API Gateway (HTTP API)"]
    APIGW --> Lambda["AWS Lambda (Python 3.12: Drain Log Parser + RCA Orchestrator)"]

    Lambda -->|"1. Archive Raw Log"| S3["Amazon S3 (Log Bucket)"]
    Lambda -->|"2. Send Compressed Templates"| Bedrock["Amazon Bedrock (Amazon Nova Lite)"]
    Bedrock -->|"Structured RCA JSON"| Lambda
    Lambda -->|"3. Save Incident Report"| DDB["Amazon DynamoDB (Incidents Table)"]
    Lambda -->|"4. If Severity is P1/P2"| SNS["Amazon SNS (Email Incident Alert)"]
    Lambda -->|"5. JSON Response + Token Metrics"| Amplify
```

---

## 4. Complete 100% Free Resources & Tech Stack

### A. AWS Services (Free Tier + Student Credits)
| AWS Service | Role in LogLens AI | Cost on Free Tier / Student Credits |
| :--- | :--- | :--- |
| **AWS Amplify** | Hosts your React frontend with live HTTPS URL | **\$0** (Free Tier: 1,000 build mins/mo) |
| **Amazon API Gateway** | Exposes `/analyze` and `/incidents` REST endpoints | **\$0** (Free Tier: 1M calls/mo) |
| **AWS Lambda** | Runs Python Drain parser + Bedrock orchestrator | **\$0** (Always Free: 1M requests/mo) |
| **Amazon S3** | Stores uploaded raw log files | **\$0** (Free Tier: 5 GB) |
| **Amazon DynamoDB** | Stores incident history, severity & token metrics | **\$0** (Always Free: 25 GB) |
| **Amazon SNS** | Sends P1/P2 critical outage email alerts | **\$0** (Always Free: 1,000 emails/mo) |
| **Amazon Bedrock** | Runs **Amazon Nova Lite** (or Claude Haiku) for RCA | **~₹0 out of pocket** (covered by Student Credits; < \$1–\$2 total for the whole hackathon) |

> [!TIP]
> **Backup Free LLM Option:** If you ever hit a Bedrock region/access snag, you can call the **Google Gemini API Free Tier** or **Groq Free Tier** directly from AWS Lambda as a fallback—still keeping all 6 other AWS services active!

### B. Free Open-Source Libraries & Dev Tools
* **Frontend:** React + Vite, JavaScript (or TypeScript), Tailwind CSS, **React Flow** (causal fault graph), **Lucide React** (icons)
* **Backend:** Python 3.12 + `boto3` (AWS SDK — pre-installed inside AWS Lambda!) + standard regex/Drain-style parser (zero heavy dependencies!)
* **Version Control & Docs:** Git + GitHub (public repo), Excalidraw / Mermaid (diagrams)
* **Demo Video:** OBS Studio (100% free, no watermark)
* **Free Learning:** AWS Builder Center Workshops (`https://builder.aws.com/`) & your free **AWS Skill Builder Premium** (unlocked via SheerID!)

---

## 5. Step-by-Step Installation Guide (Windows)

Install these tools **now (before Dec 17)** so your laptop is 100% ready.

### Step 1: Install Core Software
1. **Visual Studio Code:** Download from [code.visualstudio.com](https://code.visualstudio.com/)
2. **Node.js (LTS version):** Download from [nodejs.org](https://nodejs.org/) *(needed for React, Vite, and Tailwind)*
3. **Python 3.12:** Download from [python.org/downloads](https://www.python.org/downloads/)
   * **Important:** On the first installer screen, check the box **"Add python.exe to PATH"**.
4. **Git:** Download from [git-scm.com/download/win](https://git-scm.com/download/win)
5. **AWS CLI v2:** Download the Windows MSI installer from [aws.amazon.com/cli](https://aws.amazon.com/cli/)
6. **OBS Studio** *(for recording your 2-min demo video)*: Download from [obsproject.com](https://obsproject.com/)

### Step 2: Verify Installations in PowerShell
Open **PowerShell** and run each command one by one to verify everything installed cleanly:

```powershell
node -v
npm -v
python --version
git --version
aws --version
```
If all 5 print version numbers, your local environment is ready!

---

## 6. AWS Console Setup Checklist (Do This Before Dec 17)

> [!IMPORTANT]
> **Choose ONE AWS Region and stick to it for every service.**  
> Recommendation: **`us-east-1` (N. Virginia)** — it has the fastest, widest availability for **Amazon Bedrock** models (like Amazon Nova Lite) and full Free Tier support.

1. **Set a \$1 Billing Budget Alert (Safety First):**
   * Open **AWS Console → Billing and Cost Management → Budgets → Create budget**.
   * Choose **Zero spend budget** (or Monthly cost budget = `\$1.00`) and enter your email.
2. **Verify Amazon Bedrock Access:**
   * Switch region to **`us-east-1`**.
   * Open **Amazon Bedrock → Model catalog / Playgrounds (Chat)**.
   * Test **Amazon Nova Lite** (or **Amazon Nova Micro**) in the playground to confirm your account can invoke it cleanly.
3. **Create Your S3 Bucket:**
   * Open **Amazon S3 → Create bucket**.
   * Name: `loglens-raw-logs-<your-name>` (must be globally unique). Keep "Block all public access" **ON**.
4. **Create Your DynamoDB Table:**
   * Open **Amazon DynamoDB → Create table**.
   * Table name: `LogLensIncidents` | Partition key: `incidentId` (String).
   * Keep Capacity mode on **On-demand** (or Free Tier provisioned).
5. **Create Your SNS Topic (for Email Alerts):**
   * Open **Amazon SNS → Topics → Create topic** (Standard).
   * Name: `LogLensCriticalAlerts`.
   * Create a **Subscription** → Protocol: **Email** → Endpoint: your email → **Open your inbox and click "Confirm subscription"**.
6. **Create a Least-Privilege IAM Role for Lambda:**
   * Open **IAM → Roles → Create role → AWS Service → Lambda**.
   * Attach/create an inline policy granting *only* what LogLens needs:
     * `logs:*` (CloudWatch Logs basic execution)
     * `s3:PutObject` on your `loglens-raw-logs-*` bucket
     * `dynamodb:PutItem` and `dynamodb:Scan` on `LogLensIncidents`
     * `sns:Publish` on `LogLensCriticalAlerts`
     * `bedrock:InvokeModel` on your chosen Nova model

---

## 7. Your 9-Day Prep Plan (Dec 8–16) — Rule-Compliant!

> [!WARNING]
> **Winter Hacks Rule Reminder:** Do **not** write your actual LogLens AI repository code before December 17. Use these 9 days to install tools, learn AWS services, and practice small throwaway sandbox tests.

* **Days 1–2 (Dec 8–9): Installations & AWS Safety**
  * Install VS Code, Node, Python, Git, AWS CLI, OBS Studio.
  * Complete the AWS Console Setup Checklist above (Budget alert, Bedrock test, S3, DynamoDB, SNS).
* **Days 3–5 (Dec 10–12): Mini Sandbox Practice (Throwaway Tests)**
  * Create a dummy Python **AWS Lambda** function + **API Gateway** HTTP endpoint that returns `{"status": "ok"}`.
  * Practice calling **Amazon Bedrock (Nova Lite)** from a small test Lambda using `boto3.client("bedrock-runtime")` and getting JSON back.
  * Practice deploying a blank Vite+React app to **AWS Amplify** from a test GitHub repo so you know how Amplify builds work.
* **Days 6–7 (Dec 13–14): Learn the Core Algorithm & UI Library**
  * Read how **Drain log parsing** works (fixed-depth prefix tree / regex masking of timestamps, IPs, hex IDs, numbers into `<*>` wildcards).
  * Browse the **React Flow** quickstart docs (`reactflow.dev`) to see how nodes and edges render a horizontal flow graph.
* **Days 8–9 (Dec 15–16): Design & Planning**
  * Sketch your UI wireframe on paper/Excalidraw (Left: Log Input + 3 Sample Presets | Top: Token Savings & Latency Metrics | Right: Causal Fault-Timeline Graph + Root Cause + Code Fix | Bottom: Incident History Table).
  * Draft 3 realistic sample incident log snippets (Java OOM, DB Pool Exhausted, 502 Gateway Cascade) as plain text notes.

---

## 8. 4-Day Hackathon Execution Plan (Dec 17–20)

* **Day 1 (Dec 17) — Repo & Serverless Backend Core:**
  * Initialize fresh public GitHub repo `loglens-ai`.
  * Build the Python **Drain-style log compressor** in Lambda (mask variables → group templates → compute `raw_lines`, `unique_templates`, `raw_tokens_est`, `compressed_tokens_est`, `savings_percent`).
  * Wire Lambda to **S3** (save raw log) and **DynamoDB** (save + list incidents).
* **Day 2 (Dec 18) — AI RCA Agent & Alerting:**
  * Connect Lambda to **Amazon Bedrock (Nova Lite)** with a strict JSON schema prompt returning `severity`, `summary`, `root_cause`, `causal_chain` (array of nodes/edges), and `recommended_fix`.
  * Trigger **Amazon SNS** email when severity is `P1` or `P2`.
  * Expose `POST /analyze` and `GET /incidents` via **API Gateway** (enable CORS!).
* **Day 3 (Dec 19) — Frontend UI & Live AWS Deployment:**
  * Build the React + Tailwind dark-mode dashboard:
    * Log input textarea + file upload + **3 one-click sample outage buttons**.
    * **Engineering Metrics Strip** (Token Reduction %, Raw vs. Compressed Lines, Latency ms).
    * **React Flow Causal Fault-Timeline Graph** (color-coded Trigger → Cascade → Root Cause).
    * Copy-paste Fix Card + DynamoDB Incident History panel.
  * Deploy frontend to **AWS Amplify** and test end-to-end on the live URL.
* **Day 4 (Dec 20) — Polish, Documentation & Submission:**
  * Write a crisp `README.md` with the Mermaid architecture diagram, screenshots, live URL, measurable token-savings benchmarks, and AI-tool disclosure (required by rules).
  * Record a tight **2-minute demo video** in OBS Studio (0:00–0:20 Problem → 0:20–1:15 Live 1-click demo showing Token Savings + Fault Graph + SNS email → 1:15–1:45 AWS Architecture → 1:45–2:00 Wrap-up).
  * **Publish** your project on **AWS Builder Center** before the deadline (do not leave it as a draft!).

---

## 9. Target GitHub Repository Structure (Create on Dec 17)

```text
loglens-ai/
├── README.md                  # Architecture diagram, live URL, metrics, setup guide
├── frontend/                  # React + Vite + Tailwind + React Flow (deployed to AWS Amplify)
│   ├── src/
│   │   ├── components/
│   │   │   ├── LogInputPanel.jsx
│   │   │   ├── MetricsStrip.jsx
│   │   │   ├── CausalGraph.jsx
│   │   │   ├── FixCard.jsx
│   │   │   └── IncidentHistory.jsx
│   │   ├── data/sampleLogs.js # 3 one-click realistic outage logs
│   │   └── App.jsx
│   └── package.json
└── backend/                   # AWS Lambda (Python 3.12)
    ├── lambda_function.py     # API Gateway router (/analyze, /incidents)
    ├── drain_parser.py        # Log templating & token-savings calculator
    └── bedrock_agent.py       # Amazon Bedrock RCA prompt & JSON parser
```
