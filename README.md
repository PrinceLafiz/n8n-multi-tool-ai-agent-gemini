# Multi-Tool AI Agent (Read & Write API) with n8n & Google Gemini

An autonomous **Multi-Tool AI Agent** built in **n8n** using **Google Gemini** (`models/gemini-3.5-flash`), **Simple Memory** (Window Buffer Memory), and dual **HTTP Request Tools** to perform both **Read (`GET`)** and **Write (`POST`)** operations through natural language chat commands.

The agent dynamically routes user requests to the right API tool—and can even chain both tools together in a single turn (e.g., fetching live weather data and immediately logging it to an external endpoint).

## Architecture Overview

```
When chat message received (Chat Trigger)
  └── AI Agent (System Message + Tool Routing)
        ├── Google Gemini Chat Model (ai_languageModel: models/gemini-3.5-flash)
        ├── Simple Memory (ai_memory: Window Buffer Memory)
        ├── HTTP Request (ai_tool: POST https://httpbin.org/post)
        └── HTTP Request1 (ai_tool: GET https://api.open-meteo.com/v1/forecast...)
```

## Workflow Nodes & Components

* **Chat Trigger (`When chat message received`):** Entry point for user messages in the n8n chat interface.
* **AI Agent:** Orchestrates reasoning, conversation history, tool selection, and multi-step tool chaining using a custom `systemMessage`.
* **Google Gemini Chat Model (`models/gemini-3.5-flash`):** Powers the agent's decision-making and natural language responses.
* **Simple Memory (`memoryBufferWindow`):** Maintains short-term conversational context across multi-turn interactions.
* **HTTP Request (`POST` Tool):** Configured with `https://httpbin.org/post` to log or submit user notes and messages when requested.
* **HTTP Request1 (`GET` Tool):** Configured with the Open-Meteo API (`latitude=23.8103&longitude=90.4125`, Dhaka) to fetch real-time weather and temperature data.

## Key Capabilities

1. **Read Operation (`GET`):** Ask about current weather in Dhaka (e.g., *"What is the current weather in Dhaka?"*), and the agent calls `HTTP Request1` to retrieve live conditions.
2. **Write Operation (`POST`):** Ask to log or save a note (e.g., *"Please log this note: Follow up with client tomorrow at 11 AM."*), and the agent immediately triggers `HTTP Request` without asking for a URL.
3. **Multi-Step Tool Chaining:** Combine both actions in one prompt (e.g., *"Check the current weather in Dhaka and then log the temperature as a note."*), prompting the agent to execute `GET` followed by `POST`.

## Setup & Usage

1. **Import Workflow:** Download `Multi-Tool AI Agent (Read & Write API).json` and import it into your n8n instance.
2. **Configure Credentials:** Attach your **Google Gemini (PaLM) Api account** credential to the **Google Gemini Chat Model** node.
3. **Verify Tool Endpoints:**
   * `HTTP Request` (`POST`): `https://httpbin.org/post`
   * `HTTP Request1` (`GET`): `https://api.open-meteo.com/v1/forecast?latitude=23.8103&longitude=90.4125&current_weather=true`
4. **Test via Chat:** Open the n8n chat panel and test single-tool queries as well as chained read-and-write commands.
