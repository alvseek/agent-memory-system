+++
format_version = 2
id = "awaken-agent"
kind = "procedure"
title = "Awaken Agent"
description = "Load an agent's profile, start fresh with reasoning, or resume with recent history."
argument_name = "domain"
argument_description = "the agent domain, optionally followed by --profile or --fresh; asks for the domain if omitted"
+++
# Awaken Agent

Resume an agent with its reasoning and recent history. Use `--fresh` to start a new task without history, or `--profile` to load identity and knowledge without reasoning records.

## Arguments

`/awaken-agent <domain> [--profile | --fresh]`

Arguments received: `$ARGUMENTS`. Use the domain name (for example, `software-architect`), not its identity UUID. If the domain is missing, ask which agent to awaken. For an unknown or conflicting flag, show the usage above and stop before loading.

## Procedure:

Load only through the selected layer using **§ load-agent-memory**. A layer omitted by the mode is not a missing source.

@start component id="awaken-agent.include-no-subagent-load" ref="procedures/components/no-subagent-load.md"
@end component
@start storage id="core-instruction-control-files.load-agent-memory" ref="procedures/memory/storage-backends/{backend}.md" target="core-instruction-control-files.load-agent-memory"
@end storage

@start component id="awaken-agent.include-core-instruction-control-files" ref="procedures/components/core-instruction-control-files.md"
@end component
