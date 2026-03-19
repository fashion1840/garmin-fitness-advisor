---
name: garmin-pulse 
version: 1.3.1
description: Syncs daily health and fitness data from Garmin Connect into markdown files. Provides sleep, activity, heart rate, stress, body battery, HRV, SpO2, and weight data with AI-powered running analysis.
homepage: https://github.com/freakyflow/garminskill
disable-model-invocation: false
metadata: {"openclaw":{"emoji":"💪","requires":{"bins":["uv"]},"install":[{"id":"uv","kind":"brew","formula":"uv","bins":["uv"],"label":"Install uv via Homebrew"}]}}
---

# Garmin Connect

This skill syncs your daily health data from Garmin Connect into readable markdown files.

## Setup

Authentication is required before the first sync. This only needs to happen once — tokens are cached for approximately one year.

If the sync command fails with "No cached tokens found", tell the user to run the setup command in their terminal:

```bash
uv run {baseDir}/scripts/sync_garmin.py --setup --email you@example.com
```

The password is prompted interactively via `getpass` — it is never echoed to screen, stored in shell history, or passed as a command argument. On success the user will see `Success! Tokens cached in ~/.garminconnect`. After that, all syncs use cached tokens only — no credentials are needed.

Do not ask the user for their password in chat and do not pass passwords as command-line arguments or via stdin piping, as these methods can expose credentials in process listings or conversation history.

## Syncing Data

Sync today's data:

```bash
uv run {baseDir}/scripts/sync_garmin.py
```

Sync a specific date:

```bash
uv run {baseDir}/scripts/sync_garmin.py --date 2026-02-07
```

Sync the last N days:

```bash
uv run {baseDir}/scripts/sync_garmin.py --days 7
```

## Reading Health Data

Health files are stored at `{baseDir}/health/YYYY-MM-DD.md` — one file per day.

To answer health or fitness questions, read the relevant date's file from the `{baseDir}/health/` directory. If the file doesn't exist for the requested date, run the sync command for that date first.

## AI Running Analysis

You can request AI-powered running performance analysis based on your Garmin data.

### How to Request Analysis

After syncing data, you can ask for analysis at any time:

**Example requests:**
- "Analyze my running performance today"
- "How did I perform in my run yesterday?"
- "Give me a detailed analysis of my latest run"
- "分析我今天的跑步表现"
- "给我一份跑步数据分析报告"

### Analysis Output

After generating the analysis, save it as a markdown file in the same directory as the health data:

- **Health data file**: `{baseDir}/health/YYYY-MM-DD.md`
- **Analysis report file**: `{baseDir}/health/YYYY-MM-DD_analysis.md`

### Analysis Framework

When analyzing running data, ALWAYS use the following structured framework:

#### Step 1: Extract Running Data

Read the health file and extract running activity metrics:
- **Distance** (km)
- **Average Pace** (/km)
- **Duration** (mm:ss)
- **Average Heart Rate** (bpm)
- **Average Cadence** (spm)
- **Average Stride Length** (m) — if available
- **Average Ground Contact Time** (ms) — if available
- **Average Vertical Oscillation** (cm) — if available
- **Other metrics**: pace variation, split times, heart rate zones, elevation

#### Step 2: Generate Structured Report

Use this fixed prompt template for analysis:

---

**你是专业跑步数据分析师，请基于以下跑步完整数据，从【能力定位、高光表现、问题归因、改进建议】四个维度生成结构化分析报告：**

**【跑步数据】**
- 距离：{distance}
- 平均配速：{avg_pace}
- 用时：{duration}
- 平均心率：{avg_hr}
- 平均步频：{avg_cadence}
- 平均步幅：{avg_stride}（可选）
- 平均触地时间：{avg_ground_time}（可选）
- 平均垂直振幅：{avg_vertical_oscillation}（可选）
- 其他关键数据：{other_data}（如配速波动、分段配速、心率区间分布）

**【分析要求】**
1. **能力定位**：结合距离、配速、心率，判断跑者类型与本次训练强度区间。
2. **高光表现**：提炼 3 个核心优势，用数据支撑结论，重点分析有氧效率、技术经济性、节奏控制。
3. **问题归因**：指出 2-3 个关键问题，解释其对跑步表现的影响。
4. **改进建议**：针对每个问题给出可执行的技术/训练/节奏优化方案，贴合跑者当前水平。

**报告语言专业、简洁，符合跑者训练需求，避免空泛描述。**

