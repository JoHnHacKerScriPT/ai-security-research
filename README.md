# AI & API Security — Research & Write-ups

Hands-on security research focused on **LLM, API, and MCP security**: attacking
deliberately-vulnerable labs, understanding *why* each attack works, and mapping
every finding to a concrete, deterministic fix.

Each write-up follows the same structure: **attack → root cause → fix → detection**,
with every finding mapped to the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).

## Write-ups

### PortSwigger — Web LLM attacks

| # | Lab | Level | Focus |
|---|-----|-------|-------|
| 01 | [Exploiting insecure output handling in LLMs](writeups/portswigger/01-insecure-output-handling.md) | Expert | LLM05 Improper Output Handling → XSS via indirect prompt injection |
| 02 | [Indirect prompt injection](writeups/portswigger/02-indirect-prompt-injection.md) | Practitioner | LLM01 Prompt Injection · LLM06 Excessive Agency (fake delimiters) |
| 03 | [Exploiting LLM APIs: excessive agency & injection](writeups/portswigger/03-llm-api-vulnerabilities.md) | Apprentice + Practitioner | LLM06 Excessive Agency · SQLi & OS command injection *through* the model |

## Related project

**[AI Security Gateway](https://github.com/JoHnHacKerScriPT/ai-security-gateway)** —
a Python/FastAPI security proxy for LLM APIs (auth, rate limiting, input/output
guardrails, prompt-injection and exfiltration defence). Several write-ups here
test their payloads against the gateway's own detector and report honestly what
it does and does not catch.

## Scope & ethics

Everything here is tested against intentionally-vulnerable training labs
(PortSwigger Web Security Academy) or my own systems. Attacks are only ever run
against targets I own or that explicitly permit testing.

---

*Author: [JoHnHacKerScriPT](https://github.com/JoHnHacKerScriPT)*
