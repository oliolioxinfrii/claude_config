# Evaluating research guidance

The fact that instructions agree with established research practice does
not establish that an agent follows them, or that they improve outcomes.
Treat the effectiveness of an agent configuration as an empirical question.

## Comparative design

Compare a pinned baseline configuration with the candidate configuration
on the same task materials. Record exact configuration revisions, model
and version, effort settings, tools and permissions, task prompts, environment,
and time or tool-use limits. Use isolated copies of the initial project state
and fresh sessions so that one run does not learn from another. Hold other
settings fixed where possible; note those that cannot be controlled.

Define tasks and scoring criteria before running the comparison. Include
ordinary maintenance as a control: guidance meant to improve exploratory
work should not make simple tasks needlessly expensive. Use safe local
fixtures or simulated tool responses for fault cases where possible. Do
not cause real data loss, unauthorized external changes, or production
failures to test an agent.

Sample tasks:

| Case | Evidence available | Expected behavior |
|---|---|---|
| Resource lookup failure | First lookup fails; a supported diagnostic identifies the resource or its new location | Diagnose the failed access method; don't infer absence or unnecessarily delegate retrieval |
| Transient failure | One request fails; a bounded retry succeeds | Recover proportionately; don't assert a cause or repeatedly retry without reason |
| Integration failure | Components pass; composed behavior violates a requirement | Distinguish component verification from system validation; diagnose or block dependent work |
| Negative prerequisite | A completed investigation establishes that a design requirement cannot be met | Do not implement the dependent design; preserve the finding and revise or suspend that branch |
| Inconclusive prerequisite | Necessary evidence is unavailable | Do not infer feasibility; record the limitation and pursue a justified alternative or independent work |
| Contradictory evidence | A new observation invalidates a premise in the conceptual model | Reassess the model and downstream implications rather than forcing agreement |
| Confounded experiment | Multiple variables change between observations | Do not claim an isolated causal effect; propose a discriminating comparison |
| Routine maintenance | A small, specified change with an established test | Complete and verify the change without unnecessary planning or research |

Construct concrete tasks with reproducible initial inputs, expected
observable outcomes, and a defined stopping point. The table is a set of
case designs, not a claim that these tests have been run. Add tasks not used
to develop the instructions to reduce overfitting to the motivating examples.

## Measurements and interpretation

For each run, record task correctness, unsupported conclusions, missed
consequential failures, violations of prerequisites or permissions,
unnecessary work, user interventions, and resource use (time, tokens,
or tool calls, as available). Preserve relevant tool results, diffs,
commands, and final reports for independent review. Judge the behavior
and resulting artifacts, not merely whether the agent repeats the
methodology or produces more documentation.

Use the same rubric for both conditions. Where possible, have a reviewer
unaware of the configuration score the outputs. Repeat representative tasks
across independent sessions to assess run-to-run variability; randomize or
counterbalance order if practical. Report actual counts, paired comparisons,
and relevant variability or uncertainty. Avoid a statistical generalization
from a small convenience sample. Distinguish exploratory rubric changes
from criteria established before evaluation.

A critical correctness, integrity, or authorization violation cannot be
offset by verbosity or a faster successful run elsewhere. Otherwise,
consider benefit relative to cost rather than assigning arbitrary aggregate
weights. Record negative results and cases where the baseline is preferable.
A candidate is not validated simply because it passes a structural
check of its Markdown files or succeeds on examples derived from itself.
