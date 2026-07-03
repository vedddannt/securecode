# SecureCode — Automated Code Security Review

> Scans your code for security vulnerabilities on every pull request. Posts a structured security report with specific fixes, not just warnings.

## What it does

Every time a developer opens a pull request on GitHub, SecureCode:
1. Analyses the changed code for OWASP Top-10 vulnerabilities
2. Generates specific remediation code (not just descriptions)
3. Posts a structured security report as a GitHub comment

## OWASP Top-10 Coverage

| Vulnerability | Example Detection |
|---|---|
| SQL Injection (A03) | `f"SELECT * FROM users WHERE id = {user_input}"` |
| XSS (A03) | `innerHTML = userInput` without sanitisation |
| IDOR (A01) | Accessing resources without ownership check |
| Hardcoded Secrets (A02) | `API_KEY = "sk-abc123"` in source code |
| Broken Auth (A07) | Weak JWT secret, no expiry |
| Path Traversal (A01) | `open(f"/data/{user_filename}")` |

## Architecture

```
GitHub PR → Webhook → SecureCode API
                           │
                    Static Analyser (AST-based)
                           │
                    OWASP Pattern Matcher
                           │
                    GPT-4o Fix Generator
                           │
                    Report Writer
                           │
                    GitHub Comment API
```

## Setup

```bash
git clone https://github.com/vedantkamble/securecode
cd securecode
pip install -r requirements.txt
cp .env.example .env   # add OPENAI_API_KEY, GITHUB_TOKEN

# Add webhook to your GitHub repo:
# Settings → Webhooks → Add webhook
# URL: https://your-domain.com/webhook
# Events: Pull requests

python app.py
```

## What I learned

AST-based analysis catches far more than regex patterns. A SQL injection like `query = f"SELECT * FROM {table}"` is obvious to a regex, but `query = build_query(user_input)` requires tracing the data flow — that's where the LLM adds real value over static analysis alone.
