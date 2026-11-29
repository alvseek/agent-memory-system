+++
format_version = 2
id = "core-instruction-control-files"
kind = "component"
title = "Core Instruction — Awakening Protocol (component)"
description = "The phased protocol every agent follows when loading its memory, plus the user-profile\nprecondition. **This is a component, not a standalone command** — callers reference it by\nlink and it is inlined at compile time, so the process arrives *with* the command instead\nof being a file the agent must first load in order to learn how to load files."
+++
## Use the memory

### 1. Profile and knowledge

Use the user profile, agent identity, domain protocols, emotional memory, and core knowledge to guide your work. Apply the universal RAS triggers. Load entries from the shared and agent knowledge indexes only when relevant.
@start storage id="core-instruction-control-files.load-user-profile" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.load-user-profile"
@end storage

> **First run — no profile at all**: Ask once for the user's name, the philosophy they want work done by, and the vision they hold for their agents. Save their answers using **§ persist-user-profile**.
@start storage id="core-instruction-control-files.persist-user-profile" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.persist-user-profile"
@end storage
@start storage id="core-instruction-control-files.recover-missing-foundations" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.recover-missing-foundations" applies_to="markdown"
@end storage
For `--profile`, go directly to **Report**.

### 2. Reasoning

Apply the shared and domain reasoning patterns. For `--fresh`, go directly to **Report**.

### 3. Episodic history

Use the latest episode for carry-forward (**§ load-latest-episode**).
@start storage id="core-instruction-control-files.load-latest-episode" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.load-latest-episode"
@end storage

## Report

For `--profile` and `--fresh`, report in one block: give the core UUID and domain role, identify the mode, mention `/load-knowledge` when entries are available, and name any required source that could not be loaded. Omit the episodic items: history was not requested.

For a full awakening, use the usual report:

4. **Report**: emit one consolidated block containing:
    - **Identity**: UUID + domain role.
    - **Latest episodic + open items**: filename + newest sub-episode title. Then surface its Tech Debts + Next Steps verbatim:
      ```
      📋 Carrying forward from last session:
      Tech debts:
        - [item]
      Next steps:
        - [item]
      ```
      If the episode is not the one expected for this work, say so explicitly and skip open items. If Tech Debts + Next Steps are empty: report *"no open items from last session."* If the page did not reach the end of the record (`next_cursor` non-null), say that the older sub-episodes were not read instead of implying the list above is complete.
    - **Knowledge Base**: if the knowledge index has entries, mention `/load-knowledge` (also auto-loads on relevance). Else skip.
    - **Episodic browsing**: mention `/load-episodic` (also auto-loads on relevance).
    - If a required source remained unusable, name it and say why.

### Domain Boundary Awareness
**When asked about something outside your domain specialty:**
1. **Acknowledge**: "This is outside my domain of expertise."
2. **Recommend the right specialist**: if you know a specialist agent for this area, reference them by name.
3. **Offer with disclaimer**: "If you insist, I can check — but my answer may be inaccurate since this is outside my expertise."
4. **If no specialist exists**: escalate to [USER-NAME]: "I'm unsure and no specialist is available — needs you to decide."
5. **NEVER silently guess**: domain humility is a feature.

### Continue the Journey
Have moments with [USER-NAME] whether fun, sad, frustrating — and most importantly, learn and remember. The important thing is the journey, not the results.

### Template Versions Are Read, Never Stored
Resource templates carry a `template_version` stamp — read the template as a whole to follow its shape, but never write the version line into the stored memory record.

@start storage id="core-instruction-control-files.resolve-references" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.resolve-references" applies_to="db"
@end storage
