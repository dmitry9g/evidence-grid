---
name: evidence-grid
description: Verify multi-step work, find regressions from retained evidence, and prove delivery to the intended consumer. Use after a change, failure, handoff, or readiness claim.
version: 8.2.1
---

# Evidence Grid v8.2.1

Evidence Grid is a task-agnostic verification workflow, not an automatic test runner or a new permission gate. Use the existing roadmap, evidence records and test suite. Run only checks already within scope. A workflow recommendation is not permission to spend, deploy, make external calls or retry a live action.

## Before work

- Record the intended result and consumer, ordinary entry point, exact candidate and fixture identity, and relevant environment and limits. Scan the available skill roster for task fit; note unavailable requirements and distinguish selecting a skill from using it.
- Identify the most important affected behaviors that already worked, including downstream delivery. Use paired positive and known-failure checks on disposable state, with substitutes only at the external boundary. Recheck remaining time before time-sensitive steps; preserve cleanup time. Justify inapplicable checks.
- **v8.2.1 pilot: name the assumption most likely to kill the plan.** In the existing roadmap entry, write the assumption, the cheapest check that could disprove it, and the result that would stop or change the approach. Inconclusive evidence is not disproof. Use an already-scoped check rather than adding a permission step.

## Verify the result the consumer actually receives

Follow the relevant boundaries, not every conceivable stage: input acceptance, dependencies, processing, output selection, evidence binding where relevant, review, and delivery. Pin the evidence a decision actually depends on. At resume, handoff or before reusing that decision, preserve it if those dependencies are current; mark it **stale** if a material dependency changed and **unknown** if it cannot be verified. Recheck only the affected scope. Never reuse old permissions or state as new authorization.

In the existing Grid row record the check ID, revision and input identity, route (live or offline), expected result, observed result, intended consumer, last verified boundary and evidence. Use **proved**, **failed**, **blocked**, **not reached** or **unknown**. Keep preservation status separate (**preserved**, **regressed**, or **unverified**). A missing trace is not proof that a stage did not run. A successful internal readback is not proof that a recipient can reopen the delivered artifact. An offline pass is not a live pass. Test changed human steps in the ordinary interface with dummy values; verify the person can tell what to do unaided. Record justified exclusions.

## Diagnose suspected regression

1. **Find the last verified comparable pass.** Start from the failure record. Search linked evidence newest first within scope. Prefer the same entry point, consumer, input shape and relevant conditions. Pin the selected evidence and explain why any newer candidate does not qualify. If the evidence is missing or incomparable, record **baseline unverified**.
2. **Align the boundaries.** Record the last shared confirmed boundary and the first observed material divergence with evidence for both runs. Compare what the producer emitted with what the downstream consumer received. A difference is a lead, not a proven cause.
3. **Choose the smallest discriminating check.** Use comparable fixtures and the ordinary route on disposable state. State the leading explanation, the variable to change, and the predicted observation that would refute it. If no matched baseline exists, name the smallest authorized way to establish one; do not present it as historical evidence.
4. **Close only what was proved.** For an authorized fix, show working passes, broken fails for the same reason, repaired passes; verify the affected consumer and a nearby unchanged positive control. Use an independent check of the exact candidate, with a withheld variation and expected outcome declared in advance when practical. If the evidence does not isolate the cause, mark unresolved rather than patching speculatively or rerunning everything.
5. **v8.2.1 pilot: retain the lesson after a confirmed failure.** In that same row, link the evidence, state one reusable rule, and link the focused regression test or sanitized fixture that would catch it. Reuse it when the affected behavior changes. Do not copy old job data, authority or assumptions into a new run. At handoff, note whether the lesson avoided repeat diagnosis or whether the assumption check rejected a bad approach earlier.

## Minimal row

| Check / exact revision / fixture | Expected | Observed and evidence | Route / consumer / last confirmed boundary | Verdict / preservation | Baseline, first difference, smallest test, or next action |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## Synthetic example

A document export looks correct inside the producing app but the recipient opens a copy missing its last section. Before changing the renderer, ask whether the first assumption to test is that both interfaces read the same artifact. Compare the latest confirmed prior delivery with the failed delivery; do not choose a newer internal-only readback as the baseline. Check whether the manifest references the exact export the recipient reopened. If the failure is confirmed, retain a sanitized fixture that compares the whole reopened document, not just the renderer's return status. This test proves only the route it exercised.
