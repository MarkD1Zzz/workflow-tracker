---
name: manuscript-check
description: 论文手稿完整性校验。当用户质疑手稿中的数据归属、架构命名、消融实验真实性或叙事一致性时触发。自动执行溯源核查→跨文件grep→多段落同步编辑→残留检查→配图同步→记忆持久化的完整闭环。
---

# Manuscript Integrity Checker

学术论文手稿的六步完整性校验闭环。当用户质疑手稿中的数据、命名、归属或叙事一致性时触发。

## 触发

检测到以下信号即开始执行：

- 用户说"核查"/"核实"/"这个数据跑过吗"/"这个实验存在吗"
- 用户指出归属错误（"XXX 是我的工作，不是引用 YYY"）
- 用户指出命名错误（"XXX 从未存在"/"这是旧稿遗留"）
- 用户指出数据不存在（"没跑过"/"编的"/"这个消融没做"）
- 用户要求同步配图（"图需要改吗"/"涉及图了吗"）
- 用户要求叙事统一（"调整吧"/"不一致"）

## 六步闭环

### Step 1: 溯源核查

读取原始来源（原始论文/实验记录/代码），与当前手稿逐项对比。

```
操作: Read原始论文 → Grep关键术语 → 列出所有差异点
输出: 差异清单（位置、旧值、来源）
```

**关键原则**: 原始论文/代码是唯一真相来源。手稿必须与原始来源一致。

### Step 2: 影响面分析

对每个差异点，搜索手稿中所有出现位置，评估修改波及范围。

```
操作: Grep -i 目标术语 → 列出所有行号 → 标注每处是否需要改、怎么改
覆盖范围: Abstract、§正文、Table、Figure caption、脚本文件
```

### Step 3: 批量修改

按优先级一次性执行所有修改——先改 tex 正文，再改表格，最后改配图脚本。

**表格修改注意事项**:
- 删除行后记得更新 `\multirow{N}` 中的 N
- 删除缩写后更新 Table caption 的 Abbreviations

**配图脚本注意事项**:
- 脚本中的数据必须与手稿表格完全一致
- 修改后必须重新运行脚本生成图片

### Step 4: 残留检查

修改完成后，grep 验证旧术语在全文（含脚本）中零命中。

```
操作: Grep -i 所有旧术语 → 确认零命中或仅保留位置正确
例外: 在原始论文中合理的术语可保留（如作为架构描述而非消融变量）
```

### Step 5: 叙事一致性验证

检查修改后的段落之间是否存在逻辑矛盾。

**常见矛盾类型**:
| 类型 | 示例 |
|------|------|
| 数字矛盾 | Table 说5行但正文说3个变体 |
| 术语矛盾 | §4.1 说"普遍冗余"但 Conclusion 说"backbone-dependent" |
| 证据矛盾 | 消融数据不支持某结论但 benchmark 数据支持 → 需区分语境 |
| 标签矛盾 | Fig caption 描述与图中实际条形数不匹配 |

### Step 6: 记忆持久化

更新项目记忆文件，记录所有修改和最终状态。

```
文件: C:\Users\Administrator\.claude\projects\F----\memory\eaai-manuscript-status.md
      C:\Users\Administrator\.claude\projects\F----\memory\MEMORY.md
内容: 修改时间线、最终架构定义、Table 状态、残余注意事项
```

## 项目上下文

此 skill 绑定到论文项目 `F:/论文/`，关键路径：

| 文件 | 路径 | 角色 |
|------|------|------|
| 原始 RFS 论文 | `02_论文手稿_manuscript/tex/manuscript.tex` | 溯源真相来源 |
| EAAI 手稿 | `02_论文手稿_manuscript/tex/manuscript_eaai.tex` | 主要修改目标 |
| 配图脚本 | `02_论文手稿_manuscript/scripts/generate_figures_nature.py` | 同步修改 |
| 配图输出 | `02_论文手稿_manuscript/figures/` | SVG+PDF+TIFF+PNG |
| 记忆目录 | `C:\Users\Administrator\.claude\projects\F----\memory\` | 持久化 |

## 已知架构事实（硬编码，避免重复核查）

- **RFS** = ResNet-50 + FPN(含Dilated Conv) + Swin Transformer (35.93M)
- **RFS 不含** Focal Attention（旧稿遗留错误）
- **FCA** = Xiao et al. 方法，来自 xiao2023fine，是对比基线（非 RFS 组件）
- **RFS 已跑消融**: w/o Swin Trans. (Δ=+0.0022), w/o FPN (Δ=-0.1855)
- **RFS 未跑消融**: w/o Dil. Conv., w/o All Attn, w/o Focal Attn
- **Table 2 ResNet-50**: 仅3行 (Full, w/o Swin Trans., w/o FPN)

## 关键规则

1. **原始论文是第一真相来源** — 手稿说什么不重要，原始代码/论文说什么才重要
2. **一次性改完** — 不要分轮次，分析完整影响面后一次执行
3. **改完必 grep 验证** — 每一步修改后搜索残留
4. **表格和配图同改** — 不能只改 tex 忘了脚本
5. **叙事一致性优先于修辞优美** — 宁可句子平淡，不能前后矛盾
