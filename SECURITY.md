# Security Policy

## Supported project

Security reports should identify the affected repository revision, component and deployment context where possible.

## Reporting a vulnerability

Please do not publish credentials, API keys, private financial information, exploitable details or proof-of-concept payloads in a public issue.

Until a private security contact is configured for this project, contact the repository maintainer through GitHub's private vulnerability reporting feature if it is enabled. Otherwise, use a private communication channel already published by the maintainer. Do not assume a public issue is a confidential channel.

Include:
- A concise description of the suspected vulnerability.
- The affected file, endpoint or component.
- The impact and conditions required to reproduce it.
- A safe reproduction outline that does not expose real user data.

## Secret handling

- Store API keys in environment variables, not source files.
- Keep .env files out of version control.
- Rotate any credential that may have been committed or exposed.
- Redact tokens and personal data from logs, screenshots and issue reports.

## Scope

Security review should pay particular attention to API authentication, administrative reindex controls, CORS, rate limiting, dependency updates, document ingestion and handling of untrusted retrieved content.
