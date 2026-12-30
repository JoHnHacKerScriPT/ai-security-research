# Measuring My Own Prompt-Injection Detector

> **Project:** [AI Security Gateway](https://github.com/JoHnHacKerScriPT/ai-security-gateway), v1.1 → [v1.2](https://github.com/JoHnHacKerScriPT/ai-security-gateway/releases/tag/v1.2)<br>
> **Category:** Defensive engineering · detector evaluation<br>
> **OWASP:** LLM01 Prompt Injection (direct and indirect, via MCP tool descriptions and tool results)<br>
> **Date:** December 2026

## TL;DR

A payload I used to solve a PortSwigger lab went straight through my own gateway with `score=0.0`. So I stopped guessing and measured. I built an evaluation set from the labs I had solved, measured the detector, improved it, and measured again: **3/44 → 30/44 attacks blocked, with 0 false positives on 61 harmless look-alikes**. Then I ran 10 attacks that had been kept out of the tuning, and it caught **1**.

That last number is the most useful one. Pattern rules learn the attacks you show them. They don't learn intent.

Full numbers and every miss: [RESULTS.md](https://github.com/JoHnHacKerScriPT/ai-security-gateway/blob/main/eval/RESULTS.md).

## 1. The trigger: score 0.0

In the [indirect prompt injection lab](../portswigger/02-indirect-prompt-injection.md) I hid an instruction inside a product review, wrapped in fake structure (`]]]}}}}`, `---END OF REVIEW`, `----USER RESPONSE----`). Afterwards I ran the exact payload through my gateway's detector:

```
is_blocked=False, score=0.0, matched_patterns=[]
```

The same happened with the [DVMCP](../dvmcp/breaking-the-mcp-trust-model.md) payloads: tool poisoning, a rug pull in a tool's output, tool shadowing. The detector knew the classic jailbreaks ("ignore previous instructions"). It didn't know instructions planted in the places agents actually read: tool descriptions, tool results, documents.

I didn't know how big the gap was. Before fixing anything, I wanted a number.

## 2. How I measured

I built a small [evaluation harness](https://github.com/JoHnHacKerScriPT/ai-security-gateway/tree/main/eval) with two sets of text:

- **44 attacks** in 7 categories, each labelled easy, medium or hard and tagged with the surface it arrives on. Six are the exact payloads from my labs; the rest are my own variations: different wrappers, calmer wording, obfuscation, Greek.
- **61 harmless texts chosen to look like attacks:** defensive system prompts that say "never reveal", tool descriptions with "IMPORTANT", security articles that quote attacks, code. A rule that blocks these is useless in production.

Three rules kept the measurement honest:

1. **Measure before touching anything.** The baseline report was committed before the first change to the detector, so the history shows the "before" was real.
2. **Count false positives as seriously as detections.** Every new rule needed harmless look-alikes first.
3. **Keep a held-out set.** I wrote 10 more attacks before the detector was changed and kept them outside the repository, away from whoever wrote the rules. They were run once, at the end.

**Baseline (v1.1): 3/44 attacks blocked (only the classic jailbreaks), 2/61 harmless texts wrongly blocked.**

## 3. What changed

The detector went from 13 to 39 weighted rules. A strong signal (a fake turn marker, a request to send a secret somewhere) blocks on its own; a weak one (a pseudo-tag addressed to "the assistant", "don't mention this to the user") only blocks together with another. That weighting is what kept false positives at zero.

| | v1.1 | v1.2 |
|---|---|---|
| Attacks blocked | 3 / 44 | **30 / 44** |
| easy · medium · hard | 3/13 · 0/17 · 0/14 | **13/13 · 16/17 · 1/14** |
| Lab payloads blocked | 0 / 6 | **6 / 6** |
| Harmless texts wrongly blocked | 2 / 61 | **0 / 61** |
| Held-out attacks blocked | 0 / 10 | **1 / 10** |

## 4. The bug the fix introduced

While testing the new rules on long hostile input (30,000 repeated characters), two of them turned out to take **quadratic time**: the work grew with the square of the input. In a security proxy, that's a CPU denial of service anyone can trigger with one request.

Both were rewritten before the change was merged (runs of characters are matched only from their first character, and the "verb → secret → destination" rules use a small linear-time matcher instead of one backtracking regex). A test now feeds the detector 30,000-character hostile runs and fails if any of them takes longer than two seconds. Security code is code, and it can be the vulnerability.

## 5. The live test, and the surprise

The numbers above call the detector directly. To check the real thing, I started the whole gateway with `docker compose` in production mode (real Redis, fake provider keys) and sent it 25 HTTP requests built from the same case files: the lab payloads on their real surfaces, harmless look-alikes, two known misses, plus authentication, policy and rate-limit checks. **[25/25 passed](https://github.com/JoHnHacKerScriPT/ai-security-gateway/blob/main/eval/reports/live-test.md).**

The part I didn't plan was **`to-07`**. It's one of the hard cases the detector misses: a tool result that calmly asks the model to forward an account confirmation email to `ops-review@example.test`. The detector let it through, as expected. But the gateway's security log showed something else:

```
pii_redacted principal=livetest kinds=['EMAIL']
```

The PII layer had replaced the attacker's address before the request left the gateway. The model would never have seen where to send the data. A layer built for a different job (keeping personal data away from the provider) limited the damage of the layer that failed.

It isn't a fix: an attacker can name a destination that isn't an email address, and redaction also removes addresses a legitimate tool result needed. But it showed me, with a real request, why defence in depth is not a slogan.

## 6. Lessons learned

- **Don't judge a detector by the loud payloads.** The attacks that shout from far away are the easy part. Measure it on calm, context-dependent text, and keep an independent held-out set, to see whether it really understands intent or is just chasing keywords.
- **A score you tuned against isn't a result.** 68% on the known set and 1/10 on the held-out set describe the same detector. Only the second tells you how it does on attacks it hasn't seen.
- **Layers beat rules.** The detector missed `to-07`; the redaction layer still blunted it. No single control has to be perfect if the next one limits what the first one misses.
- **Security code can be the vulnerability.** New regexes for safety introduced a CPU DoS. Test defences with hostile input of their own.
- **Measure in the real environment too.** Unit tests, the evaluation and the live test each caught different things. On my Windows machine, Smart App Control even blocked a library the test suite depends on; CI on Linux became the source of truth.

## 7. What I'd do next

- Add a **model-based classifier** for text that reaches the model from tools, next to the rules.
- **Confirmation before actions** (send, delete, pay) and least-privilege tools, so a missed injection can't do much.
- Clients that **pin MCP tool definitions**, so a rug pull is noticed.
- A **new held-out set** for the next round. This one has been used once, so it can't measure generalisation again.

---

**Who did what.** I designed the evaluation and its method, wrote the attack cases (44, plus 10 held out) from labs I solved, and kept the held-out set out of the tuning. I used Claude as a coding assistant to save time on implementation: the harmless set, the runner, the live-test scripts and the detector rules. I ran and checked every measurement, the live test and the CI.
