# LLM Bot

A simple command-line chatbot that uses the Google GenAI Gemini model to generate replies.

## Project structure

- `llm_bot.py` - main script that reads user input and sends it to the Gemini API.
- `sample_data/` - dataset files included in the workspace but unrelated to the chatbot functionality.

## Prerequisites

- Python 3.10+ installed.
- Internet access for calling the Google GenAI API.
- A valid Google GenAI API key.

## Installation

1. Create and activate a Python virtual environment (optional but recommended):

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

2. Install dependencies if needed.

The current script depends on `google-genai` or the appropriate Google GenAI client package. Install it using:

```bash
pip install google-genai
```

## Usage

1. Open `llm_bot.py` and replace the API key value with your own key. Do not commit or share secrets.

2. Run the bot:

```bash
python llm_bot.py
```

3. Type messages at the prompt.
4. Type `exit` to quit.

## Notes

- The script currently hardcodes the API key inside `llm_bot.py`. For production usage, move the key to an environment variable or secure secrets manager.
- The model used is `gemini-2.5-flash`.
- This is a minimal demo and does not include error handling, rate-limiting, or advanced conversation context management.

## Example

```text
You: Hello
Bot: Hi there! How can I help you today?
You: exit
```

## Security

- Never store API keys in source files when sharing or committing to version control.
- Use environment variables or a secure vault for credentials.
