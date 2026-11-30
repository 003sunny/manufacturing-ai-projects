# Structured Interview Guide (30–40 min)

Follows the book's interview study (§6): explain the context, present a **scenario**, have the
person split **100 points** across quality characteristics, then ask for **critical success factors**.
Adds §7's teaming ideas: shared understanding, mutual trust, closed-loop communication.

Aim: 6–10 interviews covering at least 4 roles (operator, supervisor/manager, quality or
maintenance, owner or IT). Interview operators **without their manager present**.

**Bring:** consent sheet, printed scenario card, printed 100-point sheet, pen. (Coins or tokens
help for the 100-point exercise: give 20 coins worth 5 points each.)

---

## 0. Opening (2 min)
Read the consent text from `00-consent-and-ethics.md`. Record: participant ID, role, use case, date.

## 1. Their work (5 min)
1. Walk me through a normal shift. What do you do first?
2. What part of the job takes the most effort or causes the most stress?
3. When something goes wrong, who or what helps you? How long does it take?
4. Which decisions do you make yourself, and which need someone else's approval?

## 2. Pains in depth (5 min)
*(If they did the survey, start from their top pain.)*
5. Tell me about the last time [top pain] happened. What did it cost (time, money, scrap)?
6. What information would have helped you catch or fix it sooner?
7. Who else is affected when this happens?

## 3. Scenario (3 min)
Read the scenario card that matches their use case, then ask: *"What do you like, and what worries you?"*

> **Card A — Quality inspection:** A camera checks each part and marks it OK or Not-OK with the
> defect type. You double-check the Not-OK parts. If the AI is wrong, you correct it by tapping the
> screen, and it learns. It also suggests which machine setting probably caused the defect.

> **Card B — Machine setup / parameters:** The system watches the machine data and warns you
> *before* bad parts appear: "70% chance of short shots in the next 30 minutes, likely cause:
> melt temperature dropping. Suggest +5°C." You can accept, reject, or say why it's wrong.

> **Card C — Ergonomics / safety:** A camera tracks posture during setup and loading. If you
> spend too long bent or lifting, it alerts you and suggests rotating tasks with a colleague.
> Video is not stored, only posture scores.

> **Card D — Maintenance assistant:** You ask a chat/voice assistant "Alarm E-214 on press 3,
> what should I check?" It answers from the manuals and past repair records, and drafts the
> maintenance log for you.

## 4. 100-point exercise (8–10 min)
Hand over the sheet. *"Imagine this system is being built for your factory. You have 100 points.
Give more points to what matters most to you. You can give 0 to things that don't matter."*

| Code | Quality (say it in plain words) | Points |
|---|---|---|
| Q01 | **Functional suitability** — it does the job correctly and completely | |
| Q02 | **Performance** — fast answers, doesn't slow the machine or the line | |
| Q03 | **Compatibility** — works with our existing machines, ERP and software | |
| Q04 | **Usability** — easy to learn, works in my language, works with gloves / noise | |
| Q05 | **Reliability** — always available, doesn't crash, works offline | |
| Q06 | **Security** — data is safe, no outside access | |
| Q07 | **Maintainability** — easy to update and fix | |
| Q08 | **Portability** — easy to move to other machines, lines or plants | |
| Q09 | **Trustworthiness** — I can rely on its advice; it admits when it's unsure | |
| Q10 | **Explainability** — it tells me *why* | |
| Q11 | **Human control** — I can overrule it; it never acts without permission | |
| | **Total** | **100** |

Q01–Q08 are the 8 characteristics of ISO/IEC 25010:2011. Q09–Q11 are AI-specific. The book names
trustworthiness and explicability; "human control" is added here from the chapter's emphasis on
operators overruling the AI.

Then ask:
8. Why did you give the most points to [top item]?
9. Why did [lowest item] get so few?

*(The book found trustworthiness, functional suitability, reliability and security on top, and
portability, compatibility and maintainability at the bottom. People with the same role agreed
with each other, but priorities shifted by use case. Check whether your plant matches.)*

## 5. Critical success factors (5 min)
10. Six months after go-live, what would you **measure** to know it worked?
    *(Probe for numbers: scrap %, downtime hours, time to detect a problem, setup time, training time.)*
11. What would make you stop using it?

*(The book's interviewees named: faster production cycles, fewer faulty parts and scrap, and
spotting deviations sooner.)*

## 6. Teaming (5 min) — based on the book's §7 "Big Five"
**Shared mental model**
12. What should the AI always know about the current situation (order, material, shift, machine state)?
13. What should *you* always be able to see about what the AI is doing or thinking?

**Mutual trust**
14. What would the AI have to do in the first week for you to trust it? What would break that trust?
15. If the AI's advice causes a bad batch, who should be responsible?

**Closed-loop communication**
16. When the AI tells you something, how should you confirm you've seen it and what you did?
17. When you correct the AI, how would you like it to show it understood?

## 7. Close (2 min)
18. Anything I didn't ask that I should have?
19. Can I contact you later to show you a first design? (Yes / No)

---

## Note-taking template (one per interview)

```
ID:            Role:            Use case:         Date:
Top pains (in their words):
Key quote 1:
Key quote 2:
100 points: Q01__ Q02__ Q03__ Q04__ Q05__ Q06__ Q07__ Q08__ Q09__ Q10__ Q11__  (=100?)
Reason for top / bottom:
Success factors (with numbers if given):
Stop-using triggers:
Teaming — must-know / must-see / trust builders / trust breakers / feedback style:
Surprises:
```
