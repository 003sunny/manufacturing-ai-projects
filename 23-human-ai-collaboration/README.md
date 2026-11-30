# Project 23 — Human-AI Collaboration: Multi-Stakeholder Study & Assistant Design

Based on: Hoch et al., *Multi-Stakeholder Perspective on Human-AI Collaboration in Industry 5.0*,
in Soldatos (ed.), **Artificial Intelligence in Manufacturing**, Springer 2024, pp. 407–422.

## Goal

Talk to the people in one or more real factories, find out **what hurts** and **what they would
need from an AI assistant before they trust it**, and turn that into a **design brief** for an AI
assistant (which later becomes the spec for projects #15, #20, #22 or #28).

**Final output:** a short research report + a design brief you can show to a manufacturer
("here's what your team said, here's what the AI should do, here's how we'd measure success").

## The method from the book (what we copy)

| Step in the chapter | What they did | What we do |
|---|---|---|
| Use cases (§3) | 3 use cases: visual quality inspection, parameter optimisation, ergonomic risk | Pick 1–3 use cases at your factory (templates in the survey) |
| Stakeholder roles (§4) | Data protection officer, software scientist, data scientist, machine operator, production line manager | Same roles, adapted to a small Indian plant (owner, supervisor, operator, quality, maintenance, IT) |
| Pains survey (§5) | 2 questionnaires (managers vs operators), 18 people | [01-survey-questionnaire.md](01-survey-questionnaire.md) |
| Interviews (§6) | 14 interviews; each person splits **100 points** across 11 quality characteristics; asked for critical success factors | [02-interview-guide.md](02-interview-guide.md) |
| Teaming concept (§7) | "Big Five" team effectiveness: shared mental models, mutual trust, closed-loop communication | Teaming section in the interview guide and design brief |
| Results | Top shared pains: setup parameters, unplanned downtime, lost time, scrap, excess inventory. Top qualities: trustworthiness, functional suitability, reliability, security | Your own results in [03-analysis-workbook.xlsx](03-analysis-workbook.xlsx), compared with the book's |

## Deliverables in this folder

| File | Use |
|---|---|
| [00-consent-and-ethics.md](00-consent-and-ethics.md) | Read out / hand over before every survey or interview |
| [01-survey-questionnaire.md](01-survey-questionnaire.md) | Manager version + operator version (paste into Google Forms) |
| [02-interview-guide.md](02-interview-guide.md) | 30–40 min structured interview with the 100-point exercise |
| [03-analysis-workbook.xlsx](03-analysis-workbook.xlsx) | Enter responses; pain ranking and 100-point averages calculate automatically |
| [04-design-brief-template.md](04-design-brief-template.md) | Turn the findings into personas, features, guard-rails and success metrics |

## Plan (about 4 weeks, part-time)

| Week | Work | Done when |
|---|---|---|
| 1 | Find 1–3 factories (contacts, MSME cluster, industry association, LinkedIn). Pick use cases. Translate survey if needed (Hindi / Tamil / Marathi…) | At least one plant agrees; 8+ people lined up |
| 2 | Run the survey (aim: 10–20 responses, mix of managers and operators) | Responses entered in the workbook |
| 3 | Run 6–10 interviews across at least 4 roles | 100-point sheets and notes entered |
| 4 | Analyse, compare with the book, fill the design brief, write a 4–6 page report | Report + brief shared with the factory |

**No factory access yet?** Do a pilot: interview 3–5 people you know who work in or near
manufacturing (relatives, alumni, LinkedIn). Mark it clearly as a pilot in your report.

## Where Claude fits

- Translate and simplify questions for operators (plain language, local language).
- Summarise interview notes into themes (paste notes, ask for pains / needs / quotes / disagreements).
- Draft the personas and design brief from the workbook results.
- Later: the design brief becomes the system prompt, tool list and guard-rails for the assistant you build.

Remove names and anything identifying before pasting notes into any AI tool (see consent file).

## Success criteria for this project

- At least 10 survey responses and 6 interviews from at least 4 different roles
- A ranked list of pains per role and overall
- 100-point quality priorities per role, with where roles disagree
- A design brief with 3–5 AI features traced back to specific pains, each with a human override rule and a measurable success factor
