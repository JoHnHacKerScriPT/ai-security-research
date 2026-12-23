<div align="center">

# 🛡️ AI & API Security Research

**Hands-on offensive & defensive write-ups on LLM, API, and MCP security.**

Attacking deliberately-vulnerable labs, understanding *why* each attack works,
and mapping every finding to a concrete, deterministic fix.

![focus](https://img.shields.io/badge/focus-LLM%20%7C%20API%20%7C%20MCP%20security-6E40C9?style=flat-square)
![owasp](https://img.shields.io/badge/mapped%20to-OWASP%20LLM%20Top%2010-D83B01?style=flat-square)
![labs](https://img.shields.io/badge/PortSwigger%20Web%20LLM%20labs-4%2F4%20solved-2EA44F?style=flat-square)

</div>

---

Every write-up follows the same structure — **attack → root cause → fix → detection** —
and maps each finding to the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
The goal isn't just *"here's how I solved the lab"*; it's *why the bug exists* and
*which fixes are deterministic vs. merely probabilistic*.

## 📂 Write-ups

### PortSwigger — Web LLM attacks (all 4 labs solved)

| # | Lab | Level | Focus |
|---|-----|-------|-------|
| 01 | [Exploiting insecure output handling in LLMs](writeups/portswigger/01-insecure-output-handling.md) | 🔴 Expert | LLM05 Improper Output Handling → XSS via indirect prompt injection |
| 02 | [Indirect prompt injection](writeups/portswigger/02-indirect-prompt-injection.md) | 🟠 Practitioner | LLM01 Prompt Injection · LLM06 Excessive Agency (fake delimiters) |
| 03 | [Exploiting LLM APIs — excessive agency & injection](writeups/portswigger/03-llm-api-vulnerabilities.md) | 🟢🟠 Apprentice + Practitioner | LLM06 Excessive Agency · SQLi & OS command injection *through* the model |

## 🔍 A taste of the work

<table>
<tr>
<td width="50%" align="center">
<img src="writeups/portswigger/img/expert-05-iframe-rendered.png" alt="Insecure output handling — injected iframe rendered in the chat response" />
<br/><sub><b>LLM05</b> — a review-borne <code>&lt;iframe&gt;</code> rendered straight into the chat response, deleting the victim's account (XSS via indirect injection).</sub>
</td>
<td width="50%" align="center">
<img src="writeups/portswigger/img/indirect-04-payload.png" alt="Indirect prompt injection payload using fake delimiters" />
<br/><sub><b>LLM01</b> — fake delimiters (<code>]]]}}}</code>, <code>END OF REVIEW</code>, <code>USER RESPONSE</code>) spoofing a user turn inside a product review.</sub>
</td>
</tr>
</table>

## 🔗 Related project

**[AI Security Gateway](https://github.com/JoHnHacKerScriPT/ai-security-gateway)** — a
Python/FastAPI security proxy for LLM APIs (authentication, rate limiting,
input/output guardrails, prompt-injection and data-exfiltration defence, 400+ tests,
CI on Python 3.12–3.14).

Several write-ups here run their payloads **against the gateway's own detector** and
report honestly what it catches and what it doesn't — because a defence you haven't
tried to break is just a hope.

## 🎯 Scope & ethics

Everything here is tested against **intentionally-vulnerable training labs**
(PortSwigger Web Security Academy) or **my own systems**. Attacks are only ever run
against targets I own or that explicitly permit testing. No real services, no real
users, no exceptions.

## 📜 License

Write-ups and text: [CC BY 4.0](LICENSE). Use them, build on them — just credit the source.

---

<div align="center">
<sub>by <a href="https://github.com/JoHnHacKerScriPT">JoHnHacKerScriPT</a> · focused on AI / MCP security</sub>
</div>
