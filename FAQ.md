# ❓ FAQ

## 这和 second-perspective-open 是什么关系？

- **second-reality**（本仓库）：可运行的虚拟世界本体——被审计对象。
- **[second-perspective-open](https://github.com/nohn3043-arch/second-perspective-open)**：第二视角审计引擎——中立裁判，24 维合规审查 + NOMOS 第 25 维二阶因果审计（合计 25 维），可按需对任意世界实例运行。

## 需要什么依赖？

Python ≥ 3.8；核心运行时唯一依赖 `cryptography`（Ed25519 签名）；GUI 演示额外需要 `pygame`。无 GPU、无数据库服务依赖，任意硬件可跑。

## "真实"在这里指什么？

**结构性真实**：真实不是"数值等于地球"，而是"规则不可被后台偷改"。判据是现实基线 R1–R5（创世锁定 · 全域一致 · 因果闭合 · 公示即执行 · 声明完备），不达标的世界不予接入。

## 有镜像吗？

- 主仓库：GitHub `nohn3043-arch/Second-Reality`
- 镜像：Gitee `nohn-ecosystem/SPL-virtual-world-core`
- 另有 `nohnai` 组织镜像 `NOHN-AI/SPL-virtual-world-base`

## 世界观设定的权威源在哪？

主仓库 `GLOSSARY.md`（术语）、`demo/` 的代码常量（玩法数值）与 `.world_data/`（世界数据）。wiki 页面是导览，口径冲突时以主仓库为准；[[玩法机制]] 里引用的数值都标了核对日期。

## [待补充] 更多问题

- 运行报错排查
- 账号找回（3/5 社交恢复）实操

纪元的预演成本、冻结生育与"每 5 年世代补齐"为什么是防挂死设计，已经写在 [[玩法机制]] 的「纪元与世代」一节。
