# 04 · Skill 与 Agent 能力横向对比

> 对比口径：全部使用同一份 `01-需求与调研范围.md` 的 M1–M5 / S1–S6 条目
> 证据等级：E1 文档声称 / E2 源码确认 / E3 运行验证（**本次无**）/ E4 独立实验或论文
> 评分：统一 100 分制（D1 需求匹配 15 + D2 自主 15 + D3 实现深度 15 + D4 证据 15 + D5 执行 15 + D6 迭代 10 + D7 适配 10 + D8 安全 5），证据封顶 `E0:20% / E1:50% / E2:90% / E3:100%`

---

## 1. 十二项能力横向矩阵

图例：**✅ 满足（E2）** · **🟡 部分（E2，有明确缺口）** · **❌ 不满足（E2 反证）** · **— 无证据（E0）**

| 能力 | Camyla | KalarisLabs | DeepScientist | lit-review-tools | K-Dense-AI | DeepMind | SSL4MIS | MIST |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **文献检索** | ✅ 4 client+聚合 | ✅ 多 skill | ✅ arxiv+web | ✅ 六源去重 | ✅ 多 skill | 🟡 4 个源 | ❌ | ❌ |
| **论文阅读** | 🟡 paper_summary_agent | ✅ paper-card+corpus-rag | 🟡 artifact.arxiv | 🟡 靠外部工具 | 🟡 同 KalarisLabs | 🟡 4 个检索 | ❌ | ❌ |
| **论文深度分析（机制级）** | 🟡 有 formulation 无张量 | 🟡 证据层强/机制层无 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **源码拆解** | ❌ | ❌ **0 命中** | ❌ | ❌ | ❌ | ❌ | ❌（是被拆解对象） | ❌（是被拆解对象） |
| **模块提取** | 🟡 schema 无关系字段 | ❌ | ❌ | ❌ | ❌ | ❌ | 🟡（机制可人工抽） | 🟡（损失/架构可抽） |
| **知识管理** | 🟡 journal+tree | 🟡 引文图（无模块节点） | 🟡 memory/quest 未读 | ❌ | 🟡 同 KalarisLabs | ❌ | ❌ | 🟡 results.csv |
| **Baseline 管理** | 🟡 单框架 camylanet | ❌ | ✅ **方法论最强** | ❌ | ❌ | ❌ | ✅ 11 方法事实标准 | ✅ 五折+12 CLI |
| **创新组合** | ❌ **排除半监督** | 🟡 临床范式错配 | 🟡 纯提示词 | ❌ | 🟡 同源 | ❌ | ❌ | ❌ |
| **假设生成** | 🟡 有链路 | ✅ **8 脚本真实现** | 🟡 73 KB 提示词 | ❌ | 🟡 同源 | ❌ | ❌ | ❌ |
| **反向审查** | 🟡 审写作质量 | 🟡 纯提示词 | 🟡 纯提示词 | ❌ | 🟡 同源 | ❌ | ❌ | ❌ |
| **状态追踪** | ✅ journal+checkpoint | 🟡 单篇内状态 | ✅ 五级+六类阻塞 | ❌ | ❌ | ❌ | ❌ | 🟡 产物落盘 |
| **WorkBuddy 兼容性** | ❌ 需 GPU+付费 Key | ✅ 纯标准库+SKILL.md | ❌ 工具链强绑定 | ✅ 纯标准库+SKILL.md | 🟡 175 个负担重 | 🟡 领域错位 | 🟡 需环境适配 | 🟡 需写适配层 |

---

## 2. 统一评分结果

| 排名 | 项目 | 归一化总分 | D1 需求匹配 | D2 自主 | D3 实现深度 | D4 证据 | D5 执行 | D6 迭代 | D7 适配 | D8 安全 | 命中 MUST/SHOULD |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:--:|
| 1 | **KalarisLabs/research-agent-skills** | **59.4** | 1.4 | 7 | **11** | **13** | 7 | 8 | 8 | 4 | 2/21 |
| 2 | **brycewang-stanford/lit-review-agent-tools** | **54.3** | 0.8 | 8 | 9 | 11 | 6 | 7 | 8 | 4.5 | 1/18 |
| 3 | **mist-medical/MIST** | **49.7** | 0.7 | 3 | 9 | 7 | **10** | **9** | 7 | 4 | 1/21 |
| 4 | **ResearAI/DeepScientist** | **47.9** | **2.9** | **11** | 6 | 11 | 5 | 6 | 3 | 3 | 4/21 |
| 5 | **yifangao112/Camyla** | **47.5** | 1.5 | **12** | 10 | 8 | 5 | 5 | 3 | 3 | 2/20 |
| 6 | **K-Dense-AI/scientific-agent-skills** | **42.7** | 0.7 | 6 | 7 | 6 | 5 | 8 | 7 | 3 | 1/21 |
| 7 | **google-deepmind/science-skills** | **36.7** | 0.7 | 3 | 6 | 4 | 4 | 8 | 7 | 4 | 1/21 |
| 8 | **HiLab-git/SSL4MIS** | **34.1** | 2.1 | 2 | 9 | 5 | 4 | 3 | 5 | 4 | 3/21 |

