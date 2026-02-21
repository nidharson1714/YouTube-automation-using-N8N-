# 🤖 Fully Automated AI YouTube Shorts Channel

An end-to-end, fully autonomous workflow built in **n8n** that programmatically generates, sources, and publishes YouTube Shorts. This project demonstrates the integration of Large Language Models (LLMs) for content ideation, external APIs for stock media retrieval, and automated data logging.

## 🚀 Overview

This automation eliminates the need for manual video creation. It runs on a designated schedule, uses AI to formulate viral video concepts, downloads relevant high-definition stock footage, uploads the final video to YouTube, and logs the metadata into a database for content tracking.

## 🛠️ Tech Stack & Integrations

* **[n8n](https://n8n.io/):** The core workflow automation engine handling the logic, data routing, and API requests.
* **Google Gemini AI:** Acts as the creative agent, generating optimized video titles, descriptions, and specific search queries (e.g., "ASMR satisfying").
* **Pexels API:** Programmatically searches and retrieves royalty-free, vertical video binaries based on the AI's search query.
* **YouTube Data API v3 (OAuth2):** Handles secure authentication and pushes the binary video file and metadata directly to the channel.
* **Google Sheets API:** Serves as a lightweight database to log all published content, including titles, upload statuses, and video IDs.

## ⚙️ Workflow Architecture

1.  **Schedule Trigger:** Initiates the workflow automatically at predefined intervals.
2.  **Prompt AI Agent (Gemini):** Receives a system prompt to act as a YouTube strategist. It outputs structured JSON containing a `title`, `description`, and a targeted `search_query`.
3.  **HTTP Request 1 (Pexels Search):** Sends a `GET` request to the Pexels API using the AI's search query to find relevant vertical videos.
4.  **HTTP Request 2 (Video Download):** Extracts the `.mp4` URL from the previous step and downloads the binary video file.
5.  **YouTube Upload:** Authenticates via OAuth2, maps the downloaded binary data, attaches the AI-generated metadata, and pushes the video to YouTube.
6.  **Google Sheets Logger:** Appends a new row to a tracking spreadsheet containing the generated idea, caption, environment details, and the final YouTube URL/ID.

## 🚦 How to Setup and Run

### Prerequisites
* An active n8n environment (Desktop, Cloud, or Self-hosted).
* API Keys for Google Gemini and Pexels.
* Google Cloud Platform (GCP) project with the **YouTube Data API v3** and **Google Sheets API** enabled, configured with OAuth2 External credentials.

### Installation
1.  Clone this repository or download the `youtube-automation-workflow.json` file.
2.  Open your n8n workspace, click **Workflows** -> **Import from File**, and select the downloaded JSON.
3.  ⚠️ **Important Security Note:** The exported JSON does not contain active API keys or Client Secrets. You must create and connect your own credentials within the n8n interface for Gemini, Pexels, YouTube, and Google Sheets.
4.  Update the Google Sheets node to point to your specific tracking document.
5.  Click **Execute Workflow** to generate your first automated video!

---

**Author:** [Your Name Here]
*Artificial Intelligence & Data Science Student*
Passionate about AI automation, data analytics, and building programmatic pipelines.
