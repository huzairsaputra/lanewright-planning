# Lanewright UAT Blackbox

Free agent skill (1.0.0). Reads a sprint backlog and writes `docs/sprints/uat-{nn}.md`, from
the requirement text alone and never from the code: what the backlog leaves open, the scenarios
that can run today, and the acceptance minutes a named person signs afterwards.

- Works on backlogs from Lanewright Sprint Planner or written by hand, in the Lanewright or the
  scrum-kit format, or any list of items with acceptance criteria.
- **Part 1, decisions for the product owner:** one row per behaviour the text does not define
  (a missing or empty user header, an empty result, another user's record, an illegal status
  change, a boundary, tie order, page size, a repeated request), ordered by risk, at most 25 rows.
  Noise (header name case, trailing slash, integer overflow, whitespace) goes to "Not asked".
- **Part 2, scenarios:** ready scenarios use only behaviour the text defines; one pending scenario
  per open decision stays empty until the product owner answers.
- **Part 3, acceptance minutes (draft):** per item, the scenarios, an empty result and a sign-off
  block that only a named human fills.
- It never invents an answer to an open decision, never marks a scenario as passed, and never
  fills the sign-off. With nobody to answer, every decision stays open.

Try: "Run Lanewright UAT Blackbox on sprint 01".

Runs beside the pipeline **Intake → SRS → Sprint Planner → Backlog Check**: use it on an approved
backlog, before or while the sprint runs. It does not replace Backlog Check, which checks that the
backlog is ready, nor the tests the sprint writes.

Status: first release, 1.0.0. A design check on two synthetic backlogs found every planted open requirement, with
fewer rows than a general blackbox method prompt; it is not a validation (see the research notes
in the author's repository when published).

MIT licensed. Copyright (c) 2026 Huzair Saputra.
