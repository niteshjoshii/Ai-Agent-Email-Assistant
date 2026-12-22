# AI Email Assistant (n8n + Groq + Gmail)

An intelligent, conversational AI Email Assistant built with **n8n**, **Groq**, and the **Gmail API**. It can fetch unread emails, summarize them cleanly in chat, automatically mark them as read, send new emails, and reply to threads with professional formatting—all through natural language.

---

## Workflow Architecture

![n8n Workflow](./screenshots/workflow.png)

**Core Components:**
- **When chat message received** – Conversational trigger interface.
- **AI Agent** – Orchestrates reasoning, persona, guardrails, and tool calls.
- **Groq Chat Model** – Fast LLM inference powering the agent.
- **Simple Memory** – Maintains multi-turn conversation context (so follow-ups like *"reply to this email"* work seamlessly).
- **Gmail Tools:**
  - `Get many messages` (`getAll`) – Fetches unread or matching emails.
  - `Mark a message as read` (`markAsRead`) – Automatically marks fetched emails as read.
  - `Send a message` (`send`) – Composes and sends new emails.
  - `Reply to a message` (`reply`) – Sends contextual replies to existing email threads.

---

## Key Features
- **Smart Inbox Reading & Clean Summaries:** Retrieves unread emails and presents them in a structured, easy-to-read format (`From`, `Subject`, `Date`, `Summary`, `Status`) instead of raw HTML.
- **Auto Mark-as-Read:** Automatically updates the email status to *read* immediately after displaying its summary.
- **Context-Aware Replies:** Uses conversation memory to reply directly to the email you just read with a single command.
- **Natural Persona & Guardrails:** Responds politely to basic greetings while staying focused strictly on email-related tasks.

---

## Demo

### 1. Reading an Unread Email & Auto-Marking as Read
![Read Unread Email Demo](./screenshots/demo_1.png)

### 2. Sending a Contextual Reply via Chat
![Reply Email Confirmation](./screenshots/demo_2.png)

### 3. Generated Reply Output
![Generated Email Reply](./screenshots/demo_3.png)

---

## How to Use
1. Download `workflow.json` from this repository.
2. Open **n8n**, create a new workflow, click **`⋮`** (top-right) → **Import from File**, and select `workflow.json`.
3. Add and connect your own **Groq API** and **Gmail OAuth2** credentials to the respective nodes.
4. *(Optional)* Customize the system prompt inside the **AI Agent** node to tweak the tone, signature, or formatting rules.
5. Click **Chat** to start interacting with your assistant.

---

## Author
**Nitesh Joshi**  
B.Tech CSE (AI & ML)
