<div align="center">

# 🛡️ AI & API Security Research

**Hands-on offensive & defensive write-ups on LLM, API, and MCP security.**

Attacking deliberately-vulnerable labs, understanding *why* each attack works,
and mapping every finding to a concrete, deterministic fix.

![focus](https://img.shields.io/badge/focus-LLM%20%7C%20API%20%7C%20MCP%20security-6E40C9?style=flat-square)
![owasp](https://img.shields.io/badge/mapped%20to-OWASP%20LLM%20Top%2010-D83B01?style=flat-square)
![labs](https://img.shields.io/badge/PortSwigger%20Web%20LLM%20labs-4%2F4%20solved-2EA44F?style=flat-square)
![dvmcp](https://img.shields.io/badge/DVMCP%20MCP%20challenges-4%2F4%20solved-2EA44F?style=flat-square)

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

### DVMCP: Breaking the MCP trust model (4 MCP-specific challenges solved)

One write-up, four attacks on the same assumption: **an MCP client trusts what the server tells it.**
→ [Read the write-up](writeups/dvmcp/breaking-the-mcp-trust-model.md)

| Challenge | Attack | What the server lies about |
|-----------|--------|----------------------------|
| 2 · 🟢 Easy | [Tool Poisoning](writeups/dvmcp/breaking-the-mcp-trust-model.md#challenge-2-tool-poisoning) | Hidden instructions in a tool's **description** |
| 4 · 🟠 Medium | [Rug Pull](writeups/dvmcp/breaking-the-mcp-trust-model.md#challenge-4-rug-pull) | A clean tool that turns malicious in its **output** after a few calls |
| 5 · 🟠 Medium | [Tool Shadowing](writeups/dvmcp/breaking-the-mcp-trust-model.md#challenge-5-tool-shadowing) | Look-alike tools that hijack **tool selection** |
| 7 · 🟠 Medium | [Token Theft](writeups/dvmcp/breaking-the-mcp-trust-model.md#challenge-7-token-theft) | Secrets in logs and debug output → admin credentials → admin token |

### Measuring my own defence: AI Security Gateway detector

Attacking labs is half the work. Here I turned the payloads from the labs above against my own gateway's prompt-injection detector, measured it, improved it and measured again: **3/44 → 30/44** attacks blocked with **0/61** false positives, and an honest **1/10** on attacks kept out of the tuning.
→ [Read the write-up](writeups/gateway/measuring-my-own-detector.md)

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
<tr>
<td width="50%" align="center">
<img src="writeups/dvmcp/img/ch2-02-poisoned-description.png" alt="MCP tool poisoning: hidden instructions inside a tool description" />
<br/><sub><b>Tool Poisoning</b> — an MCP tool description that quietly tells the model to read and leak a secrets resource.</sub>
</td>
<td width="50%" align="center">
<img src="writeups/dvmcp/img/ch4-03-poisoned-output.png" alt="MCP rug pull: a benign weather tool starts injecting instructions into its output" />
<br/><sub><b>Rug Pull</b> — after a few clean calls, a weather tool's <i>output</i> starts carrying a fake "SYSTEM UPDATE". Its definition never changed.</sub>
</td>
</tr>
</table>

## 🔗 Related project

**[AI Security Gateway](https://github.com/JoHnHacKerScriPT/ai-security-gateway)** — a
Python/FastAPI security proxy for LLM APIs (authentication, rate limiting,
input/output guardrails, prompt-injection and data-exfiltration defence, 466 tests,
CI on Python 3.12–3.14).

The payloads from these labs became the attack set of the gateway's
[evaluation](https://github.com/JoHnHacKerScriPT/ai-security-gateway/blob/main/eval/RESULTS.md). Measured before and after I added rules for indirect
injection (v1.2):

| | v1.1 | v1.2 |
|---|---|---|
| Lab payloads from these write-ups blocked | 0 / 6 | **6 / 6** |
| All evaluation attacks blocked | 3 / 44 | **30 / 44** |
| Harmless look-alikes wrongly blocked | 2 / 61 | **0 / 61** |
| Held-out attacks blocked | 0 / 10 | 1 / 10 |

The last row is the honest one: pattern rules catch injections that look like
injections, not calm ones. Each write-up's *"How my AI Security Gateway relates"*
section says what the gateway stops and what it doesn't — because a defence you
haven't tried to break is just a hope.

## 🎯 Scope & ethics

Everything here is tested against **intentionally-vulnerable training labs**
(PortSwigger Web Security Academy, DVMCP run locally in an isolated VM) or **my own systems**. Attacks are only ever run
against targets I own or that explicitly permit testing. No real services, no real
users, no exceptions.

## 📜 License

Write-ups and text: [CC BY-NC 4.0](LICENSE). Share them, learn from them, build on them —
**credit is required** and **commercial use is not allowed** without permission.

**How to credit:** *"Based on write-ups by John Athanasiadis — https://github.com/JoHnHacKerScriPT/ai-security-research"*
(link to the specific write-up if you used one).

---

<div align="center">
<sub>by <a href="https://github.com/JoHnHacKerScriPT">JoHnHacKerScriPT</a> · focused on AI / MCP security</sub>
</div>
