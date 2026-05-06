# Web Security Testing Skills Library

A modular, authorized Web security testing knowledge base for common vulnerability classes.

## Overview

This repository organizes practical security testing knowledge into modular skill packs. Each pack focuses on a specific vulnerability class and typically includes:

- `SKILL.md` for usage guidance and testing workflows
- `SCENARIOS.md` for real-world testing cases
- `assets/` for payloads, wordlists, and fingerprints
- `scripts/` for automation and validation helpers
- `references/` for techniques, tooling notes, and background material

## Covered Areas

- Cross-Site Scripting (XSS)
- SQL Injection (SQLi)
- NoSQL Injection
- Command Injection
- Server-Side Template Injection (SSTI)
- Expression Language Injection
- XXE
- SSRF
- Local File Inclusion / Path Traversal
- Authentication and Authorization Flaws
- JWT / OAuth / OIDC / SAML Issues
- CSRF / CORS / Clickjacking
- Request Smuggling / HTTP2-specific Attacks
- Host Header / Parameter Pollution / CRLF Injection
- File Upload / File Download Issues
- Open Redirect / Subdomain Takeover
- WAF Bypass Techniques
- Frontend Sensitive Information Extraction

## Project Goal

The goal of this library is to provide a repeatable, modular workflow for authorized penetration testing, from initial discovery and validation to evidence collection and reporting.

## Repository Structure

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

## Usage

1. Choose the vulnerability class you want to test.
2. Read the corresponding `SKILL.md` for the testing workflow.
3. Use the payloads and scripts in `assets/` and `scripts/` to support validation.
4. Consult `references/` for deeper techniques and edge cases.
5. Record findings consistently for later review and reporting.

A matching English overview is available in `README_EN.md`.

## Notes

- This project is intended for authorized security testing and research only.
- The materials are organized for learning, validation, and repeatable assessment workflows.
- File names and directory names are kept descriptive to make the library easy to navigate and extend.

## Naming Convention

- Top-level category: `skills/`
- Skill pack name: lowercase, hyphen-separated, and vulnerability-focused
- Supporting files: grouped by purpose (`assets`, `scripts`, `references`, `scenarios`)

## License

Add a license here if you plan to publish the repository publicly.
