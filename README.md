# ⚡ Sparky (AI Life Architect) — Autonomous AI Daily Coach & Productivity System

![Buildathon](https://img.shields.io/badge/Built_for-OpenAI_%C3%97_NxtWave_Buildathon-10A37F?style=flat-square&logo=openai)
![n8n](https://img.shields.io/badge/Orchestration-n8n_Workflows-EA4B71?style=flat-square&logo=n8n)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI_GPT--4o-412991?style=flat-square&logo=openai)
![Notion](https://img.shields.io/badge/Workspace-Notion_REST_API-000000?style=flat-square&logo=notion)

**Sparky (AI Life Architect)** is an automated, event-driven AI Life Coach and daily planning engine built with **n8n**, **OpenAI (GPT-4o)**, and **Notion** for the **OpenAI × NxtWave Buildathon**. Instead of requiring manual daily journaling or static to-do templates, the system captures user goals and schedules during onboarding and automatically generates structured, personalized daily action plans directly inside a shared **Notion** database.

---

## 1. Problem Statement & Core Solution

### The Problem
- **Planning Fatigue:** Busy students and builders spend too much time organizing daily schedules manually, causing productivity tools to be abandoned within days.
- **Generic AI Advice:** Standard chat prompts produce unstructured text walls that never sync into the user's actual workspace or task tracker.

### How Sparky Solves It
1. **Automated User Onboarding (`User Registration.json`):** Captures user profile preferences, focus areas, and daily constraints via a webhook/form pipeline and registers them cleanly for recurring coaching.
2. **Scheduled AI Plan Synthesis (`AI Daily Coach.json`):** Runs an automated daily orchestration pipeline that feeds user context into **OpenAI** to generate prioritized time-blocks, habits, and focus tasks—syncing them straight to a **Notion Database** via the Notion REST API.

---

## 2. End-to-End System Architecture

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                   SPARKY — AUTOMATED AI COACHING PIPELINE                  │
└────────────────────────────────────────────────────────────────────────────┘

WORKFLOW 1: USER ONBOARDING (User Registration.json)
  [Onboarding Form / Webhook Trigger]
        │  Captures User Profile, Goals, Wake/Sleep Window & Focus Priorities
        ▼
  [Data Validation & Formatting Node]
        ▼
  [User Profile Store / Notion Directory]
        └──► Registers Active User for Daily Coaching Runs

WORKFLOW 2: DAILY PLAN GENERATION & SYNC (AI Daily Coach.json)
  [Scheduled Cron Trigger / Daily Execution]
        │  Fetches Active User Goals & Context
        ▼
  [OpenAI LLM Node (GPT-4o)]
        │  Generates Structured JSON Plan:
        │  • Top 3 Daily Priorities   • Time-Blocked Schedule   • Habit Reminders
        ▼
  [Notion REST API Integration]
        └──► Creates / Updates Personalized Daily Plan Page in Shared Notion DB
```

---

## 3. Workflow Breakdown

| Workflow File | Trigger Type | Core Function |
| :--- | :--- | :--- |
| **`User Registration.json`** | Webhook / Form Event | Ingests new user onboarding inputs (goals, routines, preferences), validates fields, and stores user records for daily scheduling. |
| **`AI Daily Coach.json`** | Schedule / Cron Trigger | Retrieves user context, prompts **OpenAI** for a tailored daily execution plan, parses structured output, and pushes tasks into **Notion**. |

---

## 4. Repository Structure

```text
AI-Life-Architect-Project/
├── AI Daily Coach.json        # Scheduled LLM planning & Notion database sync workflow
├── User Registration.json     # User onboarding webhook & profile persistence workflow
└── README.md                  # System architecture & setup documentation
```

---

## 5. Quick Setup Guide (n8n Self-Hosted / Cloud)

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/RohanNimje/AI-Life-Architect-Project.git](https://github.com/RohanNimje/AI-Life-Architect-Project.git)
   ```
2. **Import Workflows into n8n:**
   - Launch your n8n workspace (`npx n8n` or n8n Cloud).
   - Go to **Workflows → Import from File** and import both `User Registration.json` and `AI Daily Coach.json`.
3. **Configure Credentials:**
   - **OpenAI API Key:** Connect your OpenAI credentials in the LLM node (`AI Daily Coach.json`).
   - **Notion Integration Token:** Create an internal integration in Notion, share your target task database with it, and add the token + Database ID in n8n.
4. **Activate Both Workflows:**
   - Enable `User Registration.json` to accept new sign-ups and activate `AI Daily Coach.json` to automate daily Notion plan delivery.

---

## 6. Author & Context

- **Built by:** Rohan Nimje
- **Event:** OpenAI × NxtWave Buildathon
- **Core Stack:** n8n Workflow Automation, OpenAI API (GPT-4o), Notion REST API, Webhooks & JSON Schema Prompting