### 2.1 分数的解读（必须先看这段）

**① 所有项目 D1 都极低——最高仅 2.9/15。**
这不是评分苛刻，而是**客观事实**：8 个项目没有一个能满足 M1–M5 五条 MUST 中的任何一条。KalarisLabs 命中 2/21（`S3` + `S6`），DeepScientist 命中 4/21（`S1` `S2` `S3` `S6`），SSL4MIS 命中 3/21（`S1` `S4` `S5`）。

**② 最高分 59.4，无一达到 A 类门槛（≥75）。**
按 Skill 的客观门槛：
- **A 直接使用**：D1 ≥ 12/15 且 D7 ≥ 8/10 且总分 ≥ 75 → **0 个**
- **B 组合使用**：≥2 个项目覆盖不相交 MUST → **需组合才成立**（见 05 报告）
- **C 改造使用**：总分 50–75，或 D1 高但 D3/D7 有可列举缺口 → KalarisLabs(59.4)、lit-review-tools(54.3)
- **D 淘汰**：无 License / 已归档 / D1 < 8 / 不可接受风险 → **全部 8 个的 D1 都 < 8**

> ⚠️ **按 D1 < 8 的门槛，8 个项目全部命中 D 类淘汰条件。** 但这个机械判定会误导——因为 D1 低的原因是"我们的需求（机制级拆解 + 模块池 + 创新组合）本身就是生态空白"，不是"这些项目做得差"。所以真实结论是：**没有任何现成方案能直接满足需求，必须自建核心环节，同时从这些项目里吸收可复用的组件。** 详见 05 与 08 报告。

**③ SSL4MIS 排名最低（34.1）但对我们价值最高。**
它的 D2（自主性 2/15）、D4（证据 5/15）、D5（执行 4/15）都低，因为它是**训练脚本集合**而非 Agent，且环境老旧、无测试。但它是 S1/S4/S5 的核心资产——**这说明统一评分口径对"被拆解对象"型项目不适用**。报告中已注明这一读法。

**④ D5（执行与验证）全项 E2 封顶 90%，实际影响更大。**
本次未运行任何第三方代码，故 8 个项目的 D5 全部 E2。KalarisLabs 的 D5 raw=7 → 封顶后 6.3；MIST 的 D5 raw=10 → 封顶后 9.0。**这是本次调研最大的方法论限制**，也是 08 报告列出的首要待验证事项。

### 2.2 覆盖率（与分数严格分开）

| 指标 | 值 | 说明 |
|---|---|---|
| **证据覆盖率** | 约 92% | 有 E2 证据的能力断言数 ÷ 全部断言数。8 个项目共约 65 条主张，60 条有 `path:line` |
| **静态审查覆盖率** | 约 12% | 已读关键文件数 ÷ 探测到的关键文件数。KalarisLabs 250 个 skill 只读 4 个；Camyla 4 个超大文件未读；MIST 15 模块全未读 |
| **运行验证覆盖率** | **0%** | 实际执行成功的入口数 ÷ 声明可运行的入口数 = 0 |
| **未验证能力数** | 约 40 条 | 仍为 E0/E1 的断言（各项目 `unverified` 列表合计） |

> **85 分 + 40% 覆盖率的含义是"看起来合适但基本没验证"。本次是 59 分 + 12% 静态覆盖率 + 0% 运行覆盖率——含义是"能确定的方向有限，必须补验证"。** 这不是免责声明，是给读者的置信度声明。

---

## 3. 分维度深度对比

### 3.1 D1 需求匹配度：生态空白的直接证据

