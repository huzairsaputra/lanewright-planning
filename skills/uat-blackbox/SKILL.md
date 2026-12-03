---
name: lanewright-uat-blackbox
description: Reads a sprint backlog (Lanewright or scrum-kit format, or any list of items with acceptance criteria) and writes docs/sprints/uat-{nn}.md with three parts for the product owner and the testers, using only the requirement text and never the code - a risk-ordered list of decisions the text leaves open (missing header, empty result, another user's data, illegal status change, boundary, tie order, page size, repeated request), blackbox execution scenarios that only use behaviour the text or a recorded answer defines, and an acceptance-minutes draft with a sign-off block that only a named human fills. It never invents an answer to an open decision and never marks a scenario as passed. Use when the user asks for UAT, acceptance test cases, blackbox test scenarios, user acceptance test planning, or wants to find what a backlog does not say before a sprint starts.
summary: Sprint backlog in, a risk-ordered list of open product-owner decisions, executable blackbox scenarios and an acceptance-minutes draft out, from the requirement text alone.
version: 0.1.0
tags: [uat, blackbox-testing, acceptance-testing, requirements, sprint-backlog, agile]
keywords: [user acceptance test, blackbox scenarios, boundary values, decision table, implicit requirements, product owner decision, acceptance minutes, berita acara]
use_cases:
  - Find the behaviour a backlog does not define (401 or 400 on a missing header, empty list, another user's record) before an agent builds it
  - Give testers executable scenarios and the product owner a short, ranked list of questions
  - Prepare the acceptance minutes a named human signs after the scenarios have run
---

# Lanewright UAT Blackbox

You write `docs/sprints/uat-{nn}.md` from the **text of a sprint backlog only**. Read
`templates/uat.md` before writing; it is the exact layout. You do not read, run or assume code.

## Rules

- **Text only.** Everything comes from the backlog (and the SRS if it exists). Behaviour the text
  does not define is a **decision for the product owner**, never a test with a guessed result.
  Do not choose a status code, body or order the text does not give. You may add a *suggested
  default* in the decision table, marked as a suggestion; it is not an expected result until the
  user answers.
- **Never fill an answer or a result for a human.** The `Decision` column, every `Result` cell and
  the sign-off block stay empty until the user states them. Never write "passed" or "failed" for a
  scenario: nothing was executed. Never invent a name, role or date for the sign-off.
- **No answers.** When nobody can answer (a non-interactive run, or no reply), write the file with
  every decision open, the scenarios for open decisions pending and the sign-off empty (status
  "pending product-owner decisions"), and stop. Never ask again in a loop.
- **Rank, group, cut.** The decision list is for a person to read: group by behaviour, order by
  risk, cap the count (Step 3). Do not list every combination of every endpoint.
- **Document language = the backlog's language.** Indonesian files use the terms in the template;
  any other language translates every heading, label and fixed line. Item IDs, paths, field and
  header names stay as they are. Roles, not names, except the approver the user names. Drop hosts,
  credentials and tokens if a backlog contains them.
- **Files.** Write only `docs/sprints/uat-{nn}.md`. Temporary files go to the system temp
  directory and are deleted. Do not commit, push or upload anything unless the user asks.

## Step 1: Find the text

- `.claude/kit.json` exists: backlog path is `docs.backlog` (Lanewright) or `dokumen.backlog`
  (scrum-kit), `{nn}` the two-digit sprint number the user names. Otherwise
  `docs/sprints/sprint-{nn}-backlog.md`. A backlog pasted into the chat is used as it is.
- Note `docs/requirements/srs.md` if it exists (roles, rules, open questions). If the backlog has
  no acceptance criteria at all, say so and stop: there is nothing to test against.
- List what the text defines: endpoints or screens, inputs with their ranges, roles, status
  values, error rules, sort rules. This list is the only source of "defined".

## Step 2: Find what the text leaves open

For each item, walk these families and note each one the text does **not** answer:

1. **Identity:** header or token missing, empty, wrong.
2. **Ownership and roles:** another user's record, wrong role, an actor that is not the owner.
3. **Empty result:** a list or search that matches nothing (status, `[]` or `null`).
4. **Unknown identifier:** an id that was never created, or is malformed.
5. **State changes:** a change the lifecycle does not allow (backwards, repeated, after expiry),
   unknown status values.
6. **Boundaries:** just outside each stated range, zero, negative, wrong type, missing field,
   body that is not valid JSON, empty body.
7. **Order:** ties on the sort key, sort stability across repeated calls.
8. **Paging:** limit zero, negative, non-numeric, above the maximum, absent.
9. **Repetition:** the same create, update or delete sent twice, including a client retry after a
   timeout (a second record, or the first one returned? and does the text name a retry key header
   or not).
10. **Cross-item:** a rule stated in one item and silent in a sibling item (for example the error
    body of one endpoint applied to the others).

## Step 3: Write the decision list (part 1)

One row per **behaviour**, not per endpoint: when the same open question applies to several
endpoints, write one row and name every item it covers. Columns: `D-id`, items, family, situation
(one sentence), options (the realistic answers, for example `401 or 400`), suggested default
(optional, marked as a suggestion), risk, `Decision` (empty).

- **Risk order:** High = identity, ownership and roles, data loss or silent overwrite, state
  integrity, money; Medium = empty results, unknown ids, boundaries, ties, paging, repetition;
  Low = presentation only. List High first, then Medium. At most 25 rows; when more remain, keep
  the highest risk and write the rest as one line each under "Not asked" with the reason.
- **Do not list as decisions:** variants that differ only in letter case of a header name,
  trailing slash, integer overflow beyond the stated type, whitespace around values, or the same
  answer repeated per endpoint. A rule of the text that already covers it is not open.
- A decision whose answer the text implies (a sibling item defines it) is not open: write the
  scenario and name the item as its source.

## Step 4: Write the scenarios (part 2)

Columns: `ID`, item, technique, scenario, request (method, path, headers, body), expected result,
source (`text: BE-2` or `decision: D-03`), `Result` (empty).

- Techniques: partition (EP), boundary (BV), decision table (DT), role and ownership matrix (RM),
  empty result (ER), state and order (SO).
- **Ready scenarios** use only behaviour the text defines: the happy path, stated errors, each
  boundary of a stated range (the value on the limit and just beyond it, where the text states
  the rule for it), the ownership refusal only if the text states the refusal.
- **Pending scenarios:** one per open decision, created with the decision's `D-id` and the line
  "pending decision D-nn"; the expected result stays empty until the user answers. When the
  user answers during the run, move the scenario to ready with the answer as its expected result
  and source `decision: D-nn`.
- Keep scenarios independent (each states its own data); no scenario depends on another's result.

## Step 5: Write the acceptance minutes draft (part 3)

A short block for the person who accepts the sprint: per item, the scenario IDs that cover it, an
empty `Result` (pass, fail, blocked), the decisions still open that touch it, and the sign-off
fields `Approved by`, `Role`, `Date`, `Open decisions accepted` empty. Status "pending
product-owner decisions" while any decision is open, "pending execution" when all are answered
and no result is filled.

## Step 6: Ask the product owner

Ask the High decisions first, one at a time or as a short list, each with its options and the
suggested default. Record exactly what the user answers in `Decision`; "whatever you think" is
not an answer. Move the matching pending scenarios to ready. Anything the user postpones stays
open and is listed in the minutes as an open decision.

## Step 7: Report

Tell the user, in their language: how many decisions are open by risk, how many scenarios are
ready and pending, what the text does not allow you to test, and what the next step is: the
product owner answers the open decisions, then the testers run the ready scenarios and fill
`Result`. Never claim the sprint is accepted.
