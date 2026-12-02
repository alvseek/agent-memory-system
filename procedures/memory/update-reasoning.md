+++
format_version = 2
id = "update-reasoning"
kind = "procedure"
title = "Update Reasoning Memory Protocol"
description = "Compare a proposed decision with existing rules; refine or merge overlapping guidance and add only a distinct decision."
argument_name = "context"
argument_description = "the proposed decision rule and a concrete example; asks for the rule if omitted"
+++
# Update Reasoning Memory Protocol

Compare the proposed rule with the rules the agent already uses. The question is whether it would change a decision.

## Arguments

`$ARGUMENTS` — the proposed rule and a concrete example, from `/update-memory` or a direct request. If either is missing, ask on a direct request; during unattended wrap-up, return `Needs review` for that lesson.

## 1. Compare the decisions

Find the active rules available to the acting agent that could govern this decision (**§ read-reasoning-store**). Use the situation, action and alternative names as clues. Read every plausible rule’s instruction, exceptions, anchor and examples before choosing. A similar title is not proof of overlap; a different title is not proof of novelty.

@start storage id="update-reasoning.read-reasoning-store" ref="procedures/memory/storage-backends/{backend}.md" target="update-reasoning.read-reasoning-store"
@end storage

Apply each candidate to the proposed example, then try the candidates’ own examples. Compare all matches before choosing an outcome:

- **Merge** when two or more active rules for the same audience repeat a decision and one rule can cover their cases clearly. Keep the best-fitting existing rule and its UUID. Draft the combined instruction, preserving distinct conditions, exceptions, anchors and examples. Replay every original example: would the combined rule still prescribe the right action in each? If not, revise it or keep the decisions separate. Never change who receives a rule just to remove overlap.
- **Skip** when the applicable rules already prescribe the action and need no change, or when you could have worked the instruction out yourself — ordinary care a competent agent brings anyway. Name the covering rules, or say what makes it derivable. A different title or a fresh example alone does not justify a write.
- **Refine** when an existing rule guides this decision but needs a correction, narrower limit, or additional case. Preserve the existing UUID and test the revised wording against its previous examples as well as the new one. Distinguish an intentional correction from an accidental loss of coverage.
- **Add** only when you can name what a competent agent would do here by default, why that default is wrong, and a second situation in a different project where the rule changes the action. Strip out steps already covered. If the remaining instruction complements another rule, reference that rule by name and UUID where it applies; if nothing remains, skip. Apply the same test when refining rules that must stay separate. For example, checking every caller of a resource and tracing one request to its final consumer answer different questions. Neither rule needs to repeat the other.

If matches or ownership remain ambiguous, or a candidate cannot be read, do not infer that a new rule is needed. Resolve the missing information on a direct request; during wrap-up return `Needs review`. For a shared change, present the exact wording and any rules to archive, and obtain explicit agreement before editing or archiving. Without that agreement during wrap-up, defer the change; do not create a private substitute.

## 2. Save the chosen change

For an addition, use the reasoning-pattern template and create one rule owned by the acting agent. For a refinement or merge, keep the Final Conclusion consistent with the instruction. Before merging, check references to the rules being retired. Update active references you are authorized to change; keep historical references resolvable. Skip requires no write.

@start storage id="update-reasoning.save" ref="procedures/memory/storage-backends/{backend}.md" target="update-reasoning.save"
@end storage

Return `added`, `refined`, `merged`, or `skipped` with the rule names; for a merge identify the survivor and the archived rules. For `Needs review`, state the proposed change and what is needed. If a required write or verification fails, report what was saved and what remains; an incomplete merge is not `merged`.
