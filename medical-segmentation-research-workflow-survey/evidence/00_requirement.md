# 00_requirement.md — 需求书

> 调研轮次：`2026-12-06-ssl-medseg-workflow`
> 模式：**全面**（用户明确要求"充分调研 / 不能只调研五个项目 / 主动发现更多 / 多组关键词多渠道"）
> 预算：候选池 15–60；深审 4–8 个；一跳扩展额外 ≤ 10
> Skill：`skill-researcher` V1.0 Trial（`1.0.0-trial`），安装于 `C:\Users\yan27\.workbuddy\skills\skill-researcher\`

---

## 1. 真实问题

我们要建的不是"又一个论文搜索工具"，而是一条**面向半监督医学图像分割的创新研究工作流**。真正卡住的地方是：读完论文之后，**机制拆不出来、模块存不住、组合没依据、方案没人审**。具体表现为四件事：

1. 论文读完只剩"创新点三条"，落不到**独立机制级别**（损失函数、一致性约束、伪标签筛选、不确定性估计、边界优化、对比学习、多尺度融合、特征交互……），更落不到**源码的哪个文件哪个类**。
2. 拆出来的模块没有结构化档案，久了退化成**名称清单**，无法支撑"这两个机制互补还是冲突"的判断。
3. 创新方案靠拍脑袋拼模块，**没有相似工作排查、没有反向审查**，容易把"简单拼接/换位置/改名"当成原创。
4. Baseline 散在各处，不知道**哪个 Baseline 的哪个位置适合插哪个模块**。

因此本次调研要回答的是：**别人已经做好的科研工作流 / Agent / Skill / 开源系统里，哪些能力真实存在（落到源码）、能直接复用、需组合、需改造，哪些根本没人做、必须自建。**

**输入 → 处理 → 输出 + 约束**：输入 = 论文 + 论文源码 + 已有 Zotero 文献库；处理 = 检索 → 深读 → 源码级机制拆解 → 模块池/ Baseline 库 → 机制横向比较 → 组合与新机制设计 → 创新性检索 → 独立反向审查；输出 = 有证据链的模块档案、Baseline 档案、创新候选方案（含消融设计）与审查结论；约束 = 全部在 WorkBuddy（Windows、无 Docker、Python）内执行，不引入其他执行平台作为核心环境。

---

## 2. 必要能力（MUST，≤ 5 条，每条可判定）

| ID | MUST | 怎么证明它满足（判定依据） |
|---|---|---|
| **M1** | **论文结构化深度分析**：能从一篇论文中抽出研究问题 / 动机 / 创新点 / 理论依据 / 网络结构 / 数学公式 / 关键机制 / 损失函数 / 训练策略 / 实验与消融 / 局限与未来方向，且**机制粒度到"独立机制"而非"创新点条目"** | 源码或 Skill 流程中存在对应的结构化抽取步骤与输出字段，且字段覆盖上述 ≥ 8 项；只有"总结这篇论文"提示词、无字段约束 → 不满足 |
| **M2** | **源码级模块拆解**：能定位论文对应开源代码，分析 PyTorch 网络结构，提取独立机制，给出模块输入输出与**张量维度**、关键代码位置（文件/类/函数/行）、模块依赖关系，并识别**代码实现与论文描述的差异** | 存在真实解析/追踪代码的实现（结构遍历、shape 推断、AST/hook/registry 等），且输出含代码位置与张量维度；仅"让模型读代码"提示词、无确定性处理 → 判 `Partial` |
| **M3** | **结构化模块知识库**：能维护"论文档案 + 横向模块专题"双层结构，模块档案含来源论文/机制原理/数学表达/网络位置/输入输出/张量维度/关键源码位置/依赖关系/适用条件/优缺点/2D-3D 适配/标注比例表现/可组合与冲突机制；**不是名称清单** | 存在 schema 定义 + 关系字段（依赖/互补/冲突）+ 双层关联机制；仅有 papers 列表 / 笔记文件夹 → 不满足 |
| **M4** | **创新组合与假设生成**：能从不同论文提取可组合机制，比较机制作用，识别互补与冲突关系，发现改造空间，提出多个创新组合并设计新机制，且**有文献依据与相似工作排查** | 存在机制比较 → 组合 → 相似性检索 → 方案生成的实现链路，且含"是否已有相似论文"的排查步骤；仅"给我几个创新点"提示词 → 不满足 |
| **M5** | **创新方案独立反向审查**：对方案逐项审查是否已有相似论文、是否只是简单组合、模块是否真互补、每个模块是否必要、结构与数据流是否可行、是否梯度冲突、是否引入噪声、预期收益是否有机制依据、能否消融验证、是否有论文贡献价值 | 存在独立审查角色/步骤与逐项检查清单，且与"生成"环节分离（不能自己生成自己审）；仅在提示词里说"请自我检查" → 不满足 |

---

## 3. 可选能力（SHOULD，缺了会怎样）

| ID | SHOULD | 缺了会怎样 |
|---|---|---|
| **S1** | **Baseline 库管理**：记录论文来源/代码仓库/网络结构/研究问题/优缺点/适用数据集/2D-3D/实验配置/可修改位置/适合引入的模块；多 Baseline 可比（结构兼容性、改造成本、潜在收益、实验难度、实现风险） | 每次组合都要重新判断"插哪"，创新方案落不到具体 Baseline |
| **S2** | **研究状态追踪**：待分析/已分析/已拆解/已归档/待组合/创新方案/已否决/待验证/验证失败/已保留 | 重复研究、方案遗失、失败经验无法复用 |
| **S3** | **文献检索与引用核验**：可作为现有 `openalex-search` + `paperseek` + Zotero 的**补充**（如 DOI 去重、全文获取、引用核验） | 不影响主线；**已有能力不重复建设** |
| **S4** | **半监督医学分割工程框架**：2D/3D 分割网络、半监督 Baseline、数据加载与预处理、训练接口、评估协议、实验复现、推理可视化 | 未来 Baseline 与实验验证要自己搭，工程量外溢 |
| **S5** | **标注预算敏感性**：支持分析机制在 5% / 10% / 20% 标注比例下的适用条件与组合方向 | 只能给"平均意义"上的机制建议，低标注场景结论可能反 |
| **S6** | **失败方案与负面结果记录** | 同一坑会踩第二次 |

---

## 4. 排除项（MUST-NOT，命中即出局）

| ID | MUST-NOT | 理由 |
|---|---|---|
| **N1** | 核心能力**强制**付费 API Key / 私有端点才能运行 | 不可持续、成本不可控；仅"可选增强"可接受 |
| **N2** | 无 License 且我们需要复用其代码 | 默认保留所有权利，只能借鉴设计、不能复制代码 |
| **N3** | 已归档，或最近推送早于 **2025-06-01**（超过 18 个月无更新） | 依赖与生态已漂移，结论不可靠 |
| **N4** | 核心能力必须依赖 GPU 集群 / Docker / 非 Windows 环境才能**审查**（注意：仅指审查阶段；训练阶段有 GPU 可用） | 我们的审查与知识沉淀必须在 WorkBuddy 本机完成 |
| **N5** | 把"自动训练模型 / 自动跑实验 / 自动写论文"当作核心目标的项目 | 与本次定位冲突；只提取其中有价值能力，不整体采用 |

---

## 5. 环境与验收

### 5.1 运行环境（**实测值**，2026-12-06）

| 项 | 实测 |
|---|---|
| OS / Shell | Windows 11，Git Bash（`Bash` 工具可用）+ PowerShell 5.1 |
| git | `2.55.0.windows.3`（可浅克隆，源码审查走本地，不吃 API 配额） |
| Python | `D:/python/python.exe` = **3.14.6**（本次调研脚本一律用它）；训练另用 `D:/anaconda/111/envs/torch311/python.exe`（2.5.1+cu121） |
| GitHub API | 未认证：core **56/60** 剩余（重置时间戳 1796567406）；search 10 次/分；**无 `GITHUB_TOKEN`/`GH_TOKEN`** → code search 可能 401 |
| `gh` CLI | **未安装、未登录** → 不依赖 `gh api` |
| GitHub MCP | `github` connector 已连接（备选路径） |
| 网络 | 可访问 api.github.com / github.com（克隆成功） |
| GPU | 审查阶段不需要；`nvidia-smi` 可用于训练阶段（与本次调研无关） |
| 磁盘 | C 27.1G / D 65.1G 紧张 → 克隆统一放 `E:/workbuddy干的坏事/缓存/`，浅克隆 `--depth 1` |

### 5.2 验收信号

这次调研算成功，必须同时满足：

1. 候选池 ≥ 15 个，来源可追溯（查询语句 + 时间 + 命中数），覆盖能力词 / 制品类型 / 生态聚合 / 领域词四类角度；
2. 至少 **5 个重点项目**完成源码级审查，每个至少读过入口文件 + 1 个核心实现文件，每条结论带真实 `path:line`；
3. 用户点名的 5 个项目（Camyla / lit-review-agent-tools / KalarisLabs research-agent-skills / MIST / SSL4MIS）**全部有裁决**，包括"不值得用"的结论；
4. 明确区分 E1（文档）/ E2（源码）/ E3（运行）/ E4（独立实验或论文），无升格；
5. 至少指出 2 处"README 说有、代码里没有"的宣传与实现差距，或明确写出"未发现不符"并说明搜索范围；
6. M1–M5 每条 MUST 都有处置结论（直接用 / 组合 / 改造 / 自建 / 不做），缺口表完整；
7. 9 个交付文件全部写入 `wenjianzhongzhuan` 仓库的 `medical-segmentation-research-workflow-survey/`，且远程可验证；
8. 调研结束后进入用户需求确认阶段，一次只问一个问题。

---

## 6. 关键词包（供阶段 2 使用）

**能力词**：`research agent`、`literature review agent`、`hypothesis generation agent`、`scientific discovery agent`、`paper analysis`、`code analysis agent`、`research workflow`、`idea generation`、`novelty assessment`、`peer review agent`、`citation verification`、`pytorch model analysis`、`architecture analysis`

**制品词**：`SKILL.md`、`agent skill`、`claude skill`、`mcp server`、`workflow`、`framework`、`toolkit`、`benchmark`、`cli`

**领域词**：`semi-supervised medical image segmentation`、`semi-supervised segmentation`、`medical image segmentation framework`、`nnU-Net`、`SSL4MIS`、`MIST`、`2D 3D medical segmentation`、`annotation budget`

**生态聚合**：`awesome research agents`、`awesome scientific agents`、`awesome ai scientist`、`awesome claude skills`、`awesome agent skills`、`awesome llm agents for science`

**代码级特征**（无 token 可能 401，届时如实记录）：`filename:SKILL.md research`、`filename:SKILL.md hypothesis`、`filename:SKILL.md paper`

**种子渠道（不走关键词，直接按 `owner/name` 核实）**：
`yifangao112/Camyla`、`brycewang-stanford/lit-review-agent-tools`、`KalarisLabs/research-agent-skills`、`mist-medical/MIST`、`HiLab-git/SSL4MIS`

---

## 7. 需求边界声明

- 本次**不**调研"医学图像分割算法本身好不好"（那是 project-018 的活），只调研**科研工作流 / Agent / Skill / 工程框架的能力**。
- 已有的 `openalex-search` + `paperseek` + Zotero + `literature-reading` + `paper-quick-reader` + `nature-paper-xray` 等**视为既有能力**，本次只判断"新发现的项目是否明显更强、是否值得补充"，**不重复建设**。
- 3D 视觉路线（DUSt3R/VGGT/SAM3 等）对本课题组属不可行方向，**不在调研范围**。
- 其他领域（化学、材料、生物信息）的科研 Agent 只作为"机制可借鉴"单独提出，**未经用户确认不纳入正式研究范围**。
