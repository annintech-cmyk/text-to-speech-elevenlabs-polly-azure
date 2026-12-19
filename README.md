<img src="docs/images/logo.png" alt="TTS Compare logo" width="96" align="right">

# 🔊 TTS Playground: ElevenLabs vs Amazon Polly vs Azure Speech

![Python](https://img.shields.io/badge/Python-3.10%E2%80%933.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/coverage-100%25%20lines%20%2B%20branches-brightgreen?style=flat-square)
![Security](https://img.shields.io/badge/security-Bandit%20%7C%20pip--audit%20%7C%20Dependabot-6D28D9?style=flat-square)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![Amazon Polly](https://img.shields.io/badge/Amazon%20Polly-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure Speech](https://img.shields.io/badge/Azure%20Speech-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

Send the same text to three text-to-speech engines and compare voice, speed and file size side by side. It works from the command line, from Python, in a web UI, and as a skill for AI agents such as Claude Code, Codex and Cursor.

> **This is the project page.** The source code is kept in a private repository. To use the tool, get the **tts-compare** agent skill on [Agensi](https://www.agensi.io), or contact me through [GitHub](https://github.com/annintech-cmyk).

![The web playground comparing ElevenLabs, Amazon Polly and Azure Speech](docs/images/ui-playground.png)

## What it does

- **One interface, three providers.** ElevenLabs, Amazon Polly and Azure Speech behind a single API, CLI and UI.
- **Side-by-side comparison.** All providers run in parallel; you get one MP3 each plus a Markdown/JSON report. If one provider fails, the others still finish.
- **Reads text the way people expect.** Prices in US and European formats (`$1,245.75`, `1.245,75 €`, `EUR 50`), international phone numbers (`+352 621 123 456`), URLs, emails, percentages and temperatures are spelled out before synthesis.
- **Long text, done properly.** Text is split at real sentence ends (not after `Dr.` or `e.g.`, and Chinese/Japanese aware), synthesized in pieces and joined into one MP3 that players read with the correct duration.
- **Many languages.** Pick a language and each provider chooses a native voice, including Luxembourgish and Malayalam.
- **Agent skill.** Packaged as a self-contained skill, so an AI agent can generate and compare voiceovers on request.

## Web UI

A custom Streamlit interface: provider status in the sidebar, a character counter that estimates how many paid requests each provider will make, the exact text sent to the engines, and one card per provider.

When a provider fails, its card says why and what to do, and the other providers still play:

<img src="docs/images/ui-failure-card.png" alt="Result cards where Amazon Polly failed with an invalid key while ElevenLabs and Azure succeeded" width="720">

It also works on a phone:

<img src="docs/images/ui-mobile.png" alt="The playground on a phone-sized screen" width="280">

## How it works

```mermaid
flowchart LR
    A[Input text] --> B{Translate?}
    B -- yes --> C[Translation]
    B -- no --> D{Normalize?}
    C --> D
    D -- yes --> E[Spell out money, phones, URLs...]
    D -- no --> F[Validate input]
    E --> F
    F --> G[Choose voice + split at sentence ends]
    G --> H1[ElevenLabs]
    G --> H2[Amazon Polly]
    G --> H3[Azure Speech]
    H1 & H2 & H3 --> I[Validate audio + join MP3 chunks]
    I --> J[MP3 per provider + report]
```

1. The text is cleaned, optionally translated and normalized, and validated (length, language, voice) before anything is sent, so mistakes cost nothing.
2. Each provider picks a voice: the one you asked for, a native default for the language, or the first one available.
3. Requests run in parallel. Every response is checked to really be MP3 audio, and long texts are reassembled into one continuous file.
4. Results are saved atomically, and every failure gets a category (auth, rate limit, timeout, network...) with a hint on how to fix it.

## Engineering highlights

**Reliability and cost safety**
- Paid synthesis requests are never retried in a way that could bill twice: only rate limits and connection failures are retried, never server errors or read timeouts.
- Separate handling for connect and read timeouts, dropped connections, malformed JSON, empty or non-audio responses, and file-system errors.

**Security**
- API keys are redacted from every error message, including keys an API might echo back.
- All settings are validated: placeholder keys are caught, and values that end up in hostnames or URL paths are restricted to safe characters.
- AWS access through the standard credential chain (SSO, profiles, IAM roles) with a warning when long-lived keys are used.
- All user and provider text is escaped in the web UI.

**Quality**
- 417 tests with **100% line and branch coverage**. Retry and timeout behaviour is tested against a real local HTTP server, MP3 handling against real audio files, and the web UI headlessly.
- Strict typing (`mypy --strict`), `ruff` linting and formatting, PEP 8 naming and docstrings on every module, class and function.

**DevSecOps**
- GitHub Actions on Python 3.10, 3.11, 3.12 and 3.13 for every change.
- Bandit (code security) and pip-audit (dependency vulnerabilities) on every pull request and weekly.
- Dependabot updates, actions pinned to commit SHAs, least-privilege workflow permissions, protected main branch.

## Tech stack

Python · requests · boto3 · Streamlit · pytest · mypy · ruff · Bandit · pip-audit · GitHub Actions · ElevenLabs API · Amazon Polly · Azure AI Speech

## Author

Built by **Anna Felix** ([@annintech-cmyk](https://github.com/annintech-cmyk)). Questions, collaboration or access to the code: open an issue here or contact me through my GitHub profile.

## License

© 2026 Anna Felix. All rights reserved. The text and images on this page may not be reused without permission. See [LICENSE](LICENSE).