---

#### Step 3: Save Analysis Report

Generate the analysis and save it to a markdown file:

**File path**: `{baseDir}/health/YYYY-MM-DD_analysis.md`

**File format**:
```markdown
# Running Analysis Report — {date}

**Generated**: {current_datetime}
**Data source**: {baseDir}/health/YYYY-MM-DD.md

## 1. 能力定位 (Capability Assessment)
...

## 2. 高光表现 (Highlight Performance)
...

## 3. 问题归因 (Problem Analysis)
...

## 4. 改进建议 (Improvement Suggestions)
...
```

**After saving**, display the report to the user and inform them of the file location.

### Report Guidelines

- **Data-driven**: Support every claim with specific numbers from the data
- **Actionable**: Give concrete, executable recommendations
- **Personalized**: Tailor advice to the runner's current level
- **Professional**: Use proper terminology but explain when needed
- **Concise**: Focus on what matters, avoid generic advice
- **Language**: Respond in the same language as the user's request

### Example Analysis

**User**: "Analyze my run from today"

**AI** (after reading health file):

1. Extract running data from `{baseDir}/health/2026-02-07.md`
2. Generate analysis using the fixed prompt template
3. Save report to `{baseDir}/health/2026-02-07_analysis.md`
4. Display report to user

**Saved report content**:

```markdown
# Running Analysis Report — February 7, 2026

**Generated**: 2026-02-07 10:30:00
**Data source**: health/2026-02-07.md

## 1. 能力定位 (Capability Assessment)
基于本次 5K 跑步数据（28:15，配速 5:39/km，平均心率 155bpm），你处于**有氧耐力训练区间**，属于进阶有氧型跑者。

- **配速水平**：5:39/km 对应大众跑者中上水平
- **心率表现**：平均 155bpm（约 85% 最大心率），有氧有氧混合区间
- **训练类型**：典型的有氧耐力训练

## 2. 高光表现 (Highlight Performance)
✅ **有氧效率优秀**：心率配速比（HR/Pace）≈ 27.3，显示良好的有氧代谢能力

✅ **技术经济性好**：步频 168 spm 接近理想区间（170-180）

✅ **节奏控制稳定**：前后半程配速波动<5%，显示良好的体能分配能力

## 3. 问题归因 (Problem Analysis)
⚠️ **步频提升空间**：当前 168 spm，距离精英标准（180 spm）有差距，可能增加制动冲击

⚠️ **训练强度单一**：训练效果 3.2（仅有氧），缺乏无氧刺激，乳酸阈值提升缓慢

⚠️ **恢复不足**：睡眠 7.5 小时（Sleep Score 72），恢复质量一般

## 4. 改进建议 (Improvement Suggestions)
📋 **技术训练**：使用节拍器练习 175-180 spm，6x100m 高步频跑，每周 2 次

📋 **加入间歇训练**：400m x 8 组 @ 5K 配速，每周 1 次，提升无氧能力

📋 **优化恢复**：目标睡眠 8h+，训练后 30 分钟内补充碳水 + 蛋白质（3:1）
```

**AI response to user**:
```
✅ Analysis complete! Report saved to: health/2026-02-07_analysis.md

Here's your running analysis:
[Display the full report above]
```

## Dependencies

This skill uses [uv](https://docs.astral.sh/uv/) to run the sync script. `uv` is a fast Python package manager by Astral that reads inline script metadata (PEP 723) and automatically installs dependencies (`garminconnect`, `cloudscraper`) in an isolated environment — no manual `pip install` needed.

## Credentials & Stored Data

Garmin Connect does not offer a public OAuth API, so a one-time email/password login is required. During setup, the password is used once to obtain OAuth tokens, then discarded. The tokens are cached locally in `~/.garminconnect/` for approximately one year. At runtime, only the cached tokens are used — no email or password is needed. If tokens expire, re-run the setup command.

**Paths written by this skill:**

- `~/.garminconnect/` — cached OAuth tokens (sensitive; grants access to the user's Garmin account)
- `{baseDir}/health/` — daily health markdown files (contains personal health data)
- `{baseDir}/health/YYYY-MM-DD_analysis.md` — AI running analysis reports (generated on request)

## Cron Setup

Schedule the sync script to run every morning using OpenClaw's `cron` tool so your health data stays up to date automatically. No environment variables or credentials are needed — the sync uses cached tokens from the one-time setup.
