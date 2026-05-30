# AI Health Symptom Tracker

An automated symptom tracker and urgency classification system built with **n8n**, **OpenAI GPT-4**, **Telegram**, and **Google Sheets**.

This project provides an automated backend pipeline to process incoming health symptoms submitted via webhooks, analyze their urgency using AI, send real-time alerts to a Telegram chat, and store records for trend analytics.

---

## 🛠️ Tech Stack & Integration

| Tool | Role |
|---|---|
| **n8n** | Workflow orchestration & webhook listener |
| **OpenAI GPT-4** | Natural Language Processing (NLP) & Urgency classification |
| **Telegram Bot** | Real-time notifications and alerts |
| **Google Sheets** | Database logging & historical record storage |

---

## 🏗️ System Architecture

```
[ User Form ] ---> ( n8n Webhook ) ---> ( OpenAI GPT-4 Urgency Analysis )
                                                  |
                                                  +---> [ Telegram Notification ]
                                                  +---> [ Google Sheets Logger ]
```

1. **Data Collection:** A webhook receives user-submitted symptoms (e.g., via a frontend form).
2. **AI Classification:** OpenAI's GPT-4 analyzes the symptoms and categorizes the urgency level:
   - **Low Urgency** (e.g., mild cold, dry skin)
   - **Medium Urgency** (e.g., persistent moderate fever, sprained ankle)
   - **High Urgency** (e.g., chest pain, difficulty breathing)
3. **Alerts & Logging:**
   - Real-time notification is pushed to a Telegram Bot channel.
   - The symptom logs and urgency metrics are saved in Google Sheets.

---

## 📂 Repository Contents

* `n8n_AI_Health_Symptom_Tracker.json`: The raw n8n workflow JSON ready for import.
* `AI_Health_Symptom_Tracker.md`: Detailed system documentation and course outcomes.

---

## 🚀 Setup Instructions

### 1. Import the n8n Workflow
1. Open your n8n instance.
2. Create a new workflow.
3. Click on the top-right menu (three dots) and select **Import from File**.
4. Choose the `n8n_AI_Health_Symptom_Tracker.json` file from this repository.

### 2. Configure Node Credentials
Ensure the following credentials and parameters are configured in your n8n workflow nodes:
- **OpenAI Node:** Add your OpenAI API Key.
- **Telegram Node:** Add your Telegram Bot Token and set `YOUR_TELEGRAM_CHAT_ID`.
- **Google Sheets Node:** Connect your Google account and set `YOUR_GOOGLE_SHEET_ID`.

---

## ⚠️ Ethical Considerations

* This system does **NOT** provide medical diagnosis.
* It is designed solely for informational, administrative, and research workflow automation.
* Real-world implementations must secure sensitive user data in compliance with relevant privacy regulations (such as HIPAA or GDPR).
