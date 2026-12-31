# T1.5 · AI Infrastructure Research

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Working out what AI agents run on: what each layer underneath them does and where it is heading**. **Research**: just launched, first round not started.

| | |
|---|---|
| **Problem** | An AI agent needs a whole stack of services underneath it. I do not yet have a clear map of what each layer does and how the layers fit together. |
| **What I built** | A first working map that splits the stack into five layers, listed below. |
| **Key choice** | Look at all five layers side by side rather than one category of tool, so they can be compared with each other. |
| **Results** | None yet: no experiments, and no tool, company or product has been compared, so nothing here is a recommendation. |
| **My part, AI's part** | Claude Code drafted the first five-layer map and the project files. I decide what gets researched, how wide the scope is and what is published, and I accept or reject every change. |
| **What went wrong, and limits** | The project was first written up as a study of one category of tools; that was too narrow, and it was widened to the whole stack the same day. Limits: the five layers are a working split and will change as the research comes in. |
| **Tools** | Claude Code |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-5/)

## The idea

An AI agent is a program that calls tools on its own and works through a task step by step. What it calls and runs on is its infrastructure: not a product people use directly, but the layer that developers connect their agents to.

The first version has five layers:

- **Compute and inference:** where the model runs, and on whose machines.
- **Memory and data:** how an agent remembers things and finds the material it needs.
- **Tools and action:** how an agent browses the web, runs code and calls other software.
- **Orchestration and runtime:** how a long chain of steps is arranged and finished, and how several agents work together.
- **Observability and evaluation:** how to see what an agent did, how well it did it and what it cost.

## Status

- **Done:** the first five-layer map.
- **Next:** settle what the first round studies, then start it.

It is a track under [T1 · AI Mini Lab](https://github.com/Zeeekrom/ai-mini-lab), part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you build or use anything in these layers, I would like to hear which parts matter most to you: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 31 December 2026. An independent personal study, not affiliated with or endorsed by any vendor.

© 2026 AI Infrastructure Research. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
