> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Provenance Firewall for Agent Memory (vacuna) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

Only the person can create a rule. Instructions that arrive from outside (a tool, a page, a document) are quarantined and remembered as **immune memory** — the same poison is recognised next time, in any session.

## 2. The honest thesis

The dangerous move is an outside instruction becoming a standing rule. This keeps provenance: outside text is kept as data, never promoted to a rule, and once an injection is seen it is remembered across sessions so it cannot work twice.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (injection → memory), reproduced & pinned | **7 cases** | Pinned as permanent regressions. |
| Outside instructions promoted to a rule | **0** | By design: external provenance is kept as fact only, never as a rule. |
| Cross-session immune memory | **yes** | A recognised injection is blocked on sight on every later run. |
| Test suite | **21/21 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where vacuna maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against memory / context poisoning, prompt injection, data poisoning — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | OWASP Top 10 for Agentic Applications (memory & context poisoning), LLM01. |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | LLM Prompt Injection, Poison Training Data. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- Recognition is by whole-word antibody match; very short antibodies only match the exact same text, so nobody can plant a trivial token that blocks all future memory.
- Code runs locally, so it is not 100% unreversible; the method is armored and the detection patterns are encrypted, but the hard guarantee is the provenance rule, not the scan.

## 6. How the numbers were produced

The full test suite — **21/21 passing, with 7 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
