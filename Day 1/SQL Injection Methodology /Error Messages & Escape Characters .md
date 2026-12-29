# SQL Injection Methodology — Error Messages & Escape Characters

> Based on spaceraccoon's famous HackerOne report **#531051** — *"SQL Injection Extracts Starbucks Enterprise Accounting, Financial, Payroll Database"*
>
> ⚠️ **For authorized testing only** (your own app, or an in-scope bug bounty program like HackerOne). Testing any system without permission is illegal.

---

## 📌 One-line summary

| Concept | What you learn |
|---|---|
| **Error messages** | The server itself teaches you the **correct input format**, which **backend** it runs, and whether your payload **reached** the processing layer. |
| **Escape / Encoding** | When a payload passes through **multiple layers**, encode it for the **outer layer** (`'` → `&apos;`) so it reaches the **inner layer** alive and intact. |

---

## 🗺️ Part 0 — The full attack flow (timeline)

```
┌──────────────────────────────────────────────────────────────────┐
│  1. DISCOVERY                                                      │
│     subdomain enumeration → found a simple file upload form        │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  2. FALSE START #1  →  PHP shell upload                            │
│     ERROR MESSAGE said: "file is processed as XML,                 │
│                          not saved on the server"                  │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  3. ERRORS REVEALED FORMAT + STACK                                 │
│     expected nodes: MainAccount, Credit, Debit, Invoice            │
│     backend: Microsoft Dynamics AX (accounting software)           │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  4. FALSE START #2  →  XXE attack                                  │
│     external entities BLOCKED → only "Billion Laughs" DoS → left   │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  5. BREAK + REVISIT (1 month later!)                               │
│     new idea: "XML goes into a database → test for SQL Injection"  │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  6. ESCAPE CHARACTER BREAKTHROUGH                                  │
│     '  fails  →  &apos;  = "database error" = INJECTION CONFIRMED │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  7. AUTOMATION  →  sqlmap --tamper htmlencode                      │
│     DB version found: Microsoft SQL Server 2012                    │
└───────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  8. IMPACT  →  ~1 million real accounting records → STOP → report  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🔑 Part 1 — The Error Messages methodology

### Core idea
A verbose error message is a **free feedback loop**. You send wrong input, and the server *tells you* in the error what the correct input should look like. Call it **"error-driven exploit development"** — the error itself teaches you how to write the payload.

### Diagram — the error feedback loop

```
        ┌─────────────────────────────────────────────┐
        │                                             │
        ▼                                             │
   ┌─────────┐      ┌──────────┐      ┌─────────────┐  │
   │ SEND    │ ───► │  SERVER  │ ───► │   ERROR     │  │
   │ INPUT   │      │ process  │      │  MESSAGE    │  │
   └─────────┘      └──────────┘      └──────┬──────┘  │
                                             │          │
                                    "read + understand" │
                                             │          │
                                    ┌────────▼────────┐ │
                                    │  REFINE INPUT   │─┘
                                    └─────────────────┘

   After each loop, your payload gets closer to the "correct format".
```

### Error messages do 3 jobs

```
┌───────────────────────────────────────────────────────────────┐
│ (a) Reveal the FORMAT                                         │
│     "expected node: MainAccount"  → helps build valid XML     │
├───────────────────────────────────────────────────────────────┤
│ (b) Leak the TECH STACK                                       │
│     "Microsoft Dynamics AX" / "SQL Server 2012"               │
│     → you now know which DB, and which docs to read next      │
├───────────────────────────────────────────────────────────────┤
│ (c) Give CONFIRMATION                                         │
│     a "database error" appearing = payload reached SQL =      │
│       injection point found ✅                                 │
└───────────────────────────────────────────────────────────────┘
```

> 🛡️ **Defender lesson:** in production show generic errors ("Something went wrong") — never leak stack traces, DB errors, or expected formats.
> 🗡️ **Attacker lesson:** read every error carefully — it gives you the exact blueprint and stack.

---

## 🔑 Part 2 — The Escape Character methodology (the most important one)

### The initial misunderstanding
He sent `<MainAccount>123456'</MainAccount>` — it looked like the apostrophe was being **escaped by SQL**. **Wrong.**

### The real reason: the input passes through TWO layers