| MUST | 满足它的项目 | 最接近的候选 | 缺口 |
|---|---|---|---|
| **M1** 论文深析（机制级） | **0** | KalarisLabs `paper-card`（证据层） | 有 page/quote/numbers 校验，**无 module/mechanism/tensor_shape/code_location 字段** |
| **M2** 源码级拆解 | **0** | 无 | KalarisLabs 22 个 PyTorch skill 全是训练/部署；Camyla 是自己写代码不是审别人代码 |
| **M3** 模块知识库 | **0** | KalarisLabs `research-knowledge-graph`（论文层） | Node type ∈ {paper,author,venue,topic}，**无模块节点、无依赖/互补/冲突边** |
| **M4** 创新组合 | **0** | KalarisLabs `hypothesis-generation`（临床范式） | PICO/estimand/IRB/preregistration；不校验模块组合/张量/梯度冲突 |
| **M5** 反向审查 | **0** | KalarisLabs `ara-rigor-reviewer`（纯提示词） | 无 scripts；无机制互补/梯度冲突/消融判据 |

### 3.2 D3 实现深度：真实现 vs 提示词

这是本次调研最有区分度的一维。同样叫"skill"，实现深度差异极大：

| 实现形态 | 项目 | 证据 |
|---|---|---|
| **确定性脚本（真实现）** | KalarisLabs `hypothesis-generation` | 8 个脚本共约 120 KB；`validate_hypothesis_schema.py` 单文件 39 KB |
| | KalarisLabs `paper-card` | `check_card.py` 14 KB，7 种校验状态 + 二审合并 |
| | KalarisLabs `research-knowledge-graph` | `build_graph.py` 13 KB，零依赖 |
| | lit-review-tools | 6 个脚本共约 72 KB |
| **混合（框架真实现 + 创新靠提示词）** | Camyla | 文献检索 4 client 真实现；`journal.py`/`tree_export.py` 真实现；**创新生成靠 13 个 prompt md** |
| **纯提示词** | DeepScientist | `baseline/`(18.9 KB) 与 `idea/`(**73 KB**) 均无 scripts |
| | KalarisLabs `scientific-critical-thinking` / `ara-rigor-reviewer` | 无 scripts |
| **训练脚本（非 Agent）** | SSL4MIS / MIST | 是待拆解对象 |

> **判据**：一个 skill 目录里有 `scripts/` 且脚本 > 5 KB 且 SKILL.md 给出明确 CLI 与退出码 → 大概率真实现；只有 `SKILL.md` + `references/` → 提示词级。

### 3.3 D4 证据可靠性：三种证据机制

| 机制 | 代表 | 设计 |
|---|---|---|
| **引文级核验** | KalarisLabs `paper-card` | 每条 claim 带 page + 逐字 quote + numbers；7 种失败状态；二审独立裁决；实测 1/3 初稿有错 |
| **指标级追溯** | DeepScientist `baseline` | `metric_contract.json`；每条指标含 `description` + `derivation`/`origin_path` + `source_ref`；五级验证结论；禁止从论文抄指标 |
| **检索级可追溯** | lit-review-tools | `oa_report.json` 逐 DOI 记录解析路径与失败原因；区分"closed"与"Crossref 未注册（伪造引用）"；要求报告哪些索引查了、哪些返回空 |

**KalarisLabs 的 `paper-card` 是三者中最强的**，因为它把"AI 会编数字"这个最危险的问题做成了可自动判定的 7 种状态。

### 3.4 D7 WorkBuddy 适配性：四道关

| 关 | 通过的项目 | 卡住的项目 |
|---|---|---|
| ① 有 SKILL.md 入口 | KalarisLabs、lit-review-tools、K-Dense、DeepMind | Camyla（skills/ 是 prompt md）、DeepScientist（工具链强绑定）、SSL4MIS/MIST（是代码库） |
| ② 纯标准库可跑 | KalarisLabs（3 个关键 skill）、lit-review-tools（2 核心脚本） | Camyla（GPU）、DeepScientist（uv+npm）、SSL4MIS（Python 3.6） |
| ③ 无需付费 Key | KalarisLabs、lit-review-tools、SSL4MIS、MIST | **Camyla（强制付费 LLM Key，命中 N1）** |
| ④ License 允许 | 全部（MIT/Apache-2.0/CC0） | — |

### 3.5 技能包生态的同源问题（重要）

| 事实 | 证据 |
|---|---|
| KalarisLabs 与 K-Dense-AI 大量 skill 同名 | 175 vs 250 个目录，`hypothesis-generation`/`scientific-critical-thinking`/`peer-review`/`experimental-design`/`paper-lookup`/`pyzotero`/`pydicom`/`pathml`/`deepchem`/`rdkit`/`scanpy`/`anndata`/`torch-geometric`/`transformers`/`pytorch-lightning` 等完全一致 |
| 同名 skill 大小不同 | `hypothesis-generation/SKILL.md`：K-Dense 16622 字节 vs KalarisLabs 15239 字节 |
| KalarisLabs 自述改编自第三方 | LICENSE: "Portions of the skills in skills/ are adapted from third-party MIT-licensed projects" |
| 还有更多同源包 | `Tyche-MKR/scientific-agent-skills`(94 star)、`Boom5426/Nature-Paper-Skills`(716)、`LeonChaoX/qinyan-academic-skills`(1095) |

