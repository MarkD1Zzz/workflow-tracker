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

Claude：检测到论文项目（F:/论文/）。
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

### manuscript-check — 论文手稿完整性校验

学术论文手稿的六步闭环验证。当你质疑数据归属、架构命名、消融实验真实性或叙事一致性时自动触发。

| 步骤 | 操作 |
|------|------|
| 1. 溯源核查 | 以原始论文/代码为唯一真相来源，与手稿逐项对比 |
| 2. 影响面分析 | Grep 目标术语所有出现位置，评估修改波及范围 |
| 3. 批量修改 | 一次性同步修改 tex 正文、表格、配图脚本 |
| 4. 残留检查 | 修改后 grep 验证旧术语全文零命中 |
| 5. 一致性审计 | 检测段落间的数字/术语/证据矛盾 |
| 6. 记忆持久化 | 更新项目记忆文件，记录最终状态 |

**触发信号**: "核查 XX"、"这个实验跑过吗"、"XX 是我的工作不是引用"、"XX 从未存在"、"配图需要改吗"

**作用域**: `F:/论文/` 论文项目（硬编码 RFS/EAAI 已知架构事实，避免重复核查）。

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

基于 [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) 框架构建。灵感来源于焊接缺陷分类、ConvNeXt-FAA 论文研究、spot_welding_gan GAN 训练三个真实项目的实验管理需求。

---

## 更新日志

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