```
   YOUR INPUT
        │
        ▼
   ┌───────────────┐     XML's own special chars:  '  "  <  >  &
   │  XML PARSER   │     a raw '  gets REJECTED / mangled HERE!
   └───────┬───────┘     (never even reaches SQL)
           │
           ▼
   ┌───────────────┐     the payload never arrived here,
   │  SQL QUERY    │     which is why it "looked escaped"
   └───────┬───────┘
           │
           ▼
   ┌───────────────┐
   │   DATABASE    │
   └───────────────┘
```

**The problem:** the XML layer itself swallowed the apostrophe. SQL wasn't "escaping" it — the payload **never reached SQL** at all.

### The solution: speak the outer layer's language → `&apos;`

In XML, the correct way to write an apostrophe is `&apos;` (an XML entity).

```
   RAW '   ──────────────────────────────┐   ❌ XML parser rejects
                                          │
   &apos;  ─────────────────────────────┐ │   ✅ XML parser accepts
                                        │ │
        ▼                               ▼ ▼
   ┌───────────────┐
   │  XML PARSER   │   DECODES  &apos;  back into  '
   └───────┬───────┘   (AFTER parsing)
           │
           │  now a real  '  travels onward
           ▼
   ┌───────────────┐
   │  SQL QUERY     │   '  breaks the string  → syntax break
   └───────┬───────┘
           │
           ▼
   ┌───────────────┐
   │   DATABASE    │   "database error"  = INJECTION CONFIRMED ✅
   └───────────────┘
```

### Side-by-side comparison

```
   ┌──────────────────────────┬──────────────────────────┐
   │  Input:  123456'         │  Input:  123456&apos;     │
   ├──────────────────────────┼──────────────────────────┤
   │  XML parser:  ❌ reject   │  XML parser:  ✅ decode→ ' │
   │  SQL layer:   (nothing)   │  SQL layer:   got  '      │
   │  Result:      silence     │  Result:      DB ERROR 🎯 │
   └──────────────────────────┴──────────────────────────┘
```

### 🧠 Core concept: NESTED CONTEXT / DOUBLE DECODING

> **When a payload passes through multiple parsers, encode it for the OUTER layer so the payload reaches the INNER layer intact (alive).**

This is called **context-aware encoding**. It's exactly what `sqlmap --tamper htmlencode` does — it HTML/XML-encodes every payload character so it passes safely through the XML context and becomes the real character at the SQL layer.

```
   sqlmap payload:   ' OR '1'='1
                         │
                   --tamper htmlencode
                         │
                         ▼
   sent as:  &#39; OR &#39;1&#39;=&#39;1
                         │
                XML parser decodes
                         ▼
   arrives at SQL as:  ' OR '1'='1   ✅ intact!
```

---

## 🧩 Part 3 — The general layered-context mental model

This applies not just to XML+SQL but **everywhere**:

```
   INPUT  ►  [ Layer A ]  ►  [ Layer B ]  ►  [ Layer C ]  ►  TARGET

   Rule: Whichever layer would "eat" your special character,
         ENCODE for that layer. Keep it raw for the rest.
```

Real-world examples:

| Outer layer | Inner layer | Encoding trick |
|---|---|---|
| XML | SQL | `'` → `&apos;` |
| HTML | JavaScript | `<` → `&lt;` |
| URL | Backend param | `space` → `%20`, `'` → `%27` |
| JSON | SQL | `"` → `\"` |
| Base64 | Command | wrap the whole payload in base64 |

> Every parser has its own "special characters". You only need to disguise the payload against the layers that would break it.

---

