# Google Antigravity Adapter

This adapter maps the portable Alamia SDLC method to an Antigravity workspace. It does not claim every Antigravity version exposes identical orchestration, subagent, hook or automation features.

## Workspace integration
1. Install through the Alamia Skills installer or place the skill directory under the workspace's supported .agents/skills/alamia-sdlc/ location.
2. Confirm discoverability in the installed Antigravity version.
3. Keep project-specific instructions in established repository agent instruction files; do not replace them with generic global policy.
4. Keep canonical knowledge in the project's existing knowledge system, preferably Alamia Project Knowledge System when adopted.
5. Use supported Antigravity delegation facilities when available. Otherwise perform role handoffs through separate sessions or sequential specialist prompts.
6. Use browser/UI capabilities for actual rendered verification when available; otherwise report visual verification as not performed.
7. Use Git branches/worktrees and CI as durable execution/verification boundaries. Do not assume parallel agents prevent file conflicts.

## Natural-language activation examples
- Start an Alamia SDLC session and assess this repository.
- Create an intent and specification for this feature.
- Plan this change using Alamia SDLC.
- Implement the next approved slice.
- Run independent QA against the acceptance criteria.
- Prepare a release assessment; do not deploy.

Slash commands are optional aliases only if supported by the user's configuration. Do not invent or promise slash-command behavior.

## Capability discovery
Before invoking MCPs, subagents, browser automation, model routing or CI, check that the capability is configured and authorized. Confirm tool schemas and permitted operations. Use read-only discovery first. Do not expose secrets in prompts/logs/external model contexts. Fall back to local inspection and report limitations.

## Safe autonomy
Use supervised execution by default for unfamiliar projects. Bounded autonomy is appropriate only for explicit low-risk scope with clean acceptance criteria and working verification. Production deployment and destructive operations remain approval-gated regardless of IDE automation.
