---
name: review-research
disable-model-invocation: true
description: >
  Review an ongoing research or development project from the standpoint of
  its objective, conceptual design, evidence, and remaining uncertainties.
  Use when the user wants to reassess the direction of a project rather than
  implement its next step.
# Recommended invocation: opus model, /effort high
---

# Review Research

The question is not whether the latest piece of work is correct in isolation,
but whether the current approach is a good way of achieving the intended
outcome. Read `rules/research-methodology.md`.

This is a review skill, not an implementation skill. It produces a
project-level assessment and, with the user's agreement, a revised plan.
Use the project's existing planning artifacts (for an analysis project,
`ANALYSIS_PLAN.md`); do not introduce a competing plan format.

## Step 1: Reconstruct the problem

Read the project description, instructions, current plan, and relevant
handoffs. Establish:

- The intended outcome and criteria for success
- Constraints, including things that must remain unchanged
- The provisional conceptual model: components, interfaces, data/control
  flow, and dependencies; distinguish established architecture from
  assumptions to be tested
- The design problems and knowledge questions that determine feasibility
- Which implementation choices are provisional rather than requirements

Use the user's existing statements of intent; ask only about consequential
ambiguities that cannot be resolved from the project materials.

## Step 2: Establish the state of knowledge

Read the relevant source and evidence records. For a large project, use
the architecture to select the necessary evidence rather than reading
every historical artifact. Consult relevant existing implementations and
current upstream work where available; distinguish current research from
the pinned versions used for execution.

For each major capability or premise, record what is established, by what
evidence, under what conditions, and what remains unknown. Pay particular
attention to the difference between isolated verification and integration,
and to conclusions based on inaccessible or unexamined inputs.
Check verification against requirements separately from validation
against intended use. Assess whether the methods support the claims:
distinguish exploratory observations from confirmation, consider
alternative explanations, controls, measurement validity and uncertainty,
and examine provenance, reproducibility, and independent corroboration
where appropriate. Allow contradictory observations to revise the model.

Review unexpected failures and workarounds. Distinguish detection,
containment, diagnosis, recovery, and prevention; determine whether each
consequential failure has actually been resolved, merely mitigated, or
accepted as a limitation. Evaluate unresolved causes in proportion to
consequence and recurrence. Investigate readily resolvable evidence gaps
within the available tools and scope; missing evidence is not a negative
result.

## Step 3: Assess the alternatives

Work from the objective and dependencies rather than the chronology of
the research:

- Which unknowns determine the feasibility of the intended outcome?
- Which investigations are necessary, and which are interesting but not
  necessary?
- Is the chosen level of abstraction appropriate? Could an existing
  interface, implementation, or simpler design satisfy the same requirements?
- Where can existing work be integrated or tested end to end?
- Which useful outcomes can proceed independently of unresolved questions?
- Which branches have diminishing returns, and what would justify reopening
  them if suspended?

Compare credible alternatives in terms of feasibility, evidence, complexity,
cost, and consequences of failure. Prioritize investigations by the expected
value of their information for decisions, considering uncertainty, downstream
dependencies, and the cost and risk of obtaining evidence. Qualitative
comparisons suffice unless meaningful quantitative estimates exist.
Do not favor an approach simply because substantial work has already been
invested in it.

## Step 4: Recommend the next work

Present a concise report organized around the objective and the major
capabilities, not the experiment numbers:

1. **Objective and conceptual model** — what the project is trying to do,
   and the relationships between its major components.
2. **Evidence and limitations** — established capabilities, unresolved
   dependencies, and consequential faults, with source references.
3. **Assessment of approaches** — continue, redirect, suspend, or integrate;
   explain why.
4. **Proposed plan** — dependency-ordered functional milestones, with the
   critical uncertainties and acceptance criteria made explicit.

For the next nontrivial investigation, specify the question, competing
explanations, discriminating evidence, decision affected, and stopping
condition. Distinguish task completion from result-dependent prerequisites;
make explicit which dependent tasks cannot proceed on a negative or
inconclusive result. Identify decisions requiring the user's guidance and
state the limits of the review.
Don't ask the user to choose between alternatives that the available evidence
already resolves.

## Step 5: Maintain continuity

Discuss consequential changes of direction with the user before implementing
them. Once agreed, revise the existing plan, preserve completed work and
its evidence, and record suspended branches and reopening conditions.
Keep the next action and unresolved faults readily discoverable by a
session without the current conversation. If there is no existing plan,
propose a concise one; for an analysis project, use the schema from
`/new-analysis-plan`. Follow the repository's policy on planning artifacts.

Do not implement the revised plan in this skill. If the project uses
`ANALYSIS_PLAN.md`, continue with `/new-analysis-implement`.

For evaluating whether the research guidance itself improves agent
behavior, see [Evaluation](references/evaluation.md). This is a separate
empirical question, not a required step of every project review.
