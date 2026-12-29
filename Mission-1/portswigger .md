# PortSwigger 30-din To-Do List

**Start date:** ____________  **Labs done:** ____ / 238

Target: saare Apprentice + Practitioner labs (238). Expert labs (41) Month 2 mein.
Lab counts PortSwigger ki "All labs" page se liye gaye hain (27 Dec 2026).

### Har lab ka rule (tick nahi karna, bas follow karna)
1. Pehle topic ka theory page padho.
2. Lab khud 30 min try karo, solution mat dekho.
3. Atke to hint/solution dekho, samjho kyun kaam kiya.
4. Lab reset karke bina dekhe dobara solve karo.
5. Notes mein 3 line: input kahan mila, server ne kya galti ki, defender kaise rokta.

> Jis lab ke description mein **"Burp Collaborator"** ya **"Burp Scanner"** likha ho, aur tumhare paas Burp Pro nahi hai, use neeche "Pro wale labs" list mein likh do aur aage badho.

---

## Week 1: Basics + Server-side shuru (41 labs)

### Day 1: Setup
- [ ] PortSwigger pe free account banaya
- [ ] Burp Suite Community install kiya
- [ ] Burp ka built-in browser khol ke ek request intercept ki
- [ ] HTTP basics padhe: request/response, GET vs POST, status codes, cookies
- [ ] Burp ke tabs dekhe: Proxy, Repeater, Intruder, Decoder
- [ ] Self-check: Repeater mein ek parameter badal ke response dekha

### Day 2: SQL injection (6)
- [ ] SQLi theory padhi
- [ ] 2 Apprentice labs
- [ ] 4 UNION attack labs

### Day 3: SQL injection (6)
- [ ] 4 "examining the database" labs
- [ ] 2 blind SQLi labs (conditional responses / errors)

### Day 4: SQL injection (6)
- [ ] Visible error-based lab
- [ ] 2 time delay labs
- [ ] 2 out-of-band labs (Pro chahiye, warna Pro list mein)
- [ ] Filter bypass (XML encoding) lab

### Day 5: Authentication (6)
- [ ] Authentication theory padhi
- [ ] 3 Apprentice labs
- [ ] 3 Practitioner labs (username enumeration, brute-force protection)

### Day 6: Authentication (6)
- [ ] Baaki 6 Practitioner labs (2FA logic, stay-logged-in cookie, password reset/change)

### Day 7: Path traversal + OS command injection (11)
- [ ] Path traversal: 6 labs
- [ ] OS command injection: 5 labs (out-of-band wale 2 ke liye Pro chahiye)
- [ ] **Week 1 self-check:** 3 random solved labs bina notes ke dobara kiye

---

## Week 2: Server-side complete (65 labs, total 106)

### Day 8: Business logic (7)
- [ ] 4 Apprentice labs
- [ ] 3 Practitioner labs

### Day 9: Business logic + Information disclosure (9)
- [ ] Business logic ke baaki 4 Practitioner labs
- [ ] Information disclosure: 5 labs

### Day 10: Access control (13)
- [ ] 9 Apprentice labs
- [ ] 4 Practitioner labs

### Day 11: File upload + Race conditions (8)
- [ ] File upload: 6 labs
- [ ] Race conditions: 2 labs

### Day 12: Race conditions + SSRF (8)
- [ ] Race conditions ke baaki 3 labs
- [ ] SSRF: 5 labs (blind out-of-band wale ke liye Pro chahiye)

### Day 13: XXE + NoSQL (10)
- [ ] XXE injection: 8 labs (blind out-of-band wale ke liye Pro chahiye)
- [ ] NoSQL injection: 2 Apprentice labs

### Day 14: NoSQL + API testing + Web cache deception (10)
- [ ] NoSQL injection ke baaki 2 labs
- [ ] API testing: 4 labs
- [ ] Web cache deception: 4 labs
- [ ] **Week 2 self-check:** 3 random solved labs bina notes ke dobara kiye

---

## Week 3: Client-side (56 labs, total 162)

### Day 15: XSS (9)
- [ ] XSS theory padhi (reflected, stored, DOM)
- [ ] Saare 9 Apprentice labs

### Day 16: XSS (8)
- [ ] DOM-based XSS Practitioner labs (4)
- [ ] Tags blocked / SVG / canonical link wale labs (4)

### Day 17: XSS (8)
- [ ] JavaScript string context labs (4)
- [ ] Exploitation labs: cookies, passwords, CSRF bypass (3)
- [ ] CSP dangling markup lab (1)

### Day 18: CSRF (6)
- [ ] CSRF theory padhi
- [ ] 1 Apprentice lab
- [ ] 5 token bypass labs

### Day 19: CSRF + CORS (7)
- [ ] 3 SameSite bypass labs
- [ ] 2 Referer validation labs
- [ ] CORS: 2 Apprentice labs

### Day 20: Clickjacking + WebSockets (8)
- [ ] Clickjacking: 5 labs
- [ ] WebSockets: 3 labs

### Day 21: DOM-based + MCP server vulnerabilities (10)
- [ ] DOM-based vulnerabilities: 5 labs
- [ ] MCP server vulnerabilities (naya topic): 5 labs
- [ ] **Week 3 self-check:** 3 random solved labs bina notes ke dobara kiye

---

## Week 4: Advanced (76 labs, total 238)

### Day 22: Web LLM attacks (7)
- [ ] Web LLM attacks theory padhi
- [ ] 7 labs (AI agents wale naye labs bhi)

### Day 23: SSTI + GraphQL (10)
- [ ] Server-side template injection: 5 labs
- [ ] GraphQL API: 5 labs

### Day 24: Insecure deserialization (7)
- [ ] 1 Apprentice lab
- [ ] 6 Practitioner labs

### Day 25: JWT + OAuth (11)
- [ ] JWT: 6 labs
- [ ] OAuth: 5 labs

### Day 26: Host header + Web cache poisoning (10)
- [ ] HTTP Host header attacks: 6 labs
- [ ] Web cache poisoning: 4 labs

### Day 27: Web cache poisoning + Prototype pollution (9)
- [ ] Web cache poisoning ke baaki 5 labs
- [ ] Prototype pollution: 4 client-side labs

### Day 28: Prototype pollution + Request smuggling (10)
- [ ] Prototype pollution ke baaki 5 labs (1 client-side + 4 server-side)
- [ ] Request smuggling theory padhi
- [ ] Request smuggling: 5 basic labs (CL.TE / TE.CL)

### Day 29: Request smuggling (10)
- [ ] Request smuggling ke baaki 10 labs (HTTP/2 wale atke to Month 2 mein daalo)

### Day 30: Final day
- [ ] Essential skills: 2 labs (Burp Scanner, Pro chahiye)
- [ ] Mystery lab challenge: 3 try kiye
- [ ] Pending labs poore kiye
- [ ] **Week 4 self-check:** 3 random solved labs bina notes ke dobara kiye

---

## Pro wale labs (baad mein)
Jo labs Burp Collaborator / Scanner ki wajah se chhode, yahan likho:
- [ ] ______________________
- [ ] ______________________
- [ ] ______________________
- [ ] ______________________
- [ ] ______________________

## Month 2
- [ ] 41 Expert labs
- [ ] Mystery labs regularly
- [ ] BSCP practice exam
- [ ] BSCP exam ki requirements certification page pe check ki
