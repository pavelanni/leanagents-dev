---
title: "Benchmarks"
description: "How many AI agents fit on the same hardware: 24 with OpenCode or 400 with Tarvik."
showDate: false
showReadingTime: true
showAuthor: false
showBreadcrumbs: true
showTableOfContents: true
---

{{< lead >}}
On the same two OpenShift workers, we ran 24 agents with OpenCode or
400 with Tarvik. With the same model, both did the job equally well.
{{< /lead >}}

## When efficiency matters

If you run one or two agents on your laptop, their footprint hardly
matters. A universal agent that can do everything is the right choice
there.

It matters when you deploy many agents for hundreds of users. Then the
memory and CPU of each agent decide how much hardware you need, and
the tools of each agent decide how much you have to secure. This is
true for an OpenShift cluster, and also for a single shared server.

## The task

Each agent reads 20 contracts from the public
[CUAD dataset](https://github.com/TheAtticusProject/cuad). For every
contract, it answers ten fixed questions, supports each answer with a
quote, and writes a JSON file.

We compare two agent runtimes on this task:

- **[OpenCode](https://opencode.ai)**, a general-purpose coding agent
- **[Tarvik](/projects/tarvik/)**, a lean runtime written in Go

We build Tarvik ourselves. All scripts, data, and results are public in
[redhat-et/leanagents](https://github.com/redhat-et/leanagents), so you
can check and repeat the tests.

## Same model, same results

First, we ran both agents with a real model (Inkling-2-Small), 10 agents
of each kind. They got the same prompt and the same contracts. People
have marked the relevant passages in CUAD, so we can check the answers.

| | OpenCode | Tarvik |
| --- | --- | --- |
| Valid answer files | 200 of 200 | 200 of 200 |
| Labeled clauses found | 97.8% | 97.8% |
| Quotes that match the marked passage | 94.9% | 95.3% |
| CPU time per contract | 4.48 s | 0.17 s |
| Average memory per agent | 221--225 MiB | 14 MiB |

We saw no difference in quality, but Tarvik used about 26 times less CPU
and 16 times less memory. We repeated the comparison with
[three more models](https://github.com/redhat-et/leanagents/blob/main/docs/results/2026-12-24-openshift-models.md).
With the same model, both agents again had almost the same quality scores.

## How many agents fit

For the density tests, we replaced the real model with a mock model. This
avoids the cost of thousands of model calls, and the model server can't
become the bottleneck. The tests measure only the agents and the platform.
The memory and CPU requests come from the runs with the real model.

### On an OpenShift cluster

The cluster has two workers with 4 vCPU and 16 GiB each. We added memory
spikes on purpose, because an agent can start a command that needs more
memory than the agent itself.

| Agents at the same time | OpenCode | Tarvik |
| --- | --- | --- |
| **With room for memory spikes** | **24** | **400** |
| Each agent in an [OpenShell](https://github.com/ai-openshell/openshell) sandbox | 18 | 156 |

No agent was killed for lack of memory. Without a sandbox, OpenCode
reached the CPU limit first, and Tarvik came close to the default limit of 250 Pods per node, which
is a setting and not a limit of the hardware.

A sandbox controls which programs an agent can start and where it can
connect. Its cost per agent is almost fixed, so a small agent notices it
more. Even so, about nine times as many Tarvik agents fit.

### On a single shared server

You don't need a cluster to see the difference. We repeated the test on
one server with 4 vCPU and 16 GiB, with RHEL and rootless Podman.

| Agents at the same time | OpenCode | Tarvik |
| --- | --- | --- |
| Measured with a mock model, with memory spikes | 18 | 900 |
| The same, in OpenShell sandboxes | 18 | 270 |
| **Calculated for a real model** | **12** | **265** |
| The same, in OpenShell sandboxes | 11 | 123 |

A real model needs more CPU in the agent than the mock model does. For
planning, use the calculated numbers.

## What the numbers don't say

- **They are not about speed or reliability.** Both agents mostly wait for
  the model. OpenCode was slightly faster in some runs.
- **They belong to this hardware, model, and task.** Other nodes and models
  change the ratio, so measure your own workload.
- **We tested one kind of task:** reading documents and writing answers.
- **The full OpenCode test with counted spikes had 23 agents.** The mock
  server took the place of one more. A short repeat ran 24.
- **Few memory spikes happened at the same moment.** If many agents run a
  large search together, a worker can still run out of memory.

## Details

- [OpenShift with memory spikes](https://github.com/redhat-et/leanagents/blob/main/docs/results/2026-12-25-openshift-memory-spikes.md)
- [OpenShift with OpenShell](https://github.com/redhat-et/leanagents/blob/main/docs/results/2026-12-26-openshift-openshell.md)
- [One server with Podman](https://github.com/redhat-et/leanagents/blob/main/docs/results/2026-12-27-podman-density.md)
- [Quality and runs with a real model](https://github.com/redhat-et/leanagents/blob/main/docs/results/2026-12-24-openshift-inkling.md)
- [Methodology for building lean agents](https://github.com/redhat-et/leanagents/blob/main/docs/methodology.md)

<div class="cta-row">

{{< button href="https://github.com/redhat-et/leanagents" target="_blank" >}}
Visit the benchmark repository
{{< /button >}}

{{< button href="/projects/tarvik/" >}}
About Tarvik
{{< /button >}}

</div>
