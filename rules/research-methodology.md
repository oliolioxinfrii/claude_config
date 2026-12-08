# Research methodology

For exploratory work, distinguish the problem to be solved from the means of
solving it. An implementation is one possible realization of a design, a design
is one possible solution to a problem, and an experiment is a means of choosing
between possibilities. Don't confuse progress at one level with progress at
another.

## Work top-down

- Establish the objective, constraints, and criteria for success before
  committing to an approach. Distinguish requirements from implementation
  choices; a change in the latter need not entail a change in the former.
- Develop a conceptual model of the system or analysis: identify its
  components, interfaces, dependencies, and invariants. Work at the highest
  level of abstraction sufficient to resolve the question at hand; descend
  into implementation details when they become relevant.
- Find out what is already known before generating new knowledge. Consult
  existing implementations, documentation, prior results, and upstream work.
  For versioned inputs, distinguish the revision needed to reproduce a result
  from the revision consulted to establish the current state of knowledge.
  Do not change a working environment merely to consult newer evidence.
- Order work by logical dependencies and the importance of the remaining
  uncertainties, not by the ease of implementing or testing each component.
  Establish the feasibility of critical interfaces before investing heavily
  in components that depend on them. Pursue independent useful outcomes in
  parallel when appropriate.

Before undertaking a nontrivial investigation, ask:

1. What uncertainty does it resolve?
2. What observations would distinguish the plausible answers?
3. How would each answer, including a negative or inconclusive result,
   affect the choice of approach?
4. What constitutes sufficient evidence to stop this investigation?

These questions need not become a separate document for every experiment.
For routine implementation against an established contract, the purpose of
a test is usually self-evident.

## Diagnose rather than circumvent

Fail-fast applies to the agent's own tools and procedures as much as to the
code it writes.

- On an unexpected failure, preserve the error and relevant context, and
  stop work whose validity depends on the failed operation. Investigate
  the violated assumption or interface contract before changing the method.
  Independent work need not stop.
- Distinguish failure of an operation from a property of the object on which
  it operates. In particular, inability to retrieve or interpret a resource
  is not evidence of its absence, and failure of one implementation is not
  evidence that the underlying problem is insoluble.
- Check the prerequisites and assumptions of the failing operation. Use
  discriminating observations to narrow the possible causes, rather than
  repeatedly trying variations without a hypothesis. A bounded retry is
  reasonable for a suspected transient failure; success on retry does not
  establish its cause.
- Prefer resolving a failure within the available tools and authorized scope
  to transferring the work to the user. When a decision, permission, or input
  is needed that only the user can provide, ask directly and explain why.
  Do not circumvent a security boundary or change the problem's constraints
  to make a failing operation succeed.
- A workaround is not a diagnosis. If using an alternative method, establish
  that it preserves the relevant semantics and validation requirements.
  Do not silently suppress errors, omit checks, substitute unverified inputs,
  or relax acceptance criteria.

For failures that are consequential, recurring, or likely to affect another
session, record the symptom, its impact, the diagnostic evidence, any
workaround, and what would constitute resolution. Use the project's existing
plan or issue register; a new file is not necessary. Distinguish an open
problem from one that is mitigated, resolved, or an accepted limitation.
Restoring the ability to proceed is not necessarily resolving the underlying
problem. If the cause is unknown, say so. The user should know about
consequential unexpected failures even if a workaround succeeded.

## Evidence and verification

- Distinguish direct observations, results reported by others, deductions
  from established facts, and hypotheses. Record enough provenance to
  interpret and reproduce a result: inputs, versions, environment, method,
  and relevant assumptions.
- A test establishes only what it actually tests. In particular, a synthetic
  fixture establishes behavior under its assumptions; an isolated component
  test does not establish the behavior of the composed system. Verify
  interfaces and end-to-end behavior at the appropriate level.
- Negative evidence requires a valid observation procedure. Missing inputs,
  inaccessible sources, incomplete searches, and unexecuted tests are
  limitations on the conclusion, not evidence for it.
- When reporting results, identify what was verified, what remains unverified,
  consequential failures, and decisions or assumptions made on the user's
  behalf. Don't describe completion of an intermediate step as completion of
  the objective.

## Reassess the approach

A plan for exploratory work is itself a hypothesis about how to achieve the
objective. Revisit it when evidence changes a premise, a critical dependency
fails, or a meaningful milestone is reached. As a backstop, for extended
exploratory work, reassess after roughly five consecutive investigations if
none of these events has prompted a review. This is a default, not a quota;
use judgment and avoid ceremony for routine work.

Consider whether the current approach remains necessary and sufficient,
whether a simpler solution is available, and whether integration of what
already exists would be more informative than another isolated experiment.
Explicitly decide whether to continue, redirect, suspend, or integrate an
investigation. When suspending a branch, record why and what would justify
reopening it.

For work spanning sessions, maintain a concise account of the objective,
conceptual model, established results, unresolved dependencies, and next
decisions. Prefer updating the existing plan to accumulating competing
summaries. Detailed observations belong in experiment records; the plan
should make it possible to determine the next useful action without
reconstructing the entire history. Follow the Devops guidance in CLAUDE.md
on whether planning artifacts belong in Git.

For a formal review of an ongoing project, see `/review-research`. For
planning and implementation of an analysis, see `/new-analysis-plan` and
`/new-analysis-implement`.
