# n8n Automated LinkedIn Content Workflow

## Overview

This project is an automated workflow built using **n8n** that generates and publishes **LinkedIn posts automatically** on a scheduled basis.  
The workflow runs fully automatically without manual intervention once activated.

Content ideas are retrieved from **Google Sheets**, enriched using **Tavily API for research**, generated with an **AI agent**, and then published directly to **LinkedIn**.

This project was created to fulfill the assignment: **Automated LinkedIn Content Generation & Publishing Workflow**.

## Workflow Architecture

The workflow follows this sequence:

1. **Schedule Trigger**

   - Runs the workflow automatically at a defined interval (daily/weekly)

2. **Google Sheets**

   - Retrieves one topic with `Status = Pending`

3. **Tavily API (HTTP Request)**

   - Performs real-time research related to the selected topic

4. **AI Agent**

   - Generates a professional LinkedIn-ready post (200–300 words)

5. **Google Sheets Update**

   - Stores the generated content and marks the status as `Done`

6. **LinkedIn Node**
   - Publishes the generated content directly to LinkedIn

---

## Documentation

**Open JSON File :**  
[LinkedIn AI Auto Poster Workflow](/LinkedIn%20AI%20Auto%20Poster.json)

**Workflow**  
![image](/img/workflow.png)

**Generated LinkedIn Post Example**  
![image](/img/linkedin-post.png)

---

## API Configuration

- **Research API:** Tavily API
- **AI Provider:** OpenAI / AI Agent
- **Publishing Platform:** LinkedIn API
- **Database:** Google Sheets API
