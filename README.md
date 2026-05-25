# BugHunter

BugHunter is a specialized AI agent for finding and diagnosing software bugs. Describe your issue, paste error logs, or share code — BugHunter identifies root causes and suggests fixes using Xiaomi MiMo V2.5 Pro reasoning.

## Features

- **Error Analysis**
- **Root Cause Detection**
- **Stack Trace Parsing**
- **Fix Suggestions**
- **Prevention Tips**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
