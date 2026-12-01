# Scaling Managed Agents with stable interfaces
# https://www.anthropic.com/research/managed-agents
# 2026-11-30
# Anthropic Engineering Blog

Scaling Managed Agents with stable interfaces

A common thread across Anthropic's engineering work is that harnesses encode assumptions about what Claude can't do on its own. Those assumptions need to be frequently questioned because they can go stale as models improve.

As one example: Claude Sonnet 4.5 would wrap up tasks prematurely as it sensed its context limit approaching — "context anxiety." We addressed this by adding context resets to the harness. When we used the same harness on Claude Opus 4.5, the behavior was gone. The resets had become dead weight.

We expect harnesses to continue evolving. So we built Managed Agents: a hosted service in the Claude Platform that runs long-horizon agents on behalf of customers through a small set of interfaces meant to outlast any particular implementation.

**The design insight: virtualize the agent**

Building Managed Agents meant solving an old problem in computing: how to design a system for "programs as yet unthought of." Decades ago, operating systems solved this by virtualizing hardware into abstractions — process, file — general enough for programs that didn't exist yet. The abstractions outlasted the hardware. The read() command is agnostic as to whether it's accessing a disk pack from the 1970s or a modern SSD.

Managed Agents follow the same pattern. We virtualized the components of an agent:
- A **session** (the append-only log of everything that happened)
- A **harness** (the loop that calls Claude and routes tool calls to the relevant infrastructure)
- A **sandbox** (an execution environment where Claude can run code and edit files)

This allows the implementation of each to be swapped without disturbing the others. We're opinionated about the shape of these interfaces, not about what runs behind them.

**Don't adopt a pet**

We started by placing all agent components into a single container. By coupling everything into one container, we ran into an old infrastructure problem: we'd adopted a "pet." If the container failed, the session was lost. If it was unresponsive, we had to nurse it back to health.

Our only window in was the WebSocket event stream, but that couldn't tell us where failures arose. A bug in the harness, a packet drop, or a container going offline all looked the same.

**Decouple the brain from the hands**

The solution: decouple what we call the "brain" (Claude and its harness) from the "hands" (sandboxes and tools) and the "session" (the log of events). Each became an interface that multiple implementations could satisfy.

This decoupling enabled:
- Independent scaling of harness vs. sandbox
- Connecting Claude to customers' own VPCs without peering networks
- Swapping out sandbox implementations as Claude's capabilities change
- Debugging without opening shells into user-data containers

**Implication for builders**

The key insight is that the right abstraction for long-horizon agents isn't a container — it's a protocol. Session, harness, and sandbox are the right primitives. Any team building production agent infrastructure should consider whether their current harness will age well as models improve, and design for replaceability from the start.
