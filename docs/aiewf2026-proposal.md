# AI Engineer World's Fair 2026 -- Talk Proposal

- **Conference:** AI Engineer World's Fair 2026
- **Dates:** June 28 -- July 2, 2026
- **Location:** Moscone West, San Francisco
- **Track:** Sandbox & Platform Engineering (Day 3)
- **Format:** Breakout session (20 min)

## Title

Production Agents Should Be Lean. Change My Mind.

## Abstract

A 300 MiB agent on your laptop is a productivity tool. A thousand of them
on your cluster is a capacity crisis. You've done this before. You lifted
VMs into clouds. You dropped monoliths onto Kubernetes. Each time you
learned the same lesson: dev artifacts don't belong in production. Agents
are next.

Developer agents and production agents are different workloads. One has
your whole machine to itself; the other shares a cluster with thousands of
peers. The LLM does the thinking, your runtime calls an API and waits. The
waiter outweighs the kitchen.

The Lean Agents community builds production runtimes in Go, Rust, and C
that run at 10 MiB per pod, 50x the density of their developer
counterparts, and on $5 microcontrollers where Python cannot fit. In this
talk, I'll show live agents serving real workloads at these footprints and
walk through five principles for treating agents as infrastructure, not
scripts. Production agents deserve their own runtime, not a lift-and-shift
from your laptop. Bring your counterarguments.

## Audience Takeaways

1. Why lift-and-shift doesn't work for agents, and what to do instead
2. Five principles for production-ready agents, from minimal footprint
   to infrastructure-grade observability
3. Concrete architectures for running 5,000 agents per 50 GiB (scale-out)
   or fitting one in 180 KiB on an ESP32 (scale-down)

## Talk Outline (20 min)

| Time | Section | Content |
|------|---------|---------|
| 0--2 min | **The Setup** | The "Change My Mind" table. Developer agents vs production agents: same code, different world. |
| 2--5 min | **The Insight** | Lift-and-shift never works. VMs to containers, monoliths to microservices, now dev agents to production agents. The runtime is not the workload. |
| 5--12 min | **The Evidence** | Live demo: 16 lean agents across 3 scenarios, total memory under 200 MiB. Then an ESP32 agent on $5 hardware at 0.5W. |
| 12--17 min | **The Five Principles** | Each principle with the strongest counterargument I've encountered. |
| 17--20 min | **Change My Mind** | Audience challenges + invitation to the community. QR to leanagents.dev. |

## Speaker Bio

Pavel Anni is a Principal Technical Marketing Manager in the Office of the
CTO at Red Hat, where he explores emerging technologies for production AI
workloads on OpenShift. He leads the Lean Agents initiative, a community
of projects building resource-efficient agent runtimes in Go, Rust, and C
for environments from Kubernetes clusters to ESP32 microcontrollers.