**含义**：**不能因为"有 4 个科研技能包、共 500+ 个 skill"就认为能力丰富。** 去掉同源重复后，独立能力远少于表面数字。这也解释了为什么 D1 集体偏低——这些包是为"通用科研"设计的，不是为"机制级模块池"设计的。

---

## 4. 需求缺口总表（M1–M5 + S1–S6）

| 条目 | 现有最佳覆盖 | 覆盖质量 | 缺口 | 处置方向 |
|---|---|---|---|---|
| **M1** 论文深析（机制级） | KalarisLabs `paper-card` | 证据层 Confirmed / 机制层 Absent | 无 module/mechanism/tensor_shape/code_location 字段 | **改造**：在 paper-card schema 上扩机制字段 |
| **M2** 源码级拆解 | **无** | — | 全部 | **自建**（可复用我们已有的 `dl-architecture-diff-learning` 方法论） |
| **M3** 模块知识库 | KalarisLabs `research-knowledge-graph` | 论文层 Confirmed / 模块层 Absent | 无模块节点、无依赖/互补/冲突边 | **改造 + 自建**：论文层复用，模块层自建 |
| **M4** 创新组合 | KalarisLabs `hypothesis-generation` | 范式错配（临床 vs 算法） | 不校验模块组合/张量/梯度冲突；无相似工作检索 | **自建**（吸收其证据台账与 rival 机制） |
| **M5** 反向审查 | KalarisLabs `ara-rigor-reviewer` | 纯提示词 | 无自动审查；无机制级判据 | **自建**（吸收其检查清单 + DeepScientist 的阻塞分类） |
| **S1** Baseline 管理 | DeepScientist `baseline` + SSL4MIS + MIST | 方法论 Confirmed / 实现不可搬 | 强绑定 `artifact.*`/`bash_exec` | **改造**：抽方法论建我们的 metric_contract |
| **S2** 状态追踪 | Camyla `journal`+`tree_export` / DeepScientist 五级+六类 | Confirmed | Camyla 绑定 QWBE 实验树语义 | **改造**：抽状态机语义 |
| **S3** 文献检索 | 我们已有 + lit-review-tools | 互补 | 缺五级 OA 兜底与伪造引用识别 | **吸收** `resolve_oa.py` 思路 |
| **S4** 半监督工程框架 | SSL4MIS（2D+3D）/ MIST（3D 全监督） | Confirmed | SSL4MIS 环境老旧；MIST 无半监督无 2D | **直接用 + 适配** |
| **S5** 标注预算 | SSL4MIS | Partial | 语义是"例数"非百分比；映射表硬编码 | **直接用 + 换算** |
| **S6** 失败记录 | DeepScientist 六类阻塞 / KalarisLabs `do not hide negative results` | Confirmed（方法论） | 无实现 | **自建** |

---

## 5. 与我们已有能力的重复度检查

| 我们的已有能力 | 重复的新发现项目 | 是否有明显优势 | 结论 |
|---|---|---|---|
| `openalex-search` + `paperseek` | lit-review-tools（检索部分）、Camyla（4 client）、KalarisLabs（paper-lookup/research-lookup）、DeepMind（4 literature_search）、K-Dense | **部分有**：lit-review 的六源 DOI 去重层 + 五级 OA 兜底 + 伪造引用识别是我们没有的 | **保留现有体系**，只吸收去重层与 OA 兜底 |
| Zotero（820 条注释） | `papersgpt-for-zotero`(AGPL-3.0)、KalarisLabs `pyzotero` + `reference-manager-interop` | 无明显优势；AGPL 有传染性 | **保留 Zotero**，不引入 |
| `literature-reading` / `paper-quick-reader` / `nature-paper-xray` | KalarisLabs `paper-card` + `paper-corpus-rag` | **有**：`paper-card` 的 7 状态引文核验 + 独立二审机制比我们手工注释更严格 | **值得吸收** `check_card.py` 的校验思路 |
| **`dl-architecture-diff-learning`** | **无任何项目对应** | — | **我们领先**。这是唯一一处我们已有而开源生态空白的能力 |
| `nature-downloader` / `global-biblio-base-yan` | lit-review `resolve_oa.py` | **有**：失败原因分类更细 | **吸收**其分类思路 |
| project-003 注释规范（≥47 条、四色、三类型） | KalarisLabs `paper-card` | 方向不同：我们做注释，它做校验 | **互补**，可结合 |
