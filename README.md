# 🤖 AI Code Reviewer (n8n + Gemini)

An automated code review assistant that analyzes GitHub Pull Requests using AI and provides instant feedback to improve code quality and security.

## 🚀 How it Works
1. **Trigger:** Detects new Pull Requests via GitHub Webhooks.
2. **Analyze:** Fetches the code diff and sends it to **Google Gemini AI**.
3. **Review:** AI evaluates the code for bugs, security risks, and best practices.
4. **Feedback:** Automatically posts a structured Markdown report as a PR comment.

## 🛠️ Tech Stack
* **Automation:** n8n
* **AI Model:** Google Gemini 1.5 Flash
* **API:** GitHub REST API
* **Workflow:** Webhooks, JSON, & REST

## ✨ Key Features
* **Automated Feedback:** No more waiting for manual reviews for basic bug detection.
* **Security Checks:** Flags hardcoded credentials and unsafe patterns.
* **Structured Reports:** Provides a summary table with priority levels (Critical/High/Medium).
* **Easy Integration:** Low-code setup that scales with any repository.
