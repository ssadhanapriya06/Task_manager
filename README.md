# Telegram AI Task Assistant (n8n + Gemini + Google Sheets)

An on-demand, natural-language task management bot built with **n8n**, **Google Gemini**, **Google Sheets**, and **Telegram**. Send plain messages to add, view, or update tasks without rigid slash commands.

## Features
- **Natural Language Task Creation:** Extracts task names, due dates, and priority levels automatically (e.g., *"Remind me to attend a test tomorrow at 8 pm high priority"*).
- **Task Retrieval:** Ask *"What tasks do I have pending?"* or *"What's due tomorrow?"* to list tasks from your sheet.
- **Task Updates:** Mark tasks as done or reschedule due dates using conversational follow-ups matched by `Task-Id`.
- **Conversational Memory:** Remembers recent context within the chat session via n8n's Simple Memory node.

## How It Works
1. **Telegram Trigger:** Listens for incoming text messages.
2. **AI Agent (`models/gemini-3.5-flash-lite`):** Interprets user intent, resolves relative dates using `{{ $now }}`, and calls the appropriate Google Sheets tool (capped at 3 iterations with retry handling).
3. **Google Sheets Tools:**
   - **Append Row:** Adds new tasks with a random 4-digit `Task-Id`.
   - **Get Row(s):** Reads existing tasks for status checks and ID lookups.
   - **Update Row:** Updates status, due dates, or details by matching `Task-Id`.
4. **Telegram Send Message:** Replies with a concise confirmation or task summary.

## Google Sheet Setup
Create a Google Sheet named **Telegram Task Assistant** with a tab named **`tasks`** and the following header row (`A1:E1`):

| Task-Id | task_name | due_date | priority | status |
| :--- | :--- | :--- | :--- | :--- |
| `7823` | `Attend a test at 8 pm` | `2026-12-17` | `High` | `Pending` |

## Setup & Import
1. Import `telegram task assistant.json` into your n8n instance.
2. Connect your credentials in n8n:
   - **Telegram API** (Bot token from `@BotFather`)
   - **Google Gemini (PaLM) API** (API key from Google AI Studio)
   - **Google Sheets OAuth2**
3. Open the three **Google Sheets** tool nodes (**Get row(s)**, **Append row**, and **Update row**) and select your **Telegram Task Assistant** spreadsheet (`tasks` tab).
4. **Publish** the workflow and message your Telegram bot to start managing tasks.

   <img width="902" height="445" alt="Screenshot 2026-12-16 152711" src="https://github.com/user-attachments/assets/773d70e0-4ac1-4d63-af9e-3ff6f6468dee" />



   <img width="610" height="529" alt="image" src="https://github.com/user-attachments/assets/15cd9818-8bf0-48d0-b31c-b31687ce4226" />

<img width="609" height="559" alt="image" src="https://github.com/user-attachments/assets/2ab99594-b31c-4113-b1b8-73c4214e92e6" />
