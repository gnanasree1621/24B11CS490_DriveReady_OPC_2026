# Sweet Crumbs Home Bakery – AI Agent Team

An AI-powered bakery assistant built using Python, LangGraph, Telegram Bot, Google Sheets and Gmail. This project connects a team of AI agents to real-world services to manage customer interactions and bakery orders.

## Project Overview

The project extends the Day-8 AI Agent Team by connecting it to Telegram and external services.

Customers can interact with the bakery through Telegram, while the AI agent team handles requests and coordinates tasks.

## Features

- Telegram chatbot for customer interaction.
- Multiple AI agents working together.
- LangGraph-based agent workflow.
- Owner approval using Telegram inline buttons.
- Google Sheets integration for order storage.
- Gmail integration for sending invoice emails.
- ChromaDB for vector storage and retrieval.
- Logging for monitoring agent execution.

## Project Structure

```text
Day-9/
│
├── venv/                 # Python virtual environment
├── data/                 # Project data
├── chroma/               # ChromaDB vector storage
├── tests/                # Testing files
│
├── tools.py              # External tools and integrations
├── agents.py             # AI agent definitions
├── app.py                # Application interface
├── bot.py                # Telegram bot implementation
├── graph.py              # LangGraph workflow
├── team.py               # Agent team configuration
│
├── team.log              # Execution logs
├── .gitignore            # Git ignored files
├── .env                  # Environment variables
├── credentials.json      # Google service account credentials
└── README.md             # Project documentation
```

## Technologies Used

- Python
- LangChain
- LangGraph
- Telegram Bot API
- Google Sheets API
- Google Service Account
- Gmail SMTP
- ChromaDB
- Groq LLM

## Prerequisites

- Python installed
- Telegram account
- Telegram bot token from BotFather
- Google Cloud project with Google Sheets API and Google Drive API enabled
- Google service account credentials
- Google Sheet shared with the service account email as Editor
- Gmail account with 2-Step Verification and an App Password
- Required LLM API key

## Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Day-9
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Configuration

Create a `.env` file in the project directory.

Add the following configuration:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
OWNER_CHAT_ID=your_telegram_chat_id
SHEET_ID=your_google_sheet_id
GROQ_API_KEY=your_groq_api_key
```

Add the Gmail App Password and any other variables required by your `tools.py` implementation.

## Google Sheets Setup

1. Create a Google Cloud project.
2. Enable Google Sheets API and Google Drive API.
3. Create a service account.
4. Download its JSON key.
5. Save the file as `credentials.json` in the project directory.
6. Share your Google Sheet with the service account email as Editor.
7. Add the spreadsheet ID to `.env`.

## Telegram Bot Setup

1. Open Telegram and search for `@BotFather`.
2. Create a new bot using `/newbot`.
3. Copy the bot token into `.env`.
4. Run the bot.
5. Open your own bot and send `/myid`.
6. Copy your chat ID into `OWNER_CHAT_ID` in `.env`.
7. Restart the bot.

## Run the Application

Activate the virtual environment and run:

```bash
python bot.py
```

Open your Telegram bot and send a message to interact with the bakery assistant.

## Owner Approval Workflow

The owner approval mechanism is designed to request approval before the relevant order-processing action is performed.

The Telegram bot uses inline buttons to allow the owner to approve or reject the pending action.

## Security

Never upload the following files to GitHub:

- `.env`
- `credentials.json`
- `venv/`
- Private API keys or passwords

Ensure these files are included in `.gitignore`.

## Learning Outcomes

- Building multi-agent AI systems.
- Implementing workflows with LangGraph.
- Integrating Telegram bots with AI agents.
- Connecting AI applications to Google Sheets.
- Sending emails through Gmail.
- Implementing human-in-the-loop approval.
- Managing API credentials securely.

## Author

Developed as part of the AI Agents Workshop – Level 4 Capstone, Day 9.
