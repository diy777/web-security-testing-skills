# Web Security Testing Skills Library

A modular, authorized Web security testing knowledge base for common vulnerability classes.

## What this repository is

This project organizes practical web security testing material into reusable skill packs. Each pack focuses on one vulnerability category and typically includes:

- `SKILL.md` for the testing workflow and usage notes
- `SCENARIOS.md` for real-world cases and validation paths
- `assets/` for payloads, wordlists, and fingerprints
- `scripts/` for automation, analysis, and evidence handling
- `references/` for techniques, tooling notes, and background material

## Coverage

- Cross-Site Scripting (XSS)
- SQL Injection (SQLi)
- NoSQL Injection
- Command Injection
- Server-Side Template Injection (SSTI)
- Expression Language Injection
- XXE
- SSRF
- Local File Inclusion / Path Traversal
- Authentication and Authorization Issues
- JWT / OAuth / OIDC / SAML Flaws
- CSRF / CORS / Clickjacking
- Request Smuggling / HTTP/2-specific Issues
- Host Header / Parameter Pollution / CRLF Injection
- File Upload / File Download Issues
- Open Redirect / Subdomain Takeover
- WAF Bypass Techniques
- Frontend Sensitive Information Discovery

## Why this project exists

The goal is to provide a repeatable, structured workflow for authorized penetration testing: discovery, validation, evidence collection, and reporting.

## Repository layout

```text
.
├── mcp.json
├── README.md
├── README_EN.md
└── skills/
    ├── <vulnerability-skill>/
    │   ├── SKILL.md
    │   ├── SCENARIOS.md
    │   ├── assets/
    │   ├── scripts/
    │   └── references/
    └── _copied_manifest.json
```

## How to use it

1. Pick the vulnerability class you want to test.
2. Read the corresponding `SKILL.md`.
3. Use the payloads and helpers in `assets/` and `scripts/`.
4. Check `references/` for deeper techniques and edge cases.
5. Record findings in a consistent format for follow-up and reporting.

## Conventions

- Top-level directory: `skills/`
- Skill pack names: lowercase, hyphen-separated, and vulnerability-focused
- Supporting content: grouped by purpose (`assets`, `scripts`, `references`, `scenarios`)

## Notes

- Intended for authorized security testing and research only.
- The content is designed for learning, validation, and repeatable assessment workflows.
- Names are kept descriptive so the library is easy to navigate and extend.
