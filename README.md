# 🚀 n8n Workflow: Google Sheets → LinkedIn Content Automation

This repository contains my **LinkedIn Content Automation Workflow**, built with [n8n](https://n8n.io).  
It automatically turns article links from a Google Sheet into polished LinkedIn posts and publishes them, reducing manual effort for social media managers.

---

## 📌 Workflow Description
- Reads article/blog URLs from a Google Sheet column named `ActiveLinks`
- Extracts the content from each URL
- Summarizes and formats the text into LinkedIn-friendly post content (with optional AI assistance)
- Publishes the generated post to LinkedIn automatically
- (Optional) Sends a confirmation notification once posting is complete

---

## 🖼️ Preview
![Workflow Screenshot](./screenshot.png)

---

## 📥 How to Import into n8n
1. Download `workflow.json` from this repo  
2. Open [n8n](https://n8n.io) → **Workflows → Import from File**  
3. Set up credentials:
   - Google Sheets API
   - LinkedIn API
   - (Optional) OpenAI API for better text generation
4. Activate and enjoy fully automated LinkedIn posting 🚀  

---

## ⚡ Skills Demonstrated
- **Google Sheets integration** for dynamic content input  
- **Web scraping & content extraction** from articles/blogs  
- **AI-powered content generation** for social media posts  
- **LinkedIn API integration** for automated publishing  
- **End-to-end workflow automation**  

---

## 📂 About This Project
This project highlights how marketing tasks like **content curation + distribution** can be automated with n8n.  
It’s a powerful demonstration of combining productivity tools, AI, and social media automation into one workflow.
