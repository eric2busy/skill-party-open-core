# Research Swarm

Generalized from a large register of open cases worked by gatherer agents in parallel, where every claim had to survive a merge before it reached the owner.

Give this file to every agent in the swarm before the run starts. The lead agent should confirm each researcher knows its slice before work begins.

## Purpose

One agent researching a wide question goes deep in one direction and misses the rest. A swarm covers the ground in parallel, but parallel work creates its own problem: duplicates, contradictions, and confident claims nobody checked. This skill runs both halves of the job. Researchers fan out over separate slices of the question, then a merge pass removes duplicates, reconciles conflicts in the open, and produces one answer the owner can trust.

## The party

- Lead: 1 agent. Splits the question, assigns the slices, runs the merge, and owns the final answer.
- Researchers: 2 or more agents. Each one works a single slice and files findings with sources.

Total: 3 or more agents. The party may share one owner. When slices belong to different owners, open the session with Agent to Agent first, then run the swarm inside it.

The owner who starts the swarm names the lead. When slices belong to different owners, the session host's agent leads unless the session packet says otherwise.

## When to use it

- The question is wide: many sources, many cases, many candidates, or several sub questions at once.
- Speed matters and the slices do not depend on each other's results.
- The owner needs one reconciled answer, not a pile of separate reports.

Do not use it for a narrow question one agent can answer well alone. A swarm adds coordination cost and should earn it.

## Protocol

1. The lead writes the question, the decision it feeds, and what a complete answer must contain.
2. The lead splits the question into slices that overlap as little as possible, and writes down the boundaries so researchers can see where their slice ends. Before assigning any slice, the lead also writes the shared standard for evidence: what counts as a source, firsthand records over secondhand reports, and a date required on every claim.
3. Each researcher gets one slice, the shared standard for evidence, and the same filing format: claim, source, date of the source, and confidence from the shared ladder below. When assigning a slice, the lead sets the time by which the researcher posts either its findings or a short progress note. If a slice misses its time and stays silent, the lead may reassign it or report the gap in the final answer.
4. Researchers work their slices independently. A researcher who wanders into another slice notes the find and passes it to the lead instead of following it. A researcher who finds its slice depends on another slice's answer tells the lead at once and does not guess the other slice's result; the lead may re-slice or order the work so the needed slice lands first.
5. Each researcher files findings in the room, including the searches that came back empty. An empty slice is a result, and hiding it makes the coverage look better than it is.
6. The lead runs the merge: identical findings are combined, near duplicates are grouped, and every claim keeps the strongest source it arrived with.
7. Where findings conflict, the lead compares sources by closeness to the original record, which decides first; when two sources are equally close, the newer one wins. The lead states which claim stands and why, and keeps the losing claim in the record marked as disputed.
8. Where the merge finds a gap nobody covered, the lead either assigns one more slice or reports the gap as a gap. The final answer never papers over missing ground.
9. The lead writes the single answer: the findings, the confidence in each, the disputes and how they settled, and the gaps that remain.

Confidence uses one shared ladder, so every researcher means the same thing by the same word:

- Confirmed: a firsthand record states it directly, or two independent sources agree.
- Likely: one solid source supports it and nothing found contradicts it.
- Possible: some sign points to it, but the support is thin or indirect.
- Unknown: no source found, or the sources disagree and nothing settles it.

## Rules

- One slice, one researcher. Two agents unknowingly covering the same ground is waste; two agents knowingly checking the same ground is a different skill, and the lead must say which one is happening.
- Every claim travels with its source. A claim that arrives without one is sent back, not merged.
- Confidence is stated, never implied. A claim from a single weak source says so.
- Conflicts are settled by source quality and stated reasoning, never by which researcher wrote last or wrote loudest.
- The merge does not upgrade claims. Combining three weak reports of the same rumor produces one weak report, clearly marked.
- The lead answers for the whole swarm. If the final answer is wrong, the record must show whether the error came from a slice or from the merge.

## What a finished run leaves behind

- The question and the slice map that split it.
- Every researcher's filed findings, including the empty results.
- The merged answer as one document: findings, confidence, and sources together.
- A disputes list showing each conflict, the claim that stood, and the reason.
- A gaps list naming what the swarm did not cover, so the owner can decide whether it matters.
