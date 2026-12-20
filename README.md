# envcheck-cli

A lightweight, zero-dependency Python CLI utility that validates `.env` files against `.env.example` templates. Designed to prevent runtime crashes caused by missing or misconfigured environment variables during local development and CI pipelines.

## Features
- Compares `.env` against `.env.example` and flags missing keys
- Detects empty values and duplicate entries
- Zero external dependencies (pure Python 3 standard library)
- Easy to drop into pre-commit hooks or GitHub Actions

## Quick Start
```bash
python envcheck.py --env .env --example .env.example
