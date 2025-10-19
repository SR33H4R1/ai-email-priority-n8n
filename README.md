# ⚡ AI-Powered Event-Driven Automation: Email Priority Notifier

This project implements a robust, serverless automation pipeline to perform **AI-driven decision-making** on real-time data. It demonstrates proficiency in orchestrating complex, multi-step workflows, integrating LLMs, and leveraging external APIs for real-time alerts.

## 🚀 Key Technical Highlights

* **Event-Driven Architecture:** The workflow is triggered immediately upon the arrival of a new email using the Gmail Trigger, ensuring real-time processing for critical communications.
* **AI-Driven Structured Output:** Utilizes an **OpenAI Chat Model** connected to an **AI Agent** and a **Structured Output Parser** to analyze unstructured email content, categorize urgency, and produce clean, structured JSON output (e.g., `is_priority: true/false`).
* **Conditional Logic & Routing:** Implements an `If` node to automatically route the workflow, executing the alert action **only if** the AI classifies the email as high-priority, demonstrating efficient resource use.
* **External API Integration:** Successfully integrates with the **Telegram API** to deliver instant, high-visibility mobile notifications for urgent alerts.

## ⚙️ Workflow Visualization

This diagram illustrates the logical flow of the system, from email ingestion to the final alert action:

<img width="1916" height="894" alt="workflow" src="https://github.com/user-attachments/assets/05822510-324b-4fd4-8ccd-4bbb4d382977" />

## 🚨 Live Demo: High-Priority Alert Validation

This screenshot validates the end-to-end functionality, showing the real-time Telegram output when the AI successfully classified an email regarding a **software developer interview** as high-priority.

* The alert uses an urgent emoji (`🚨`) and the **LLM-generated summary** in the final message.
* The system correctly credits the automation platform: "This message was sent automatically with n8n".

![telegram](https://github.com/user-attachments/assets/a3a6c27f-ede8-4773-b802-ffe6d1637b74)


### How to Import and Run

1.  Clone this repository and obtain the `ai_email_priority_workflow.json` file.
2.  In your n8n instance, click **Import** and select the `.json` file.
3.  **Required Setup:** The imported workflow will require you to set up your own **Gmail**, **OpenAI**, and **Telegram** credentials to run, as they were removed from the JSON for security.
