# T1.5 · AI 基础设施研究（AI Infrastructure Research）

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**研究 AI 智能体底下那一层**

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、结构图、数据和关键代码。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t1-5/)

## 想法

AI 智能体是能自己调用工具、一步步把事做完的程序。它调用的、跑在上面的那些东西，就是它的基础设施：不是给人直接用的产品，而是做智能体的开发者把智能体接上去的那一层，通过 API 或 MCP 接入（MCP 是一种公开协议，让 AI 用统一的方式调用外部工具和数据）。

T1.5 研究的是这一整层，不只其中一块。第一版把它分成五层：

- **算力和推理**
- **记忆和数据**
- **工具和行动**
- **编排和运行**
- **观测和评测**

目的是弄清每一层管什么、往哪走。它是 [T1 · AI Mini Lab](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md) 下面的一个专项。

## 边界

- **还没有结论。** 没有比较或评估过任何工具、公司或产品，这里写的都不是推荐。
- **五层是暂定的分法**，不是定论；研究有了结果会再改。

## 状态

2026 年 12 月 11 日立项，第一轮研究还没开始，目前没有结论、实验或代码。下一步是第一轮研究，有了结果再更新这一页。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是在做或在用这几层里的东西，很想听听你觉得哪些地方最要紧：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 14 日。这是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。

© 2026 AI Infrastructure Research，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
