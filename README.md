# GROQchat------

A minimal, single-file chat UI for the [Groq API](https://console.groq.com). No build step, no dependencies — just open in a browser.

## Versions

| File | What's new |
|------|-----------|
| `groq_chat-1.html` | Base chat — Ctrl+Enter to send |
| `groq_chat-2.html` | Enter to send, Shift+Enter for newline |
| `groq_chat-3.html` | + Voice input via microphone & audio file upload, transcribed with Groq Whisper |

## Usage

1. Get a free API key at [console.groq.com](https://console.groq.com)
2. Open any HTML file directly in your browser
3. Paste your `gsk_...` key in the top bar
4. Pick a model and start chatting

The key is saved to `localStorage` so you won't have to re-enter it.

## Supported Models

- `llama-3.3-70b-versatile`
- `llama-3.1-8b-instant`
- `llama3-70b-8192` / `llama3-8b-8192`
- `mixtral-8x7b-32768`
- `gemma2-9b-it`
- Custom model name (type your own)

## Voice (v3 only)

- Click the **mic button** to record, click again to stop and send
- Or **attach an audio file** — it'll be transcribed via Groq Whisper before being sent to the chat model
- Whisper model is selectable in the top bar

## Stack

Pure HTML + CSS + Vanilla JS. Zero frameworks, zero npm.
