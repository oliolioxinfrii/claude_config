# Research methodology

An implementation is one possible realization of a design, and a design is one
possible solution to a problem. An investigation establishes knowledge that
helps us choose between possibilities. Don't confuse progress at one level
with progress at another.

## Problem formulation

- Establish the objective, constraints, requirements, and criteria for success
  before committing to an approach. Distinguish requirements from preferences
  and implementation choices; a change in the latter need not entail a change
  in the former.
- Distinguish a design problem (what to build to satisfy a need) from a
  knowledge question (what is true, and under what conditions). They often
  arise together, but require different evidence to resolve.
- Find out what is already known before generating new knowledge. Consult
  existing implementations, documentation, prior results, and relevant
  upstream work. Distinguish the revision needed to reproduce a result from
  the revision consulted to establish the current state of knowledge; do not
  change a working environment merely to consult newer evidence.

## Conceptual modeling

Identify the components, interfaces, dependencies, and invariants of the
system or analysis. Work at the highest level of abstraction sufficient to
answer the question. Descend into implementation details when they become
relevant.

Let the objective guide the investigation, but let observations revise the
conceptual model. Top-down reasoning does not imply exclusively top-down
discovery or a sequential design process. Treat unestablished architectural
assumptions as provisional; exploratory observations, prototypes, or
counterexamples may reveal a better abstraction or an incorrect premise.
Don't force new evidence to fit the current model.

## Research design

Before undertaking a consequential investigation, ask:

1. What uncertainty does it resolve, and which decision depends on it?
2. What plausible answers or competing explanations are there? What evidence
   would distinguish them, and what would contradict the proposed explanation?
3. Does the proposed method establish the property of interest? For empirical
   work, consider measurement validity, uncertainty, confounding variables,
   and positive and negative controls where appropriate.
4. What constitutes sufficient evidence to stop, and what will a negative
   or inconclusive result imply for the approach?

Distinguish exploration (discovering relevant variables and generating
hypotheses) from confirmation (testing specified claims). Exploratory
questions and methods may evolve in response to observations. Record
consequential changes and distinguish post hoc explanations from predictions;
treat findings as provisional until supported by suitable confirmation.
Don't select a criterion after observing the result and present it as
having been specified beforehand.

Use evidence appropriate to the question: an analytical proof or counterexample,
a controlled experiment, a representative workload, or a test of a specified
contract. These considerations need not become a separate document for every
experiment. For routine implementation against an established contract,
the purpose and method of verification are often self-evident.

## Diagnostic reasoning

Fail-fast applies to the agent's tools and procedures as much as to its code.

- Distinguish detection, containment, diagnosis, recovery, and prevention.
  Preserve the error and relevant context; prevent further invalid results
  or damaging state changes. Stop dependent work whose validity cannot be
  established; independent work need not stop.
- Failure of an operation is not necessarily a property of its input.
  Inability to retrieve or interpret a resource is not evidence of its
  absence, nor is failure of one implementation evidence that the problem
  is insoluble.
- Check prerequisites and interface contracts. Use discriminating observations
  to narrow competing causal explanations, including interactions among
  conditions. Avoid repeated variations without a hypothesis. A bounded
  retry is reasonable for a suspected transient failure; success on retry
  does not establish the cause.
- Scale diagnostic effort to consequence, recurrence, and relevance.
  A complete causal explanation is not required for every incidental error.
  If diagnosis is incomplete, establish why proceeding is justified.
  A workaround is not a diagnosis: verify that it preserves the relevant
  semantics, invariants, and acceptance criteria.
- Resolve what can be resolved with available tools and authorized access
  before transferring work to the user. Ask for information, decisions, or
  permission only they can provide. Do not bypass security boundaries,
  suppress errors, substitute unverified inputs, or silently weaken checks.

Record consequential or recurring faults in the existing plan or issue
register: symptom, impact, evidence, containment or workaround, remaining
uncertainty, and closure condition. Distinguish an open fault from one
that is mitigated, resolved, or accepted as a limitation; don't mark a
fault resolved merely because work can continue. When warranted, verify
the corrective action and add a regression check. Disclose consequential
failures to the user even if mitigated.

## Verification and validation

Verification establishes conformance to a specification; validation
establishes fitness for the intended use. Relate requirements to appropriate
verification and intended outcomes to appropriate validation.

- Distinguish observations, third-party reports, deductions, and hypotheses.
  State the conditions under which a claim holds. A test establishes only
  what it actually tests: synthetic fixtures, isolated components, and
  composed systems provide different evidence. Verify interfaces and
  end-to-end behavior at the relevant level.
- Negative evidence requires a valid observation procedure. Missing inputs,
  inaccessible sources, incomplete searches, and unexecuted tests limit
  the conclusion; they are not evidence for it.
- Record provenance (inputs, revisions, environment, method, assumptions),
  and preserve the procedures and evidence needed to reproduce consequential
  results and permit independent scrutiny. Reproducibility alone does not
  establish correctness. Where practical, corroborate important claims
  with independent evidence, reference implementations, analytical
  arguments, or replication. Respect data and repository restrictions.
- Report what was verified, what was validated, what remains unestablished,
  consequential faults, and assumptions or decisions made on the user's
  behalf. Don't describe completion of an intermediate step as completion
  of the objective.

## Decision-making under uncertainty

Prioritize investigations by their expected value for decisions, not by the
ease of obtaining another result. Consider the importance of the decision,
which downstream work depends on it, uncertainty about the relevant premise,
consequences if it is wrong, and cost and risk of obtaining better evidence.
Qualitative comparisons often suffice; don't invent quantitative scores.

Establish feasibility of critical interfaces before investing heavily in
dependent components. Distinguish completion of an investigation from
satisfaction of a prerequisite. A well-supported negative result can
complete an investigation but block a design that requires a positive
result. An inconclusive finding is not permission to assume feasibility.
Record conditions on dependencies and check their supporting evidence
before proceeding. Useful independent work can continue.

## Iterative refinement

Revisit the approach when evidence changes a premise, an important
dependency fails, or a meaningful milestone is reached. In extended work,
also reassess when accumulated effort is substantial relative to progress,
or successive investigations fail to reduce consequential uncertainty.
Scale the frequency to the cost, risk, and novelty of the work rather
than to a fixed number of experiments.

Ask whether the approach remains necessary and sufficient, whether a
simpler solution is available, and whether integration would be more
informative than another isolated experiment. Decide whether to continue,
redirect, suspend, or integrate. Record why a branch is suspended and
what would justify reopening it.

For work spanning sessions, maintain the objective, conceptual model,
established results, unresolved dependencies, and next decisions in the
existing plan. Keep detailed observations in evidence records rather than
accumulating competing summaries. Follow the Devops guidance in CLAUDE.md
on whether planning artifacts belong in Git. Consult the user before
changing requirements or making consequential changes of direction.

See `/review-research` for a project-level review and `/new-analysis-plan`
and `/new-analysis-implement` for planning and implementation.
