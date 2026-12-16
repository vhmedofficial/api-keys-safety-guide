# API keys: how to store them safely


A beginner's guide to keeping API keys, tokens, and credentials safe in software and AI integration projects.

## 1. `.env` Files and Environment Variables
Never hardcode secret API keys, tokens, or credentials directly inside source files, scripts, or exported API collections. Instead:
- Store secrets locally in a `.env` file on your machine and load them into your runtime via environment variables (for example, `os.getenv()` in Python or `process.env` in Node.js).
- In deployed or production environments, set secrets in your hosting or CI/CD environment configuration rather than relying on local files.

Example `.env` (kept local only):
```env
OPENAI_API_KEY=your_secret_key_here
SERVICE_API_TOKEN=your_token_here
