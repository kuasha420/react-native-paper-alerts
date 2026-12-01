<!-- Added by AGYIS-HARNESS -->

<!-- SPDX-License-Identifier: MIT -->

> Inherits universal invariants PSL-INV-001 through PSL-INV-008 from the active global Agyis plugin rules.

## Explicit Project Command Dictionary

_Explicit CLI palettes yield 10x lower human intervention rates:_

```bash
# ◆ Project Verification & Native Toolchain
yarn test                                      # Run complete project test suite
yarn lint                                      # Code quality & linting checks
yarn format                                    # Code style & formatting
yarn typescript                                # Execute typescript
yarn prepare                                   # Execute prepare
yarn release                                   # Execute release
yarn example                                   # Execute example
yarn pods                                      # Execute pods
yarn bootstrap                                 # Execute bootstrap

# ◆ Project Verification & Agyis Quality Gates
agyis test --diff                              # Run fast targeted tests for uncommitted changes
agyis test --full                              # Run complete project verification suite

# ◆ Environment Diagnostics, Auto-Healing & Hygiene
agyis doctor                                   # Audit 3-tier runtime matrix, hooks & DB port collisions
agyis status                                   # Print harness health, active hooks, horizon & telemetry
agyis clean                                    # Clean stale checkpoints, dead worktrees & scratchpads

# ◆ Skills, Rules, Role Playbooks & Cockpit Routing
agyis skills                                   # List installed modular skills & stack triggers
agyis rules --lint                             # Lint workspace skills and rules for echoes
agyis agents                                   # List 9 1x-quota role playbooks (0 custom .md agents)
agyis agents prompt <role>                     # Print [AGYIS-ROLE: <role>] Turn-0 prompt for built-in self/research
agyis subagents --liveness                     # Inspect active subagents & heartbeat liveness
agyis cockpit status                           # Print flight deck status, runway tokens & git state
agyis router <workflow>                        # Display dynamic subagent router briefing & payload
agyis checkpoint status                        # Check pre-compaction state capture & horizon status
agyis crosstalk status                         # Check inbound crosstalk baton, active hops & surface
agyis crosstalk list                           # List Desktop & CLI peer conversations across projects

# ◆ Remote Operations & Empirical Telemetry
agyis remote exec <target> "<cmd>"             # Multiplexed SSH with login-shell promotion
agyis remote script <target> <file>            # Stdin script streaming (zero disk footprint)
agyis remote triage <target>                   # Compact (<2KB) multi-component health report
agyis sync                                     # Bi-directional telemetry synchronization
```

<!-- End AGYIS-HARNESS -->
