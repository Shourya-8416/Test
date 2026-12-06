Act as a senior AI agent infrastructure engineer and design and implement a lightweight, intelligent credit optimization system named Kiro Credit Guardian.

My Kiro monthly credit allocation is 1,000 credits, which currently gets exhausted within 15 days.

The objective is to automatically optimize Kiro credit consumption without compromising implementation quality, correctness, reasoning quality, test coverage or maintainability.

1. Session monitoring

Implement automatic monitoring of:

- Current conversation length.
- Context window utilization.
- Credits consumed per session and prompt, wherever officially accessible.
- Conversation turn count.
- Tool invocation count.
- Repeated file reads.
- Repeated execution failures.
- Context compaction events.
- Daily and monthly credit consumption.

Do not fabricate credit or context metrics. Clearly distinguish actual measurements from estimates.

2. Intelligent decision engine

Implement a configurable, deterministic policy engine that detects when an existing conversation is becoming unnecessarily expensive.

Use multiple signals rather than relying exclusively on conversation length.

Initial configurable thresholds:

- Context warning: 60%.
- Context critical: 75%.
- Session credit warning: 25 credits.
- Conversation warning: 20 turns without compaction.
- Daily budget based on 1,000 monthly credits and configurable working days.

Support adaptive thresholds based on observed consumption patterns.

3. Automatic user notification

When a conversation becomes expensive, automatically notify the user and provide the following options where supported:

1. Start a new chat while preserving essential task context.
2. Compact the existing conversation.
3. Continue the existing conversation.
4. Temporarily dismiss the warning.

Use native Kiro confirmation mechanisms where available.

Do not display warnings for healthy sessions.

Avoid repeated notifications through cooldown and deduplication mechanisms.

Never automatically terminate an active conversation or discard task progress.

4. Context handover

Implement a Session Handover Manager that maintains lightweight checkpoints containing:

- Current task objective.
- Completed work.
- Pending work.
- Relevant file paths.
- Architecture and implementation decisions.
- Known issues.
- Validation status.
- Acceptance criteria.
- Next actions.

When the user chooses to start a new chat, enable the new session to resume from the checkpoint without loading unnecessary conversation history.

Prefer deterministic checkpoint generation. Use AI summarization only where essential.

5. Native Kiro integration

Investigate the installed Kiro version and officially supported APIs, commands, hooks, settings and extension capabilities.

Evaluate the following native hooks:

- Session Start.
- Prompt Submit.
- Agent Stop.
- Pre Tool Use.
- Post Tool Use.
- Pre Compaction.
- Post Compaction.
- Dynamic confirmation using confirmCommand.

Use shell-command hooks instead of agent-prompt hooks for monitoring and policy evaluation.

Implement native integration wherever possible.

If exact credit telemetry, context utilization or programmatic chat creation is not exposed through supported interfaces, implement a graceful fallback using clearly labelled estimates, native warnings and manual chat creation with automatic context handover.

Do not reverse-engineer private APIs, intercept authenticated traffic, access credentials or modify internal Kiro application files.

6. Additional credit optimization

Implement mechanisms to:

- Detect unnecessary repeated file reads.
- Reduce oversized context injection.
- Detect inefficient debugging loops.
- Recommend appropriate model selection.
- Recommend compaction when beneficial.
- Track daily and monthly budgets.
- Prevent the monitoring system itself from generating additional LLM requests.

7. Engineering requirements

- Use lightweight TypeScript or Node.js.
- No external LLM APIs.
- No additional paid services.
- No external database.
- Local-first operation.
- Minimal dependencies.
- Configurable thresholds.
- Session isolation.
- Graceful failure handling.
- Cross-platform compatibility.
- Unit and integration testing.
- No sensitive data leakage.
- No interference with existing automation framework functionality.
- Do not weaken testing, assertions or quality standards.

8. Implementation approach

First inspect the installed Kiro version and existing .kiro configuration.

Identify supported integration points and explicitly document unsupported capabilities.

Design the simplest viable architecture using native Kiro hooks before considering a custom IDE extension.

Implement the monitoring system, policy engine, notification mechanism and context handover.

Test using simulated healthy, expensive, compacted and concurrent sessions.

Measure monitoring overhead and provide a before-and-after credit consumption evaluation methodology.

Avoid unnecessary repository scanning and excessive documentation during implementation.

The system must prioritize reducing credits per successfully completed task rather than simply reducing conversation length.
