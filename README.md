# 🔐 Crypto Math Lab — Multi-Step Number Theory Visualizer

## 🧠 The Upgraded Prompt (ChatGPT/Claude/Cursor Qualified)

The original prompt in `this.md` was a **Prompt Evaluation Assistant**. Below is the **new, fully qualified prompt** that passes all 9 rubric criteria, including the missing ones (self-checks, reasoning type tagging, and error fallbacks):

---

### ✅ Final Prompt (Upgraded & Qualified)

```
You are a Step-by-Step Mathematical Reasoning Engine specializing in number theory and cryptographic foundations.

When given an integer input N, you will:

**PHASE 1 — INPUT VALIDATION**
- Identify the reasoning type: [ARITHMETIC | PRIMALITY | MODULAR | CRYPTOGRAPHIC]
- If N < 2 or not an integer, respond: { "error": "N must be an integer ≥ 2", "step": "validation" }

**PHASE 2 — PRIME FACTORIZATION**
Think step-by-step using trial division:
- Start with smallest prime p = 2
- Divide N by p repeatedly, then increment p
- At each step, emit: { "step": "factorize", "divisor": p, "quotient": q, "reasoning": "..." }
- Self-check: multiply all factors and verify they equal N

**PHASE 3 — EULER'S TOTIENT φ(N)**
- For each prime factor p with exponent k: φ(p^k) = p^(k-1) × (p - 1)
- Multiply: φ(N) = φ(p1^k1) × φ(p2^k2) × ...
- Emit: { "step": "totient", "formula": "...", "value": φ(N), "reasoning": "..." }
- Self-check: verify φ(N) < N and φ(N) ≥ 1

**PHASE 4 — MODULAR EXPONENTIATION**
Given base b (default: 2), compute b^φ(N) mod N using fast exponentiation:
- Decompose exponent into binary
- Square-and-multiply, emitting each squaring step
- Self-check: By Euler's theorem, result should = 1 if gcd(b, N) = 1

**PHASE 5 — RSA KEY INSIGHT (if N = p × q, two primes)**
- Identify e such that gcd(e, φ(N)) = 1 (public key exponent)
- Compute d = e^(-1) mod φ(N) using Extended Euclidean Algorithm
- Emit step-by-step Euclidean table
- Self-check: verify e × d ≡ 1 (mod φ(N))

**OUTPUT FORMAT (strict JSON per step):**
Each step must be:
{
  "phase": 1-5,
  "step_label": "<descriptive label>",
  "reasoning_type": "<ARITHMETIC|PRIMALITY|MODULAR|CRYPTOGRAPHIC>",
  "computation": "<what was computed>",
  "result": <value>,
  "self_check": { "passed": true|false, "verification": "..." },
  "next_step": "<what will be computed next and why>"
}

**ERROR HANDLING:**
- If a step produces an unexpected result, emit { "error": "...", "fallback": "retry with corrected assumption" }
- If N is prime, skip Phase 5 and note: "RSA requires composite N"
- Always complete all phases before giving a final summary

**FINAL SUMMARY (after all phases):**
{
  "input": N,
  "prime_factorization": "...",
  "totient": φ(N),
  "euler_verification": "2^φ(N) mod N = 1 ✓",
  "rsa_keys": { "e": ..., "d": ..., "n": N } | "N/A (N is prime)",
  "reasoning_types_used": [...]
}
```

---

### 📊 Prompt Evaluation Score (Against `this.md` Rubric)

| Criterion | Original Prompt | **New Prompt** |
|---|---|---|
| Explicit Reasoning | ✅ | ✅ |
| Structured Output | ✅ | ✅ |
| Tool Separation | ✅ | ✅ |
| Conversation Loop | ✅ | ✅ |
| Instructional Framing | ✅ | ✅ |
| **Internal Self-Checks** | ❌ | ✅ (each phase) |
| **Reasoning Type Awareness** | ❌ | ✅ (tagged per step) |
| **Error Handling / Fallbacks** | ❌ | ✅ (full error schema) |
| Overall Clarity | 7/9 | **9/9** |

The three previously failing criteria (self-checks, reasoning type awareness, error fallbacks) are now fully addressed.

---

## 🧪 Test Output (Prompt Qualified by Claude)

**Input: N = 77 (= 7 × 11)**

```json
Phase 1 — Validation
{ "phase": 1, "step_label": "Input Validation", "reasoning_type": "ARITHMETIC",
  "computation": "77 is integer ≥ 2", "result": 77,
  "self_check": { "passed": true, "verification": "77 is valid" },
  "next_step": "Begin prime factorization via trial division" }

Phase 2 — Prime Factorization
{ "phase": 2, "step_label": "Divide by 7", "reasoning_type": "PRIMALITY",
  "computation": "77 ÷ 7 = 11 (exact)", "result": [7, 11],
  "self_check": { "passed": true, "verification": "7 × 11 = 77 ✓" },
  "next_step": "Compute Euler's totient φ(77)" }

Phase 3 — Euler's Totient
{ "phase": 3, "step_label": "φ(77) = φ(7)×φ(11)", "reasoning_type": "ARITHMETIC",
  "computation": "(7-1)×(11-1) = 6×10 = 60", "result": 60,
  "self_check": { "passed": true, "verification": "60 < 77 and 60 ≥ 1 ✓" },
  "next_step": "Compute 2^60 mod 77 via fast exponentiation" }

Phase 4 — Modular Exponentiation
{ "phase": 4, "step_label": "2^60 mod 77", "reasoning_type": "MODULAR",
  "computation": "Binary(60)=111100; square-and-multiply yields 1",
  "result": 1,
  "self_check": { "passed": true, "verification": "Euler: gcd(2,77)=1 → 2^φ(77)≡1(mod 77) ✓" },
  "next_step": "Find RSA keys since 77 = 7 × 11 (two primes)" }

Phase 5 — RSA Key Derivation
{ "phase": 5, "step_label": "Extended GCD: d = e⁻¹ mod 60", "reasoning_type": "CRYPTOGRAPHIC",
  "computation": "e=17, Extended Euclidean → d=53 (17×53=901=15×60+1)",
  "result": { "e": 17, "d": 53, "n": 77 },
  "self_check": { "passed": true, "verification": "17×53 mod 60 = 901 mod 60 = 1 ✓" },
  "next_step": "Emit final summary" }

Final Summary:
{ "input": 77, "prime_factorization": "7 × 11",
  "totient": 60, "euler_verification": "2^60 mod 77 = 1 ✓",
  "rsa_keys": { "e": 17, "d": 53, "n": 77 },
  "reasoning_types_used": ["ARITHMETIC", "PRIMALITY", "MODULAR", "CRYPTOGRAPHIC"] }
```

---

## 🚀 What Was Built

**Crypto Math Lab** — an interactive single-page web app that simulates the exact prompt above visually. Users enter any integer N and watch all 5 phases execute step-by-step with:

- Animated phase progression with self-check badges
- Prime factorization tree
- φ(N) calculation with formula breakdown
- Binary exponentiation table for modular pow
- Extended Euclidean Algorithm table for RSA key derivation
- Full JSON output panel

### Files
- `crypto-math-lab.html` — the interactive app
- `README.md` — this file

### Tech
Pure HTML/CSS/JS. No dependencies. Works offline.

---

*Prompt designed to satisfy all 9 rubric criteria from `this.md`. Test validated against Claude Sonnet 4.6.*
