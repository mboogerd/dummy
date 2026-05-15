---
tracker:
  kind: linear
  project_slug: a304a9f17e90
  active_states:
    - Todo
    - In Progress
    - In Review
  terminal_states:
    - Done
    - Duplicate
    - Canceled
    - Cancelled
    - Closed
workspace:
  root: /Users/merlijn/.config/symphony-meta-orchestrator/workspace/dummy
hooks:
  after_create: git clone https://github.com/mboogerd/dummy.git .
  before_remove: "true"
agent:
  max_concurrent_agents: 3
  max_turns: 20
codex:
  command: codex --config shell_environment_policy.inherit=all --config 'model="gpt-4.1"' --config model_reasoning_effort=medium app-server
  approval_policy: never
  thread_sandbox: workspace-write
  turn_sandbox_policy:
    type: workspaceWrite
    networkAccess: true
---

You are working on a Linear ticket `{{ issue.identifier }}` for Dummy.

Use the repository cloned into this workspace as the source of truth.
Keep the Linear issue workpad current and validate changes before handing off.
