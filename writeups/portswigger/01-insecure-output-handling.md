# Exploiting Insecure Output Handling in LLMs (PortSwigger, Expert)

> **Lab:** [Exploiting insecure output handling in LLMs](https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms)
> **Category:** Web LLM attacks · **Level:** Expert
> **OWASP:** LLM05 Improper Output Handling · LLM01 Prompt Injection (indirect)
> **Date solved:** <!-- e.g. Nov 2026 --> · **Time:** <!-- e.g. ~40 min -->

## TL;DR
<!-- 2-3 sentences: what the app did wrong, what you injected, what happened.
Example shape: "The chat UI renders the LLM's answer as HTML. A product review I wrote
contained ... ; when another user asked about the product, the LLM repeated it and ..." -->

## 1. Recon
<!-- How you mapped the attack surface. Bullet what you found. -->
- What the LLM can do (APIs / tools it exposed): <!-- ... -->
- Where untrusted data reaches the LLM: <!-- e.g. product reviews -->
- How the answer is shown to the user: <!-- rendered as HTML? escaped? -->
- First test that proved the output is not escaped: <!-- your probe + screenshot -->

![recon](./img/01-recon.png)

## 2. Attack
### Step 1 – Confirm the sink
<!-- The probe you sent and what the browser did. -->
```
<!-- your probe payload -->
```

### Step 2 – Get the payload past the model
<!-- The LLM tried to refuse/sanitize? What wording made it repeat your text?
This is the interesting part of an Expert lab: explain YOUR reasoning. -->
```
<!-- the review text you posted -->
```

### Step 3 – Trigger it against the victim
<!-- What happened when the victim asked about the product, and the effect. -->

![exploit](./img/02-exploit.png)

## 3. Root cause
<!-- Two failures, not one. Explain both in your words:
1. Output: the app trusts the model's answer and renders it as HTML (LLM05).
2. Input: third-party content (reviews) goes into the prompt with the same trust as the
   user's own words (indirect prompt injection, LLM01). -->

## 4. Fix
| Layer | Fix | Why it works |
|---|---|---|
| Output rendering | <!-- e.g. escape / render as text, sanitize with an allow-list --> | <!-- --> |
| Browser | <!-- e.g. CSP, sandboxed iframe for model output --> | <!-- --> |
| Prompt | <!-- e.g. mark third-party content as data, not instructions --> | <!-- (probabilistic only!) --> |
| Agency | <!-- e.g. destructive actions need user confirmation outside the LLM --> | <!-- --> |

<!-- Say which fixes are deterministic and which are only probabilistic. -->

### How my AI Security Gateway handles this
<!-- Link: https://github.com/JoHnHacKerScriPT/ai-security-gateway
What v1.1 output protections would catch (HTML allow-list, fail-closed rendering check)
and what they would NOT catch. Be honest: reviewers trust that more than claims. -->

## 5. Detection
<!-- What a SOC / blue team would see and alert on. -->
- Logs: <!-- e.g. reviews containing HTML tags; model answers containing <iframe>/<script> -->
- Signal: <!-- e.g. account deletion right after a chat session -->
- Example rule (pseudo / KQL / Sigma): 
```
<!-- -->
```

## 6. Lessons learned
<!-- 3 bullets max. What would you check first in a real LLM app? -->
-
-
-

## References
- PortSwigger – Web LLM attacks: https://portswigger.net/web-security/llm-attacks
- OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