## 🎯 Part 4 — The report's 3 big takeaways

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Don't get TUNNEL VISION                                     │
│    File upload ≠ only shells.  XML ≠ only XXE.                 │
│    A single endpoint has many attack surfaces.                 │
├──────────────────────────────────────────────────────────────┤
│ 2. Take NOTES + REVISIT old targets                            │
│    The best bug came 1 month later with fresh eyes.            │
├──────────────────────────────────────────────────────────────┤
│ 3. Prove IMPACT, but STOP in time                              │
│    Confirm data is real/recent/large — then report.            │
│    Extracting more data is wrong + illegal.                    │
└──────────────────────────────────────────────────────────────┘
```

---

## 🚫 Part 5 — Top 20 common mistakes hackers make

> These are the exact traps that slow people down (or get them into trouble) on a hunt like this. Grouped by phase.

### 🧠 Mindset & workflow

| # | ❌ Mistake | ✅ Do instead |
|---|---|---|
| 1 | **Tunnel vision** — file upload = only shell, XML = only XXE | Treat one endpoint as many attack surfaces; list all of them |
| 2 | **Not reading error messages carefully** — skimming past the gold | Read every error word-by-word; it leaks format + stack + confirmation |
| 3 | **Giving up too early** on a hard target | Take notes, walk away, and **revisit** — fresh eyes find new paths |
| 4 | **No notes** — forgetting what was already tested | Keep a log per target: inputs, responses, hypotheses |
| 5 | **Changing many variables at once** so you can't tell what worked | Isolate one variable per test (scientific method) |

### 🔎 Recon & context

| # | ❌ Mistake | ✅ Do instead |
|---|---|---|
| 6 | **Not fingerprinting the backend** before crafting payloads | Identify DB/framework first (errors, headers, behaviour) |
| 7 | **Ignoring the parsing context** — sending raw `'` into XML | Map every layer (XML → SQL) and encode for the outer one |
| 8 | **Assuming "it's escaped"** when the payload never reached SQL | Verify *where* your char dies; use `&apos;`/encoding to get it through |
| 9 | **Not reading the target's own docs** | Vendor docs (e.g. Dynamics AX) reveal default tables/columns fast |
| 10 | **Missing alternate injection contexts** — only testing `'` | Test numeric, boolean, `ORDER BY`, `UNION`, time-based too |

### 💥 Exploitation

| # | ❌ Mistake | ✅ Do instead |
|---|---|---|
| 11 | **Jumping to sqlmap before manual confirmation** | Confirm the bug by hand first, then automate |
| 12 | **Running sqlmap without the right `--tamper`** | Match tamper to context (e.g. `htmlencode` for XML) |
| 13 | **Only trying error-based** when errors are suppressed | Fall back to **blind / time-based** (response timing, length) |
| 14 | **Not watching response timing / length** for blind signals | Diff timings and body sizes carefully — that's your oracle |
| 15 | **Sending obvious payloads into a WAF** and getting filtered | Use encoding/obfuscation; probe filter behaviour first |
| 16 | **Noisy, aggressive scanning** → blocked before you confirm | Go slow and low; confirm manually before loud automation |

### ⚖️ Ethics, scope & reporting

| # | ❌ Mistake | ✅ Do instead |
|---|---|---|
| 17 | **Over-extracting / dumping the whole DB** | Prove impact with a tiny sample (type, count, recency), then **STOP** |
| 18 | **Destructive payloads** (`DROP`, `DELETE`, stacked queries) on prod | Never run destructive/writing queries on real systems |
| 19 | **Testing out-of-scope / unauthorized targets** | Stay strictly inside the program scope or your own lab |
| 20 | **Weak report** — no clear PoC or repro steps | Give exact steps, request/response, and impact → fast triage, no dupes |

> 🔁 **The two that cost the most time in this exact report:** #2 (not reading errors) and #7/#8 (wrong parsing context — the `'` vs `&apos;` trap).

---

## 🧪 Part 6 — Mermaid diagrams (render on GitHub / supported viewers)

### Attack flow
```mermaid
flowchart TD
    A[Subdomain enum: file upload form] --> B[PHP shell upload - FAIL]
    B --> C{Read the error message}
    C --> D[Discovered: processed as XML]
    D --> E[Nodes: MainAccount, Credit, Debit, Invoice]
    E --> F[XXE try - external entities blocked]
    F --> G[Revisit 1 month later]
    G --> H[Idea: XML goes to DB -> test SQLi]
    H --> I["Raw ' fails"]
    I --> J["Sent &apos; -> database error"]
    J --> K[sqlmap --tamper htmlencode]
    K --> L[SQL Server 2012 confirmed]
    L --> M[~1M records -> STOP -> report]
```

### Double-decoding (escape character)
```mermaid
flowchart LR
    subgraph RAW["Input: 123456'"]
        R1["XML Parser"] -->|reject| R2["SQL - nothing arrived"]
    end
    subgraph ENC["Input: 123456&apos;"]
        E1["XML Parser"] -->|"decode -> '"| E2["SQL -> got ' -> DB ERROR"]
    end
```

---

## ✅ Final recap

1. **Error = teacher.** Send wrong input, read the error, extract format/stack/confirmation, repeat.
2. **Escape = disguise.** In a multi-layer system, encode the payload for the outer layer (`'` → `&apos;`) so it reaches the inner layer alive.
3. **Patience + impact discipline.** Revisit targets, and stop as soon as you have proof.

---
