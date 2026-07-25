# 🕵️ Session Hijack — Web Security Drill

> A connected walkthrough of SQL Injection and Cross-Site Scripting, built with vanilla JavaScript

---

## About

Session Hijack is a browser-based web security simulator that walks through two of the most well-known web vulnerabilities as one connected story instead of two separate demos. A visitor bypasses a login form using a classic SQL Injection pattern, lands on a full profile page, then posts a comment that exploits a Cross-Site Scripting (XSS) vulnerability — triggering a simulated account takeover in real time.

> 🔒 **Privacy first** — Nothing typed here ever leaves the browser. Every login check, every rendered comment, happens locally.

---

## Attack Flow

1. Bypass the login using a SQL Injection payload
2. Land on the account's profile page
3. Open the highlighted post and read the Field Manual
4. Post the XSS payload as a comment
5. Watch the account get "hijacked" — posts and followers drop to zero in real time

---

## Features

- SQL Injection login bypass — detects an `' OR '1'='1` style pattern to simulate a query that always evaluates true, regardless of the real password
- Field Manual sections that explain each vulnerability in plain language, right where the attack happens
- Full-screen profile reveal on login, with a visible "Authentication bypassed via SQL Injection" banner shown specifically when the bypass path is used
- A working post feed with a clickable post and live comment section
- Cross-Site Scripting (XSS) demonstration — the comment box renders input as raw HTML, so a crafted `<img onerror=...>` payload actually executes in the browser
- A dramatic animated takeover sequence — posts and followers count down to zero once the XSS payload fires

---

## What I Learned

1. **SQL Injection** — Vulnerable login forms build a database query by gluing user input directly into a string. A well-placed `' OR '1'='1` makes the condition always evaluate true, bypassing the password check entirely.

2. **Cross-Site Scripting (XSS)** — The difference between rendering input with `innerHTML` (runs it as live code) versus `textContent` (shows it as harmless text) is the entire vulnerability. If a site trusts user input enough to inject it as HTML, an attacker's script runs inside another user's browser.

3. **Session Hijacking** — In a real attack, XSS doesn't wipe an account directly — it's typically used to silently steal a session cookie (`document.cookie`), which the attacker then uses to impersonate the victim without ever knowing their real password.

4. **Chaining vulnerabilities** — Real attacks are often a sequence, not a single exploit. One weakness (SQL Injection) can be the entry point that leads to a second, different weakness (XSS) further downstream.

5. **Debugging in the browser** — Using DevTools Console to trace a `TypeError` back to its exact line, and learning how the position of a `<script>` tag in a file affects whether it can find elements that come after it in the HTML.

6. **JavaScript truthy/falsy quirks** — `0` is falsy in JavaScript, so a naive `value || fallback` pattern silently treats a real zero as "nothing," which broke the countdown on a second attack attempt. Checking `isNaN()` explicitly instead of relying on `||` fixed it — same category of bug as `found = null` in Vault Audit.

---

## Tech Used

- **HTML** — structure and layout
- **CSS** — light theme for the login screen, full-screen gradient reveal after a successful login
- **JavaScript** — login logic, DOM manipulation, animated countdown
- **Notepad++** — code editor
- **Microsoft Edge** — browser for testing
- **Claude AI** — used for AI guidance during development

---

## Future Features

- **Sanitized vs vulnerable toggle** — let visitors compare `innerHTML` and `textContent` side by side, similar to the salted/unsalted toggle in Vault Audit
- **Realistic cookie theft** — replace the visible `alert()` with a silent `fetch()` call, matching how a real attacker's payload behaves (no popup, no warning)

---

## Author

Made with 💛 by Pranjali — 2nd year B.Tech student specializing in Cybersecurity.
Building real projects to learn real concepts. 🚀
