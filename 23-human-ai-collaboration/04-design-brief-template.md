# AI Assistant Design Brief — [Factory / Plant name, use case]

Fill this in from `03-analysis-workbook.xlsx` and your interview notes. Every feature must trace
back to a **pain** (survey/interview) and forward to a **success factor** (something you can measure).
This brief becomes the spec for the assistant you build next (projects #15, #20, #22 or #28).

**Study basis:** __ survey responses · __ interviews · roles covered: ______ · dates: ______

---

## 1. Top pains (from the workbook "Pain summary" sheet)

| Rank | Pain | Avg score (1–5) | Managers | Operators | Example story / quote |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

Compared with the book (setup parameters, downtime, lost time, scrap, inventory): **same / different because…**

## 2. Personas (one per main role, 2–4 in total)

> **[Name, e.g. "Ravi — press operator, 6 years"]**
> - Daily job:
> - Biggest pain:
> - How they get help today:
> - Preferred channel (voice / screen / WhatsApp / alert):
> - Language & literacy notes:
> - Trust builders: · Trust breakers:
> - Quote: "…"

## 3. Quality priorities (from the "Quality priorities (100-pt)" sheet)

| Quality | Operators | Managers | Technical | Overall | Book's finding |
|---|---|---|---|---|---|
| Top 1 | | | | | Trustworthiness |
| Top 2 | | | | | Functional suitability |
| Top 3 | | | | | Reliability / security |

**Where roles disagree, and how the design handles it:** ______

## 4. Features (3–5 max)

| # | Feature | Pain it solves | Who uses it | What the AI does | What the human does | Success factor (target) |
|---|---|---|---|---|---|---|
| F1 | e.g. Defect explainer | P04 scrap | Operator | Flags likely cause + confidence | Accepts / corrects | Scrap –20% in 3 months |
| F2 | | | | | | |
| F3 | | | | | | |

## 5. Human-AI teaming rules (book §7)

**Shared mental model** — what both sides can always see
- The AI always knows: (current order, machine state, shift, material lot…)
- The human always sees: (what the AI is watching, its confidence, why it suggested something)

**Mutual trust**
- The AI shows its confidence and says "I don't know" below __%.
- First 2–4 weeks: advise-only mode, with every suggestion logged and reviewed.
- Trust breakers to avoid (from interviews): ______

**Closed-loop communication**
- Every alert needs an acknowledgement: ✔ done · ✖ rejected (+ reason) · ⏸ later
- Corrections are confirmed back ("Got it — marked as flash, not short shot") and used to retrain.

## 6. Guard-rails & human control

| Action | AI may do it alone? | Needs approval from |
|---|---|---|
| Show information / answer questions | Yes | — |
| Suggest a parameter change | Yes (suggest only) | Operator applies it |
| Change a machine parameter | **No** | Operator + supervisor |
| Stop a machine | Only for a serious safety risk, if E4 support was high | Logged; supervisor reviews |
| Store worker video / posture data | No video stored; scores only | Management + worker consent |

## 7. Data & integration

| Data needed | Exists today? (survey C4) | Source | Gap / effort |
|---|---|---|---|
| | | | |

## 8. Success metrics (from interview critical success factors)

| Metric | Baseline today | Target | How measured | Review date |
|---|---|---|---|---|
| Scrap % | | | | |
| Unplanned downtime (h/week) | | | | |
| Time to detect a deviation | | | | |
| Setup time | | | | |
| Operator adoption (% suggestions acknowledged) | — | >80% | App log | |
| Operator trust score (repeat E1–E5) | | | Re-survey | |

## 9. Risks & open questions
- Bias / fairness (e.g. ergonomics model works worse for some body types?) — book's future-work point
- Job-loss fear (survey D4) → communication and upskilling plan
- ______

## 10. Next step
Build a pilot of feature F1 as project #__ ; review with participants who said yes to Q19.
