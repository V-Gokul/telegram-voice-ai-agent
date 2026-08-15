# Telegram Voice AI Agent

An [n8n](https://n8n.io/) automation workflow that turns a Telegram bot into a voice-enabled AI assistant. Users can send either a **voice message** or a **text message** to the bot; the bot transcribes/reads the input, runs it through an AI agent equipped with tools (web search, email, calculator), and replies back with a **spoken audio response**.

## Overview

The workflow listens for incoming Telegram messages, detects whether the message is a voice note or plain text, and routes it accordingly. Voice notes are downloaded and transcribed with OpenAI Whisper. The resulting text (from either path) is sent to an AI Agent built with LangChain (via n8n's LangChain nodes), which can reason over the request and call external tools when needed. The agent's answer is summarized into a concise, speech-friendly form, converted to audio using OpenAI TTS, and sent back to the user as a Telegram voice/audio file.

## Workflow Diagram

![Workflow Screenshot](assets/workflow-screenshot.png)

## How It Works

1. **Telegram Trigger** — Listens for new messages sent to the Telegram bot.
2. **Switch** — Branches the flow based on message content:
   - If `message.voice.file_id` exists → **Voice** path
   - If `message.text` exists → **Text** path
3. **Voice path**:
   - **Get a file** — Downloads the voice note from Telegram.
   - **Transcribe a recording** — Converts the audio to text using OpenAI Whisper (`audio.transcribe`).
   - **audio var** — Normalizes the transcription into a common `text` field.
4. **Text path**:
   - **input_variable** — Extracts `message.text` into the same common `text` field.
5. **AI Agent** — A LangChain agent (backed by `gpt-4o-mini`) receives the user's message and the sender's first name, then decides whether to answer directly or call one of its tools:
   - **Google search in SerpApi** — Web search for up-to-date/real-time information.
   - **Send a message in Gmail** — Sends an email on the user's behalf.
   - **Calculator** — Performs mathematical calculations.
   - **Simple Memory** — Maintains short-term conversational context per Telegram chat (keyed by `chat.id`).
6. **Basic LLM Chain** — Summarizes the AI Agent's output into a clear, concise, speech-optimized response (removing filler, redundant phrasing, etc.).
7. **Generate audio** — Converts the summarized text to speech using OpenAI's audio generation.
8. **Send an audio file** — Sends the generated voice reply back to the user on Telegram.

## Tools & Integrations

| Component | Purpose |
|---|---|
| Telegram Bot API | Receiving messages, downloading voice notes, sending audio replies |
| OpenAI Whisper (`audio.transcribe`) | Speech-to-text transcription |
| OpenAI Chat (`gpt-4o-mini`) | Language model powering the AI Agent and summarization chain |
| OpenAI TTS (`audio` generation) | Text-to-speech for voice replies |
| SerpAPI | Real-time web search tool for the agent |
| Gmail | Email-sending tool for the agent |
| LangChain Memory Buffer | Per-chat conversational memory |

## Requirements

- An [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Credentials configured in n8n for:
  - Telegram Bot API
  - OpenAI API
  - SerpAPI
  - Gmail OAuth2
- A Telegram bot token (create one via [@BotFather](https://t.me/BotFather))

## Setup

1. Import [`voice-agent.json`](voice-agent.json) into your n8n instance (**Workflows → Import from File**).
2. Configure the following credentials in n8n and attach them to the corresponding nodes:
   - `telegramApi` — Telegram Bot credentials
   - `openAiApi` — OpenAI API key
   - `serpApi` — SerpAPI key
   - `gmailOAuth2` — Gmail OAuth2 credentials
3. Activate the workflow.
4. Send a text or voice message to your Telegram bot and receive an AI-generated voice reply.

## File Structure

```
.
├── voice-agent.json         # n8n workflow export
├── assets/
│   └── workflow-screenshot.png
└── README.md
```

## License

This project is provided as-is for personal/educational use.
