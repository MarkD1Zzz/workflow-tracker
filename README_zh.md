# workflow-tracker

> ML/AI 实验工作流自动记录 — 无需手动记日志。实时检测实验行为，结构化存储，一键生成进展报告。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skills.sh](https://img.shields.io/badge/skills.sh-workflow--tracker-orange)](https://skills.sh)

[English](README.md)

---

## 解决什么问题？

做 ML 实验时的常见痛点：
- 跑了几十个实验，两周后忘了参数和结论
- 记录散落在聊天、终端输出、脑子里，无法汇总
- 写周报或进展汇报时要重新翻找所有实验记录
- 论文的 CHANGELOG 和实验日志格式不一致

**workflow-tracker 自动解决以上所有问题** — 检测到实验行为即静默记录，零额外操作。

---

## 安装

```bash
npx skills add workflow-tracker -g
```

或从本地安装：

```bash
git clone https://github.com/MarkD1Zzz/workflow-tracker.git
npx skills add ./workflow-tracker -g
```

需要：Node.js ≥ 18，Claude Code 或兼容代理。

---

## 功能

### 自动检测 & 静默记录

检测到以下信号自动触发，不打断工作流：
- 运行训练/评估脚本
- 精度/F1/loss 等指标变化
- 参数变更（"把 lr 改成 0.001"）
- 口述实验结论（"试了 X，结果是 Y"）

### 双模式输出

| 项目类型 | 识别信号 | 输出文件 |
|---------|---------|---------|
| **工程项目** | `data/train/`、`train.py`、`pipeline` 等 | `workflow.json` + `workflow.md` |
| **论文项目** | `tex/`、`manuscript`、`figures/` 等 | `CHANGELOG.md` + `experiment_log.md` |

### 三级结构

```
阶段（Phase）→ 任务（Task）→ 实验（Experiment）
```

每条实验自动提取：假设 / 方法 / 参数 / 结果（含 delta） / 结论 / 标签

### 报告生成

说"生成报告"即可，自动产出：
- **论文项目**：更新 CHANGELOG.md + experiment_log.md
- **工程项目**：生成 `.docx.json` + `.pptx.json` 中间格式（后续用任意工具渲染）

---

## 使用示例

### 场景一：工程项目 — 分类器替换

```
你：把 Stage 2 的 MLP 换成 SVM(linear, C=1)，精度从 93.75% 提到 94.79%，SVM 是确定性的

Claude：已记录。SVM(linear) → SUCCESS，delta +1.04pp。
       → workflow.json + workflow.md 已更新
```

### 场景二：论文项目 — 消融实验

```
你：跑完了注意力模块消融，SE 94.2%, CBAM 94.8%, FAA 96.1%

Claude：检测到论文项目。
       → CHANGELOG.md 追加时间线条目
       → experiment_log.md 追加详细实验记录
```

### 场景三：生成报告

```
你：把最近两周的工作生成汇报

Claude：已生成 report_20260614.docx.json + report_20260614.pptx.json
        可运行 node render.js 或 python render.py 渲染为最终文件
```

---

## 输出格式

### workflow.json（工程项目）

```json
{
  "project": "焊接缺陷分类",
  "updated": "2026-06-14T14:30",
  "phases": [{
    "name": "Phase 1: 精度优化",
    "status": "in_progress",
    "tasks": [{
      "name": "Task 1.1: 分类器替换",
      "status": "completed",
      "experiments": [{
        "date": "2026-06-14",
        "title": "SVM(linear)替代MLP",
        "method": "SVC(kernel='linear', C=1, class_weight='balanced')",
        "params": {"kernel": "linear", "C": 1},
        "results": {"baseline": 93.75, "new": 94.79, "delta": 1.04},
        "conclusion": "SUCCESS",
        "tags": ["classifier", "svm", "breakthrough"]
      }]
    }]
  }]
}
```

### CHANGELOG.md（论文项目）

```markdown
## 2026-06-14 — 注意力模块消融实验

### 背景
比较 SE / CBAM / FAA 三种注意力模块在 NEU-DET 上的表现。

### 结果
| 模块 | 准确率 | 相对 SE 提升 |
|------|--------|-------------|
| SE   | 94.2%  | 基线        |
| CBAM | 94.8%  | +0.6pp      |
| FAA  | 96.1%  | +1.9pp      |

### 结论
FAA 显著优于 SE 和 CBAM，消融实验验证了注意力冗余假设。
```

---

## 工作原理

1. **项目类型识别**：扫描目录结构（`tex/`→论文，`data/train/`→工程）
2. **信号检测**：对话中匹配实验关键词 + 数值变化模式
3. **批量写入**：积累到一轮实验结束，一次性写入文件（避免频繁 IO）
4. **delta 自动计算**：看到新旧数值自动算差值
5. **标签自动分类**：根据方法类型自动加 `architecture`/`hyperparameter-tuning`/`classifier`/`data-augmentation` 等标签

---

## 适用场景

- 深度学习模型训练与调优
- 学术论文的消融实验管理
- GAN/VAE/Diffusion 等生成模型迭代
- 计算机视觉分类/检测/分割任务
- 任何需要记录"试了什么→结果如何→结论是什么"的 ML 工作流

---

## 子技能

### manuscript-check — 学术手稿完整性校验器

面向学术论文的六步结构化审计流程。专门捕捉那些多轮自查也容易漏掉的错误：表格删行后正文计数未同步、配图脚本里的指标值仍是旧版本、对比图中混用不同损失函数的结果、叙事表述与数据实际支持的方向不一致。

**检查维度：**

| 审计项 | 目标 | 示例 |
|--------|------|------|
| 数据溯源 | 表格每一行是否对应真实实验 | "这个消融到底跑没跑过？" |
| 架构归属 | 组件命名与原始来源一致 | "这个模块是我们的还是引用别人的？" |
| 跨文件一致性 | 手稿 ↔ 配图脚本 ↔ 实验记录 | `fig1_scatter()` 里的 F1 与 Table 2 是否吻合 |
| 对比公平性 | 同图对比的方法使用相同损失函数 | "CE Loss 基线和 CB Focal Loss 方法放一张图？" |
| 陈旧计数 | 删行后计数、multirow 数值是否同步 | `\multirow{N}` 的 N 是否还正确 |
| 叙事漂移 | 各段落间结论无矛盾 | "backbone-dependent" vs "普遍冗余" |

**工作流：** 溯源核查 → 影响面 grep 分析 → 一次性批量编辑（tex + 表格 + 配图脚本） → 残留清除 → 脚本-表格数据交叉审计 → 记忆持久化。

**触发信号：** "核查一下"、"这个实验跑过吗"、"这个模块从来没存在过"、"配图需要改吗"、"检查一致性"。

**作用域：** 自动检测当前论文项目目录。架构事实按项目首次运行时提取并缓存，不硬编码。

---

## 仓库结构

```
workflow-tracker/
├── SKILL.md               # 技能主文件（Claude Code 加载入口）
├── SKILL_EN.md            # 英文技能定义
├── README.md              # 英文文档
├── README_zh.md           # 本文档（中文）
├── LICENSE                # MIT 许可证
├── evals.json             # 6 个测试用例，25 条断言
├── .gitignore
└── manuscript-check/      # 子技能：论文手稿完整性校验
    └── SKILL.md           # 六步验证工作流
```

---

## 开发

### 运行测试

```bash
cd workspace/iteration-2
python grade_all.py
```

### Benchmark（v2）

| 指标 | 数值 |
|------|------|
| 平均响应时间 | 131s |
| 平均 Token | 27k |
| 通过率（6个测试用例） | 100% |
| 论文模式 | ✓ |
| JSON 中间格式 | ✓ |

---

## License

MIT © 2026

---

## 致谢

基于 [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) 框架构建。灵感来源于计算机视觉、缺陷检测、生成模型等真实 ML 项目的实验管理需求。

---

## 更新日志

### v1.2.0 (2026-06-17)
- **增强**: `manuscript-check` — 脚本-表格数据交叉审计、对比公平性检查、已知陷阱参考表
- **修复**: 移除所有硬编码本地路径和项目相关事实；改为自动检测 + 按项目缓存
- **改进**: README 子技能文档增加审计维度表和具体示例

### v1.1.0 (2026-06-16)
- **新增**: `manuscript-check` 子技能 — 论文手稿六步完整性校验
  - 溯源原始论文与手稿交叉比对 + grep 影响面分析
  - 多段落批量编辑（tex 正文 + 表格 + 配图脚本同步修改）
  - 改后残留检查 + 叙事一致性审计
  - 自动记忆文件持久化
- **改进**: 首次加载论文项目时自动初始化 CHANGELOG.md + experiment_log.md

### v1.0.0 (2026-06-14)
- 初始发布
- ML 实验自动检测 & 静默记录
- 双模式输出：工程（`workflow.json` + `workflow.md`）/ 论文（`CHANGELOG.md` + `experiment_log.md`）
- 三级结构：Phase → Task → Experiment
- 报告生成：`.docx.json` + `.pptx.json` 中间格式
