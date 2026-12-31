# T1.5 · AI 基础设施研究

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**弄清楚 AI 智能体底下靠什么在跑：每一层管什么，往哪走**。**研究**：刚立项，第一轮还没开始。

| | |
|---|---|
| **问题** | AI 智能体要跑起来，底下靠着一整套服务。每一层管什么、怎么配合，我还没有一张清楚的图。 |
| **我做了什么** | 先画了一张暂定的图，把这一套分成五层，见下面。 |
| **关键取舍** | 五层并排看，不只盯某一类工具，这样各层才能互相比。 |
| **结果** | 还没有：没做过实验，也没有比较过任何工具、公司或产品，这里写的都不是推荐。 |
| **我做的，AI 做的** | Claude Code 起草了第一版五层图和项目文件；研究什么、范围多大、公开什么由我定，每次接受或拒绝也由我定。 |
| **出过的问题和局限** | 立项时写成了只研究一类工具，当天就看出范围太窄，改成了整套。局限：五层只是暂定的分法，研究有了结果会改。 |
| **用了什么** | Claude Code |

<a href="images/poster.zh.jpg"><img src="images/poster.zh.jpg" width="300" alt="一页海报"></a>

**一页海报** · [English](images/poster.en.jpg)

> [!IMPORTANT]
> **想看完整的项目材料？** 设计说明、结构图、数据和关键代码都在里面。如果你有我的简历，点简历里的“Project notes”就能直接查看；也可以留个邮箱，我给你开通。
>
> [![找我要项目材料](https://img.shields.io/badge/%E6%89%BE%E6%88%91%E8%A6%81%E9%A1%B9%E7%9B%AE%E6%9D%90%E6%96%99-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已经开通？登录 →](https://img.shields.io/badge/%E5%B7%B2%E7%BB%8F%E5%BC%80%E9%80%9A%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t1-5/)

## 想法

AI 智能体是能自己调用工具、一步步把事做完的程序。它调用的、跑在上面的那些东西，就是它的基础设施：不是给人直接用的产品，是开发者把智能体接上去的那一层。

第一版分成五层：

- **算力和推理**：模型在哪里跑，由谁来算。
- **记忆和数据**：智能体怎么记住东西，怎么找到要用的资料。
- **工具和行动**：智能体怎么上网、跑代码、调用别的软件。
- **编排和运行**：一长串步骤怎么安排、怎么跑完，几个智能体怎么配合。
- **观测和评测**：怎么看它做了什么、做得好不好、花了多少。

## 状态

- **做完的**：第一版五层图。
- **下一步**：定下第一轮研究什么，再开始。

它是 [T1 · AI Mini Lab](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md) 下面的一个专项，属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是在做或在用这几层里的东西，很想听听你觉得哪些地方最要紧：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 31 日。这是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。

© 2026 AI Infrastructure Research，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
