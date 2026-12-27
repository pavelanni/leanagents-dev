---
title: "Tarvik"
description: "ConfigMap-driven agent runtime for OpenShift/Kubernetes"
summary: "A Go-based agent runtime (formerly DocsClaw) consuming ~10 MiB per pod. ConfigMap-driven with A2A protocol, MCP servers, and OCI skill delivery."
tags: ["go", "kubernetes", "scale-out"]
showDate: false
showAuthor: false
showReadingTime: false
---

<img src="logo.svg" alt="Tarvik logo" width="120" height="113">

Tarvik is Estonian for the tool you need for a job. The project was
called DocsClaw until December 2026.

| | |
| --- | --- |
| **Language** | Go |
| **Footprint** | ~10 MiB per pod, [14 MiB on average while working](/benchmarks/) |
| **Track** | Scale out |
| **Organization** | [Red Hat Emerging Technologies](https://next.redhat.com/) |
| **Repository** | [redhat-et/tarvik](https://github.com/redhat-et/tarvik) |
| **Website** | [tarvik.dev](https://tarvik.dev) |
| **Status** | Active (checked December 2026) |

## Key features

- A2A protocol support
- MCP servers as tools
- OCI skill delivery via image volumes
- Multi-provider LLM support
- Agentic tool loops
- Session persistence
- ConfigMap-driven configuration

## Measured density

On the same two OpenShift workers, 400 Tarvik agents or 24 OpenCode
agents ran at the same time. With the same model, both gave answers of
the same quality in our test. The [benchmarks](/benchmarks/) page has
the setup, the numbers, and the caveats.

<div class="cta-row">

{{< button href="https://tarvik.dev" target="_blank" >}}
Visit website
{{< /button >}}

{{< button href="https://github.com/redhat-et/tarvik" target="_blank" >}}
Visit repository
{{< /button >}}

</div>
