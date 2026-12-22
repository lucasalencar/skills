---
name: decision-matrix
description: Build or revise a side-by-side decision matrix when comparing alternatives, exploring trade-offs, prioritizing criteria, or identifying blockers. Use for decision-oriented comparison tables in chat, documents, or spreadsheets. Skip simple factual lookup tables.
---

# Decision matrix

Make it easy to see which paths remain viable, where they differ most, and what evidence could change the decision.

## Frame the choice

- Start from the conversation and supplied material. Name the decision, scope and time horizon in one sentence. Separate confirmed requirements from assumptions and preferences. Ask only if a missing constraint would materially change the comparison and cannot be left open.
- Identify the distinct choices involved. If two technologies can work together, compare viable combinations. Split variants when they change a meaningful trade-off. Use stable labels such as A, B1, B2 and C across iterations.
- Keep a rejected path visible when it explains the decision. State the scope of the rejection and what would make it worth revisiting.

## Order the rows

**Priority measures how much a criterion matters. Color describes how an option performs on that criterion.** A basic requirement can eliminate an option even when it appears last.

Use the user's priorities first. Otherwise propose an order based on the consequences for this decision. Adapt these groups to the domain and omit empty groups.

1. **P1 — Strategic fit.** The most consequential differences, such as safety, policy, feasibility or the core user outcome.
2. **P2 — Adoption and operations.** Setup, everyday effort, ownership, maintenance and reuse.
3. **P3 — Future flexibility.** Longer-term opportunities and tie-breakers outside the immediate scope.
4. **Basic requirements.** Mandatory behaviors that normally do little to distinguish the options. Group these last. Give no bonus for simply meeting them.

Number criteria in descending priority. Avoid double-counting one consideration through multiple similar rows. Keep status and summary rows outside the numbering.

## Assess every option consistently

Define the same test for each option in a row, using the same timeframe and evidence standard. Pair each rating with a short, concrete reason. Use the following legend unless the user supplies another.

- 🟢 **Strong advantage** — A meaningful benefit relative to the alternatives or the current baseline.
- 🟡 **Trade-off** — A known cost, risk or limitation that is acceptable within scope.
- ⚪ **To validate** — Evidence is missing. Say what to verify. Missing evidence alone cannot justify exclusion.
- 🔴 **Blocker** — A specific requirement cannot be met within scope. Name the unmet requirement and its consequence.
- Plain text — Descriptive facts, an ordinary requirement met, or an explained non-applicable case.

Mark the exact blocking cell red and point to that criterion in the option's red status. Every red criterion must explain an exclusion, and every exclusion must have a red criterion. Keep unrelated cells rated on their own merits. Use ⚪ for options still under consideration. Distinguish the user's decisions from your proposed assessments.

## Present the comparison

Default to a compact Markdown table in the user's language, or match the existing artifact. Put one option per column, a status row first, and a single legend nearby. Keep cells short enough to scan horizontally. Link evidence beside the matrix when useful. Move detailed reasoning below it.

Example for a pilot that requires offline access by launch and values fast onboarding.

| Criterion | A · Local app | B · Hosted app | C · Hybrid app |
| --- | --- | --- | --- |
| Pilot status | ⚪ Under consideration | 🔴 Excluded — see 3 | ⚪ Under consideration |
| 1. P1 · Onboarding | 🟡 Each laptop needs installation | 🟢 Open a URL | 🟢 Open a URL |
| 2. P2 · Updates | 🟡 Team distributes releases | 🟢 Central deployment | 🟡 Team maintains a local cache |
| 3. Basic · Offline access | Works offline | 🔴 Requires a live connection at launch | ⚪ Test after disconnecting |

Close with the most consequential differences among viable options and the smallest checks that could change the choice. For decision support, leave the choice open. If asked for a recommendation, explain which priorities drive it and what could reverse it. Avoid counting green cells or inventing numerical weights. A blocker cannot be offset by lower-priority advantages.

## Revise and verify

- When evidence changes, reassess every affected option under the same test. Remove stale exclusions from the status, rationale, diagrams and summaries. Preserve user edits, stable option IDs and unrelated judgments.
- If an editable spreadsheet is requested, keep the same order, ratings and reasons. Wrap text, freeze the header, preserve manual formatting and reserve space for per-option notes. Keep requested companion artifacts in sync and check the saved matrix against the source.
- Before delivery, check that each column answers the same question, all unknowns are explicit and no proposed ranking has become an agreed decision.
