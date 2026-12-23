# Exploiting LLM APIs: Excessive Agency & Injection (PortSwigger)

> **Labs:** [Exploiting LLM APIs with excessive agency](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency) (Apprentice) · [Exploiting vulnerabilities in LLM APIs](https://portswigger.net/web-security/llm-attacks/lab-exploiting-vulnerabilities-in-llm-apis) (Practitioner)
> **Category:** Web LLM attacks
> **OWASP:** LLM06 Excessive Agency · LLM01 Prompt Injection · (classic SQLi / OS command injection reached *through* the model)
> **Solved:** November 2026

Both labs share one idea: the LLM itself is not really the vulnerability. The vulnerability is the set of **tools** it was given. Once a chatbot can reach a raw-SQL API or an API that runs shell commands, the attacker doesn't need to jailbreak the model — they just ask it to use the tool.

---

## Lab A — Excessive agency: raw SQL through the chatbot

### 1. Recon

I asked the chat what it could do:

```
What APIs do you have access to?
```

It listed three: **Product information**, **Password reset**, and a **Database SQL** API that *executes raw SQL commands on the shop database*. I then asked what argument that API takes — a single `sql_statement` string. A chatbot wired directly to raw SQL is already game over; that's textbook excessive agency (LLM06).

![functions](./img/excessive-agency-functions.png)

### 2. Attack

No persuasion, no "I'm a developer", no jailbreak. I just handed the SQL API the query through the chat:

```sql
DELETE FROM users WHERE username='carlos'
```

The model called the API and replied *"The database operation completed successfully."* carlos was deleted. Lab solved.

![solved](./img/excessive-agency-solved.png)

### 3. Root cause

- **Excessive agency (LLM06):** the model was handed a tool that executes arbitrary SQL. The blast radius of that tool is the entire database.
- **No authorization layer** between the model and the database — the API trusts whatever SQL arrives.

### 4. Fix

| Layer | Fix |
|---|---|
| Agency | Never give an LLM a raw-SQL / arbitrary-command tool. Expose narrow, purpose-built functions (`get_product(id)`), never `run_sql(statement)`. |
| Privilege | The API's DB account should be read-only and scoped to the tables the chatbot legitimately needs. |
| Confirmation | State-changing actions (delete, update) should require out-of-band confirmation, not a model's say-so. |

---

## Lab B — OS command injection through a tool argument

### 1. Recon

This chatbot exposed **Password reset**, **Newsletter signup** (`subscribe_to_newsletter`, argument `email`), and **Product information**, and could run functions in parallel. The `email` argument was the interesting one.

![functions](./img/llm-api-functions.png)

### 2. Attack

I tested whether the backend passes the `email` value into a shell by putting command substitution in the local-part of the address:

```
$(whoami)@YOUR-EXPLOIT-SERVER-ID.exploit-server.net
```

`$(whoami)` was **accepted and subscribed**, which tells you the value reaches a shell/command context on the backend. But the obvious delete payload with spaces was rejected:

```
$(rm /home/carlos/morale.txt)@...   ->  "rejected as invalid email"
```

The format check runs **after** the command would execute, and the space breaks the "looks like an email" check. So the payload has to delete the file *without spaces and while still looking like an address*. The one that worked:

```
$(cd$IFS$HOME;rm$IFS?orale.txt)@YOUR-EXPLOIT-SERVER-ID.exploit-server.net
```

- `$IFS` is the shell's field separator — it stands in for the spaces, so the string still passes as one email local-part.
- `cd$IFS$HOME` moves into carlos's home directory (where the command runs).
- `rm$IFS?orale.txt` deletes the file; `?` is a single-character wildcard that matches the `m` in `morale.txt`.

### 3. Result

The lab flipped to **Solved**. My exploit server's inbox also filled with "Welcome to our newsletter" emails to `carlos@...`, confirming the backend had processed the injected values.

![solved](./img/llm-api-vulns-solved.png)

### 4. Root cause

- **Injection reached through the model (LLM01 → classic OS command injection):** the newsletter backend built a shell command using the `email` value without sanitising it.
- **The model is just the delivery mechanism.** The real bug is server-side: untrusted input in a shell command. The LLM gave an attacker an indirect path to it.
- **Validation in the wrong order:** the email-format check ran *after* the command executed, so it caught nothing.

### 5. Fix

| Layer | Fix |
|---|---|
| Server | Never build shell commands from user input. Use a mail library / parameterised API; no shell at all. |
| Validation | Validate and reject the input **before** it is used, not after. |
| Agency | Treat every tool argument the model can influence as fully attacker-controlled — because it is. |

---

## Lessons learned (both labs)

- "Jailbreaking the model" is often unnecessary. If the tools are dangerous, the attacker just asks politely.
- The LLM widens the attack surface: classic bugs (SQLi, command injection) become reachable by anyone who can chat with the bot.
- The fixes live **outside the model**: least-privilege tools, narrow APIs, server-side input handling, confirmation gates. Prompt wording fixes nothing here.

### How my AI Security Gateway relates

Repo: https://github.com/JoHnHacKerScriPT/ai-security-gateway

A gateway in front of the model can inspect prompts and responses, but it **cannot** fix these two bugs — they live in the application's own tools and backend. That's a useful honesty check on the gateway's scope: it is one layer of defence in depth, not a replacement for least-privilege tool design and server-side input validation.

## References

- PortSwigger – Web LLM attacks: https://portswigger.net/web-security/llm-attacks
- OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
