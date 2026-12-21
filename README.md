# T1.5 · AI Infrastructure Research

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Studying the layer underneath AI agents**. **Research**: just started, no findings yet.

| | |
|---|---|
| **Problem** | AI agents depend on a stack of services underneath them, and I do not have a clear map of what each layer is for or where it is heading. |
| **What I built** | So far, only a first working split of that stack into five layers (compute and inference, memory and data, tools and action, orchestration and runtime, observability and evaluation). No experiments and no code yet. |
| **Key choice** | Study the whole stack, with the layers side by side, rather than one category of tool: the project was first logged as a narrow study, and I widened it on the day it started so the layers can be compared with each other. |
| **Results** | None yet. As of 14 December: 0 finished studies or experiments, and no tool, company or product has been compared. The only output is the five-layer map. |
| **My part, AI's part** | Claude Code drafted the first five-layer map and the project files. I set the question, widened the scope, and decide what gets researched and published; I accept or reject every change. |
| **What went wrong, and limits** | The project was first logged as a study of a single category of tools; I saw that was too narrow on the first day and widened it. Limits: there are no findings, and the five-layer split is provisional and will change as the research comes in. |
| **Tools** | Claude Code |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-5/)

## The idea

An AI agent is a program that calls tools on its own and works through a task step by step. What it calls and runs on is its infrastructure: not a product people use directly, but the layer that developers connect their agents to, through APIs or MCP (an open protocol that lets AI call outside tools and data in one standard way).

T1.5 studies that layer as a whole, not just one piece of it. The first version splits it into five layers:

- **Compute and inference**
- **Memory and data**
- **Tools and action**
- **Orchestration and runtime**
- **Observability and evaluation**

The aim is to understand what each layer is for and where it is heading. It is a track under [T1 · AI Mini Lab](https://github.com/Zeeekrom/ai-mini-lab).

## Limits

- **No findings yet.** No tool, company or product has been compared or assessed, and nothing here is a recommendation.
- **The five layers are a working split**, not a settled one; they will be revised as the research comes in.

## Status

Launched on 11 December 2026; the first round of research has not started. There are no findings, experiments or code yet. Next comes the first round of research, and this page will be updated once there are findings. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you build or use anything in these layers, I would like to hear which parts matter most to you: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 14 December 2026. An independent personal study, not affiliated with or endorsed by any vendor.

© 2026 AI Infrastructure Research. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
