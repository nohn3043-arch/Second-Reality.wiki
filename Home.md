<div align="center">

# 🌌 Second Reality Wiki

**虚拟世界与元宇宙基础设施 · 知识库**

</div>

> **本 wiki 的定位**：承载不随代码版本变化的内容——世界观、玩法、FAQ。
> 架构与部署等工程文档随代码走，见主仓库 [docs/](https://github.com/nohn3043-arch/Second-Reality/tree/main/docs)（HLD、云部署）与 [README-zh](https://github.com/nohn3043-arch/Second-Reality/blob/main/README-zh.md)。

---

## ✦ 导航

| 页面 | 内容 |
|---|---|
| [[世界观]] | 原始框架 · 五条元基 · 宪法—法律—桥 三级栈 · 现实基线 R1–R5 |
| [[玩法机制]] | demo 运行方式 · 开局三屏 · 成长与生存 · 纪元预演 |
| [[FAQ]] | 与二视角仓库的关系 · 依赖 · "结构性真实"是什么 · 镜像 |

**外部入口**

- [术语表 GLOSSARY](https://github.com/nohn3043-arch/Second-Reality/blob/main/GLOSSARY.md) —— 每个术语一句人话（在主仓库维护，随代码走）
- [second-perspective-open](https://github.com/nohn3043-arch/second-perspective-open) —— 第二视角审计引擎（中立裁判）

---

## ✦ 30 秒快速开始

```bash
git clone https://github.com/nohn3043-arch/Second-Reality.git
cd Second-Reality
pip install cryptography        # 核心运行时唯一依赖；GUI 演示额外需要 pygame
python demo/virtual_world.py    # 社会仿真演示（60×60 网格，30 个智能体）
```

无头 + 审计：`python demo/virtual_world.py --headless --ticks 100 --audit`

---

## ✦ 高频术语速查

| 术语 | 一句话 |
|---|---|
| **Constitution（宪法）** | 世界的公理和十条治理法，创世那刻锁死，谁都不能改 |
| **Soul hash（灵魂哈希）** | 由创世证明推导的唯一身份指纹——一个灵魂，一个哈希 |
| **Reality Baseline（R1–R5）** | 判断虚拟世界"算不算真实"的五条标准 |
| **NOMOS** | 二阶因果审计内核：十算子流水线复算五条元基，构成第 25 维审计 |

完整术语见 [GLOSSARY.md](https://github.com/nohn3043-arch/Second-Reality/blob/main/GLOSSARY.md)。

---

## ✦ 维护约定

- wiki 页面用 `[[页面名]]` 互链；改动世界观口径时，先改主仓库 `GLOSSARY.md`，wiki 跟随。
- 带 `[待补充]` 标记的段落表示内容未定稿，欢迎直接改。
