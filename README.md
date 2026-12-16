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
```

## 2. Never Committing Secrets to GitHub
Once a secret is pushed to GitHub—even if you delete it in a later commit—it can remain visible in Git history.
- **Add `.env` to `.gitignore`:** Always ignore `.env` and local secret files before making commits.
- **Share `.env.example` instead:** Commit an `.env.example` file with dummy placeholder values so collaborators know which variables are required without exposing real keys.
- **Keep secret keys out of front-end code:** Never put private keys in browser JavaScript, HTML, or public client apps; route authenticated API requests through a backend or server environment.

Example `.gitignore`:
```gitignore
.env
.env.local
.env.*.local
```

Example `.env.example`:
```env
OPENAI_API_KEY=replace_with_your_key
SERVICE_API_TOKEN=replace_with_your_token
```

## 3. Key Rotation and What to Do If a Key Leaks
- **Use least privilege and separate environments:** Scope API keys to only the permissions needed and use separate keys for testing and production.
- **Rotate keys regularly:** Generate a new key, update your environment variables, verify your project works, and retire the old key.
- **If a key leaks:**
  1. **Revoke or delete** the exposed key immediately in the provider dashboard.
  2. **Generate and rotate** a new replacement key and update your local `.env` and deployment environment variables.
  3. **Audit usage and logs** to check for unauthorized calls or unexpected activity.
  4. **Clean Git history** if a secret was ever committed, and confirm `.env` is listed in `.gitignore`.
