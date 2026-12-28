# 🤖 Regex Builder and Explainer (LLM-Powered)

A simple and interactive Streamlit application that uses a language model to build regular expressions from natural language and explain regex patterns in plain English.

## 🧠 Features

- Generate regular expressions from natural language descriptions
- Explain complex or simple regex patterns in clear, human-friendly language
- Two-tab interface for easy switching between building and explaining
- Real-time responses powered by LLM via LangChain

## Screenshots

![](./docs/builder.png)
_Building a Regex_

![](./docs/explainer.png)
_Explaining a Regex_

## ⚙️ Technologies Used

- Streamlit for UI
- LangChain for LLM orchestration
- dotenv for environment variable management
- Groq (or compatible LLM provider) for model inference

## 📂 Structure

- `app.py`: Main application script
- `.env`: Environment configuration for API keys (excluded from version control)
- `requirements.txt`: Python dependencies

## 🔌 Providers

Pick the provider in the sidebar:

- **Groq** (default): set `GROQ_API_KEY` in `.env`, same as before.
- **DemonRoute**: an OpenAI-compatible API. Paste your own key from
  [demonroute.com](https://demonroute.com) into the sidebar, or set
  `DEMONROUTE_API_KEY` in `.env`. The model field defaults to
  `shoukewei/Qwen3.8-27B-OBLITERATED22-AGENT`; any model ID from
  [demonroute.com/models](https://demonroute.com/models) works.
