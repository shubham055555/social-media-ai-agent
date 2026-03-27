# 🚀 Social Media AI Agent (n8n Workflow)

This project is an AI-powered automation system that generates and manages social media content using n8n.

## 🔥 Features
- 📊 Google Sheets trigger for content input
- 🤖 AI-generated captions using LLM (Ollama)
- 🖼️ Auto image generation via API
- ☁️ Upload images to Google Drive
- 💬 Slack approval workflow
- ✅ Auto publish after approval
- 🔄 Status update in Google Sheets

## 🧠 Workflow Overview
1. User enters topic in Google Sheets
2. AI generates caption
3. Image is generated dynamically
4. Content is sent to Slack for approval
5. If approved → post published + sheet updated

## 🛠️ Tech Stack
- n8n (Automation)
- Google Sheets API
- Ollama (LLM)
- Slack API
- HTTP Requests

## 📂 Files
- `Social-Media AI Agent.json` → n8n workflow file

## 🚀 How to Use
1. Import JSON into n8n
2. Connect your credentials:
   - Google Sheets
   - Google Drive
   - Slack
   - Ollama
3. Start workflow
4. Add topic in sheet → automation runs 🎉

## 💡 Future Improvements
- Instagram auto-posting
- LinkedIn API integration
- Analytics dashboard
