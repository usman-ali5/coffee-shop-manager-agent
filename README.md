# ☕ Coffee Shop Manager Agent

A personal AI business analyst that helps a coffee shop manager prepare for high-traffic events by analyzing historical sales data, writing and running its own analysis code, and updating a shared TODO list — only after explicit human approval. Built as part of **Google Cloud's Gen AI Academy (APAC Edition)** — Track 3: *Automate Daily Operations with a Productivity Agent*.

## 🚀 Live Demo

> Note: this was deployed as part of a time-boxed lab and may no longer be live. Clone the repo to run it yourself, or see the screenshot below.

## 🧠 How It Works

**Scenario:** You manage a coffee shop in a college town preparing for graduation weekend. The agent cross-references last year's Point-of-Sale (POS) data with this year's ceremony schedule to predict demand spikes and staffing bottlenecks — then proposes actions and waits for your sign-off before touching anything.

**Architecture:**

Manager (Chat UI) -> WebSocket -> FastAPI Server -> ADK LlmAgent (Gemini)
|
------------------------------------------
| |
Cloud Run Sandbox Google Sheets API
(writes & runs Python analysis) (reads POS data, writes TODOs)


1. Manager pastes this year's event schedule into the chat
2. The agent reads last year's POS data from a Google Sheet
3. It writes a Python script on the fly and runs it inside a secure **Cloud Run sandbox** to correlate last year's sales spikes with ceremony timings
4. It diagnoses whether predicted bottlenecks are a *staffing* problem or a *fulfillment* problem
5. It presents findings and recommendations, then explicitly asks: *"Would you like me to add these tasks to your TODO list?"*
6. **Only after the manager replies "Yes"** does it write anything to the spreadsheet — a human-in-the-loop safety pattern

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| AI Model | Google Gemini (via Vertex AI) |
| Agent Framework | Google Agent Development Kit (ADK) |
| Code Execution | Cloud Run Sandbox (secure, isolated code execution) |
| Data Storage | Google Sheets (via Google Sheets API) |
| Backend | FastAPI + WebSockets |
| Hosting | Google Cloud Run |
| Language | Python 3.11 |

## ✨ Features

- Correlates historical sales data with a new event schedule to predict demand spikes
- Writes and executes its own Python analysis code securely in a Cloud Run sandbox
- Diagnoses root causes (cashier bottleneck vs. barista/fulfillment bottleneck), not just symptoms
- **Human-in-the-loop by design** — never modifies real data without explicit approval
- Live, real-time chat interface via WebSockets
- Automatically creates a new spreadsheet tab and logs approved action items with categories and dates

## 📁 Project Structure

coffee-mgr-agent/
main.py (FastAPI server, ADK agent, Sheets tools, sandbox tool, embedded chat UI)
Dockerfile (Container build instructions)
requirements.txt (Python dependencies: fastapi, uvicorn, google-adk, google-api-python-client)


## 🏃 Running It Yourself

1. Clone this repo and `cd` into the folder
2. Create a Google Sheet with historical POS data (Day, Time, product columns, Cashiers_Working, Wait_Time_Minutes)
3. Share the sheet with a dedicated service account (Editor access)
4. Set up a Google Cloud project with Cloud Run, Sheets, and Vertex AI APIs enabled
5. Deploy:

```bash
gcloud beta run deploy coffee-mgr-agent \
    --source=. --region=us-central1 \
    --sandbox-launcher --max-instances=1 --session-affinity \
    --allow-unauthenticated --no-cpu-throttling \
    --set-env-vars GOOGLE_GENAI_USE_VERTEXAI=1,GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID,GOOGLE_CLOUD_LOCATION=global,SPREADSHEET_ID=YOUR_SHEET_ID \
    --service-account YOUR_SERVICE_ACCOUNT
```

## 📚 What I Learned

Built this while completing Google Cloud's Gen AI Academy program. Key concepts covered: secure sandboxed code execution for AI agents, the human-in-the-loop safety pattern for agents that can take real-world actions, real-time WebSocket communication, and integrating AI agents with external productivity tools (Google Sheets) via service account permissions.

---
*Part of Google Cloud Gen AI Academy — APAC Edition, Cohort 3*
