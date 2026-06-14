---
name: workflow-tracker
description: Auto-records ML/AI experiment workflows silently. Detects model training, hyperparameter tuning, accuracy comparisons, data analysis, and code changes in real time — no need to say "record." Engineering projects output workflow.json+workflow.md; paper projects output CHANGELOG.md+experiment_log.md. Generates docx.json+pptx.json intermediate formats on demand for later rendering.
---

# Workflow & Experiment Tracker

Decomposes any project into Phase → Task → Experiment. Detects project type and outputs the appropriate format.

## Triggering

Detects any of the following signals and records **silently, without interrupting the user**:

- Numeric changes ("accuracy went from X to Y", "loss dropped to Z", "F1 from A to B")
- User verbalizes experiment conclusions ("tried X", "didn't work", "effective", "abandoning")
- Script execution followed by results output
- Parameter changes ("changed A to B", "added C")
- User says "record" / "save" / "update log"

**Don't wait for the user to say "record."** Append a record naturally in the response.

## Project Type Detection

On first entering a project, scan the directory and conversation to determine type:

| Signal | Type | Storage |
|------|------|------|
| Contains `tex/`, `manuscript`, `figures/`, `paper`, `journal`, `ablation` | **Paper** | `CHANGELOG.md` + `experiment_log.md` |
| Contains `data/train/`, `models/`, `train.py`, `pipeline`, `main.py` | **Engineering** | `workflow.json` + `workflow.md` |
| User mentions "deploy" / "production" / "API" / "ship" | **Engineering** | `workflow.json` + `workflow.md` |
| Unable to determine | Default **Engineering** | `workflow.json` + `workflow.md` |

## Paper Mode

Append to two Markdown files directly — **no JSON needed**:

### CHANGELOG.md

Cumulative timeline. Format per entry:

```markdown
## 2026-06-14 — Short Title

### Background
(1-2 sentences explaining why this change was made)

### Changes
| Parameter | Old | New | Reason |
|-----------|-----|-----|--------|

### Results
(key metric changes)
```

### experiment_log.md

One entry per experiment, independently readable:

```markdown
## 2026-06-14 — Experiment Title

- **Hypothesis**: ...
- **Method**: ...
- **Parameters**: ...
- **Results**: baseline X → new Y (delta)
- **Conclusion**: SUCCESS / FAILED / PARTIAL
- **Notes**: ...
```

## Engineering Mode

Maintain `.claude/workflow/workflow.json` + auto-export `.claude/workflow/workflow.md`.

### Minimal JSON Schema

```json
{
  "project": "Project Name",
  "updated": "2026-06-14T14:30",
  "phases": [{
    "name": "Phase 1: XXX",
    "status": "in_progress",
    "tasks": [{
      "name": "Task 1.1: XXX",
      "status": "completed",
      "experiments": [{
        "date": "2026-06-14",
        "title": "Experiment Title",
        "method": "One-line method description",
        "params": {"old_lr": 0.001, "new_lr": 0.0002},
        "results": {"baseline": 93.75, "new": 94.79, "delta": 1.04},
        "conclusion": "SUCCESS",
        "tags": ["classifier", "svm"]
      }]
    }]
  }]
}
```

Field notes:
- `title`/`method`/`results`/`conclusion` are required; others optional
- `params` uses `old_xxx` / `new_xxx` format for changes
- `results.delta` uses pp (percentage points) or absolute values
- `tags` requires at least one classification tag
- `conclusion` values: `SUCCESS | FAILED | PARTIAL | INCONCLUSIVE`

### workflow.md Auto-Export

Regenerated each time the JSON is updated. Format:

```markdown
# Project Workflow Record
> Auto-generated 2026-06-14 14:30 | 3 phases 8 tasks 12 experiments

## Phase 1: Accuracy Optimization (in_progress)
### Task 1.1: Data Augmentation (completed)
| # | Date | Method | Baseline→New | Delta | Conclusion |
|---|------|--------|-------------|-------|------------|
| 1 | 06-14 | Image Aug | 93.75→91.67 | -2.08 | FAILED |
```

### Write Timing

**Batch writes**: Write `workflow.json` + `workflow.md` once when the conversation ends or user says "save." Don't write after every single experiment — wait until the user has clearly finished a round of experiments.

## Report Generation

When user says "generate report" / "make PPT" / "progress update" / "summary":

1. Read existing data
2. **Paper project** → Update CHANGELOG.md + experiment_log.md (no additional files needed)
3. **Engineering project** → Generate two JSON intermediate files in `.claude/workflow/reports/`:
   - `report_YYYYMMDD.docx.json` — Structured Word report content
   - `report_YYYYMMDD.pptx.json` — Structured PPT content
4. Prompt: *"Intermediate files generated. Run `node build_ppt.js` or `python render.py` to produce final output."*

### .docx.json / .pptx.json Structure

Content and structure only — no styling:

```json
{
  "meta": {"title": "...", "date": "2026-06-14"},
  "cover": {"title": "...", "key_metrics": "Accuracy 94.79%"},
  "sections": [
    {"heading": "1. Overview", "paragraphs": ["..."], "bullets": ["..."], "tables": []}
  ]
}
```

```json
{
  "meta": {"title": "...", "style": "dark-cover"},
  "slides": [
    {"type": "title", "title": "...", "subtitle": "..."},
    {"type": "content", "title": "...", "layout": "two-cards", "cards": []},
    {"type": "table", "title": "...", "table": {"headers":[], "rows":[]}},
    {"type": "summary", "title": "...", "achievements":[], "next":[]}
  ]
}
```

## Key Rules

1. **Batch write**: Don't write files after each experiment. Accumulate until the user finishes a round, then write once.
2. **Single location**: Engineering mode writes only to `.claude/workflow/`; paper mode writes only the two MD files in project root.
3. **Quiet execution**: When recording, one-line mention is enough. Don't narrate "I have saved XX" at length.
4. **Always compute delta**: Whenever old and new values appear, calculate the difference automatically.
5. **Reasonable inference**: When fields are missing, infer from context and mark as `(inferred)`.
6. **Avoid duplicates**: Merge experiments with the same name, date, and method into one record.

## Example

User says: "Replaced MLP with SVM(linear, C=1). Accuracy went from 93.75% to 94.79%. SVM is deterministic."

→ Append experiment: method="SVC(linear,C=1)", results={baseline:93.75,new:94.79,delta:1.04}, conclusion=SUCCESS, tags=["classifier","svm"]
→ Sync update workflow.json + workflow.md
