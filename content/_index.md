---
title: "Lean Agents"
description: "Resource-efficient AI agent runtimes. From 10 MiB on Kubernetes to 180 KiB on an ESP32."
---

{{< figure src="lean_agents_hero.png" alt="Three lean agents collaborating — analyzing data, writing code, and designing architecture" figureClass="hero-figure" nozoom=true >}}

{{< stats items=`[
  {"value": "400", "label": "Agents on two workers", "comparison": "vs 24 with OpenCode", "multiplier": "17×"},
  {"value": "14 MiB", "label": "Average memory", "comparison": "vs 225 MiB", "multiplier": "16×"},
  {"value": "0.17 s", "label": "CPU per contract", "comparison": "vs 4.48 s", "multiplier": "26×"},
  {"value": "97.8%", "label": "Clauses found", "comparison": "vs 97.8%", "multiplier": "Same quality"}
]` >}}

Measured with [Tarvik](/projects/tarvik/) and OpenCode, reading contracts
on the same OpenShift cluster. The number of agents comes from a test with
a mock model, the other numbers from runs with a real one.
[See the benchmarks](/benchmarks/).

## The problem

If you run one or two agents on your laptop, a universal agent that can
do everything is the right choice. Its footprint hardly matters there.

That changes when you deploy many agents for hundreds of users. Then
every agent costs memory and CPU, and every tool it doesn't need is one
more thing to secure. This is true for a cluster and for a single shared
server. And an ESP32 has only 520 KiB of RAM --- Python can't even fit.

## The insight

AI coding assistants eliminated the productivity gap between compiled
and interpreted languages. The tradeoff that justified heavy runtimes
no longer exists, but their cost remains. An agent that does one job
needs only the tools for that job.

<div class="two-tracks">
  <div class="track-card">
    <div class="track-icon">☁️</div>
    <div class="track-title">Scale Out</div>
    <div class="track-desc">Kubernetes · Cloud<br>Memory and CPU × 1000s of pods</div>
  </div>
  <div class="track-card">
    <div class="track-icon">
      <img src="/img/esp32-board.png" alt="ESP32 microcontroller board">
    </div>
    <div class="track-title">Scale Down</div>
    <div class="track-desc">Microcontrollers · Edge<br>Physical RAM limits (KiB)</div>
  </div>
</div>

<div class="cta-row">

{{< button href="/manifesto/" >}}
Read the manifesto
{{< /button >}}

{{< button href="/benchmarks/" >}}
See the benchmarks
{{< /button >}}

{{< button href="/projects/" >}}
View projects
{{< /button >}}

{{< button href="/journey/" >}}
The journey
{{< /button >}}

</div>
