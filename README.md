# 🤖 Automated AI Technical Researcher

An autonomous research agent built in **n8n** that monitors technical breakthroughs in Agentic AI, Generative AI, Data Science, and MLOps. It generates high-quality research reports and ready-to-publish LinkedIn drafts daily.

## 🚀 Overview

This workflow automates the entire lifecycle of technical content creation:
1.  **Trigger:** Activates daily at a scheduled time (11:00 AM).
2.  **Research:** Uses an AI Agent powered by **GPT-4o-mini** and the **Tavily Search API** to find the top 3 breakthroughs from the last 24 hours.
3.  **Contextualization:** Employs a **Window Buffer Memory** to maintain context and ensure high-quality drafting.
4.  **Distribution:** Automatically formats the findings and sends a structured report via **Gmail**.


## 🛠️ Tech Stack

* **Automation:** [n8n](https://n8n.io/)
* **LLM:** OpenAI GPT-4o-mini
* **Search Engine:** Tavily AI (optimized for LLM research)
* **Communication:** Gmail API

## 📋 Sample Outputs

The agent generates two primary outputs sent directly to your inbox:

### 1. Daily Research Report
A detailed summary of breakthroughs with credible citations from sources like HPCwire, NVIDIA Blog, and Google DeepMind.

### 2. LinkedIn Post Draft
A professional, emoji-enhanced post tailored for a Data Science audience, highlighting practical impacts and scaling wins.

## ⚙️ Setup Instructions

### Prerequisites
* An **n8n** instance (self-hosted or Cloud).
* API Keys for:
    * OpenAI (for the chat model).
    * Tavily (for web search).
    * Google OAuth2 (for Gmail integration).

### Installation
1.  Download the `AI_Researcher.json` file from this repository.
2.  In your n8n dashboard, click **Import from File** and select the JSON.
3.  Configure your credentials for the **OpenAI**, **Tavily**, and **Gmail** nodes.
4.  Toggle the workflow to **Active**.

## 🧠 Workflow Logic
The AI Agent is governed by a strict system message:
> "MANDATORY: Always use the 'Search in Tavily' tool to verify current events. Do not rely on internal training data for recent breakthroughs. If no results are found for the last 24 hours, automatically expand your search to the last 7 days."

---
*Developed for automated technical intelligence gathering.*