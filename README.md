# Rogan-Style Birthday Message Agent (Parody)

Users want fast, funny, and personalized birthday messages that feel like they’re from Joe Rogan, tailored to a user-provided topic, without misleading recipients or violating content policies. The agent should generate on-brand, topic-relevant, clean or edgy (user-configurable) messages that clearly disclose they are parody/tribute content and not actually from Joe Rogan.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
