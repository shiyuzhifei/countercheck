## Track

**SPARK — Ideathon.** A proposal, not a prototype.

## The problem

Community pharmacies are where most people go first for small problems: a cough, a stomach upset, a rash that will not settle. The visit is three minutes long, unstructured, and usually ends with a product and nothing written down.

Two failures repeat. Red flags get missed under time pressure: a 2026 simulated-client study in BMJ Open found that about three quarters of pharmacy self-care counsellors did not immediately refer clients presenting with red-flag gastrointestinal symptoms. And even when referral is advised, patients often do not follow through, because the warning signs were said once, aloud, and are gone by the time they reach the bus stop.

Education and access are not the bottleneck here. Structure is. The safety sequence that guidance assumes (identify the likely problem, ask what serious conditions must not be missed, then decide) is improvised at the counter, every time, by a person with a queue in front of them.

## The idea

Countercheck is a 90-second safety net used at the counter with the pharmacist, not instead of them. Four steps:

1. **Intake.** Eight to twelve questions, chosen by complaint (stomach, cough, skin, pain, eye, urinary). Tap or speak, on a tablet, by patient or pharmacist.
2. **Red-flag check.** A deterministic, versioned rule set built from published guidance names the flags that fired, each with its source. No score, no black box.
3. **Summary.** The model's only job is to rewrite the structured answers and the triggered rules into one short paragraph for the pharmacist and a plain-language version for the patient.
4. **Care card.** The patient leaves with a card: what this probably is, what to do now, when to return, and the exact signs that mean go to a doctor today.

The design rule is the whole idea: **the model never decides a red flag.** Safety logic lives in a readable rule file with a version and a citation per row. The pharmacist sees which rule fired. A clean screen never means "no need to worry"; the screen is additive.

## What we would build

An offline-first tablet app with six complaints, a rule book for each, and a printable or textable care card generated from the same structured intake the pharmacist saw. Local log by default, explicit export, no cloud dependency.

The prototype is not part of this track. The deliverable is the proposal PDF attached to this project: problem, evidence, architecture, eight-week pilot plan, metrics, risks.

## Feasibility

- Hardware: one Android tablet or a phone the pharmacy already owns.
- Software: offline web app, six complaints at launch, rules as a plain file.
- Validation before any pilot: a 40-vignette set written by a pharmacist, blind-checked against the rules, including 12 red-flag cases.
- Pilot: two weeks in one pharmacy, 50 real consultations with consent.

## How we would know it worked

| Metric | Target |
|---|---|
| Same-day referral on red-flag vignettes | ≥90% of red-flag cases named and referred |
| Time added per consultation | ≤60 seconds |
| Rule override rate | Recorded; above 30% means the rule is wrong, not the pharmacist |
| Patient recall of the return plan at one week | 4 of 5 patients name one "come back if" sign |

## Research and references

1. Self-care counselling for gastrointestinal symptoms in community pharmacies: a simulated client study. BMJ Open 2026;16(11):e126161.
2. 常见轻微病症健康管理专家共识（2025版）— expert consensus on common minor ailments, safety-first diagnostic sequence and red-flag identification.
3. Implementing a minor ailment service in community pharmacy practice — cluster randomised controlled trial. BMJ Quality & Safety 2020;29:921–930.
4. Evaluating community pharmacists' involvement in patient counselling and health education in Nairobi, Kenya. PLOS ONE 2025.
5. Patient-reported clinical outcomes one week after pharmacist consultation for minor ailments. Journal of Evaluation in Clinical Practice 2026.

Full citations with links are in the proposal PDF.

## Originality

- Rules are visible, versioned and sourced; the model only speaks.
- The patient card is generated from the same structured data the pharmacist sees, so the two cannot drift apart.
- Offline first and locally logged: a pharmacy with bad Wi-Fi loses nothing.

## Risks we are honest about

- **Automation bias:** a tidy screen can make a rushed consultation rush more. The interface never gives a clean bill of health.
- **Alert fatigue:** a rule that fires too often is worse than none. Override rate is a first-class metric.
- **Scope:** children under 12, pregnancy and complex comorbidities are sent to a clinician early; the tool is not built for them.
- **Evidence is indirect:** referral-completion data comes from other health systems; the pilot exists to test it here.

## Built with

`research` · `health systems` · `human factors` · `rules-as-code` · `proposal`

## Disclosure

This is an ideathon proposal prepared 18 December 2026 for FRONTIER//26. An AI coding agent was used to draft and format the document; every cited number was checked against the linked source. No code was submitted for this track and no prior project was reused.

## Files

- Proposal PDF: https://shiyuzhifei.github.io/countercheck/Countercheck-FRONTIER26-SPARK.pdf
- Live document: https://shiyuzhifei.github.io/countercheck/

