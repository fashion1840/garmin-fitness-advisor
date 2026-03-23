# Garmin Connect — OpenClaw 技能

一项 [OpenClaw](https://openclaw.ai) 技能，将您的 Garmin Connect 每日健康数据同步到 Markdown 文件，支持 **AI 驱动的跑步分析**。OpenClaw 可在对话中引用您的健康和健身数据，提供专业的跑步表现洞察。

## 同步内容

- **睡眠** — 时长、睡眠阶段（深度/浅度/REM/清醒）、睡眠评分
- **身体活动** — 步数、卡路里、距离、楼层
- **心率** — 静息心率、最大心率、心率变异性 (HRV)
- **身体电量与血氧饱和度 (SpO2)**
- **压力** — 平均水平
- **训练准备度** — 评分和等级
- **呼吸** — 清醒和睡眠时的呼吸频率
- **健身年龄**
- **强度分钟** — 每周中等/剧烈活动总时长
- **体重** — 如有记录
- **活动** — 名称、持续时间、距离、卡路里、心率、海拔、配速、步频、功率、训练效果、最大摄氧量 (VO2 max)
- **跑步动态 (Running Dynamics)** — 步幅、垂直振幅、触地时间、垂直步幅比

## 输出示例

```markdown
# Health — January 26, 2026

## Sleep: 8h 39m (Good)
Deep: 1h 50m | Light: 4h 30m | REM: 2h 19m | Awake: 0h 54m
Sleep Score: 85

## Body: 9,720 steps | 2,317 cal
Distance: 8.0 km | Floors: 42
Resting HR: 37 bpm | Max HR: 111 bpm
HRV: 68 ms
SpO2: 94.0%

## Training Readiness: 100 (Prime) — Ready To Go

## Respiration: Waking: 12 brpm | Sleeping: 13 brpm | Range: 5–20

## Fitness Age: 33 (6 years younger)

## Intensity Minutes: 385 weekly
Moderate: 69 | Vigorous: 158 | Goal: 150

## Activities
- **5K Run** — 28:15, 5.0 km, 320 cal
  Avg HR 155 / Max 172 | Elevation: +45m | Pace: 5:39/km 
  | Cadence: 168 spm | Stride: 1.2 m | Vert Osc: 9.5 cm 
  | Ground Time: 235 ms | Vert Ratio: 7.9%
  | Training Effect: 3.2 aerobic | VO2 Max: 50
```

仅在数据可用时包含相应章节。

## 设置

### 环境要求

- Python 3.10+
- [uv](https://docs.astral.sh/uv/)（无需 pip install——依赖已内联）
  - macOS: `brew install uv`
  - Linux/WSL: `curl -LsSf https://astral.sh/uv/install.sh | sh`
  - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
- Garmin Connect 账户（必须禁用双因素认证——参见 [故障排除](#troubleshooting)）

### 一次性设置

进行身份验证并缓存 OAuth 令牌。这只需执行一次（令牌有效期约 1 年）。密码通过 `getpass` 交互式输入——不会回显到屏幕或存储在 shell 历史记录中。

```bash
uv run scripts/sync_garmin.py --setup --email you@example.com
```

设置成功后，不再需要密码。所有后续同步仅使用缓存的令牌。

### 运行同步

```bash
# 同步今日数据（无需凭据——使用缓存的令牌）
uv run scripts/sync_garmin.py

# 同步指定日期
uv run scripts/sync_garmin.py --date 2025-01-26

# 同步最近 7 天
uv run scripts/sync_garmin.py --days 7

# 自定义输出目录（默认：health/）
uv run scripts/sync_garmin.py --output-dir my-data
```

Markdown 文件默认写入 `health/YYYY-MM-DD.md`（相对于技能基础目录）。

## AI 跑步分析

同步数据后，您可以随时请求 AI 驱动的跑步表现分析。

### 如何请求分析

只需在对话中提出请求：

**示例：**
- "分析我今天的跑步表现"
- "我昨天的跑步表现如何？"
- "给我一份最近跑步的详细分析"
- "Analyze my running performance today"
- "Give me a detailed analysis of my latest run"

### 分析内容

AI 将生成包含三个维度的结构化报告：

1. **表现总结**：综合评分（S-/A/B+ 等）和整体质量评估
2. **归因分析**：
   - **强度与负荷**：训练类型（乳酸阈值/有氧耐力/无氧间歇）、心率区间、负荷评估
   - **效率与技术**：
     - 步频与步幅匹配度（步频 170+ 为优秀）
     - 垂直振幅评价（< 10cm 为优秀，越低表示能量浪费越少）
     - 触地时间分析（< 200ms 为精英级，200-240ms 为优秀）
     - 垂直步幅比评估（< 10% 表示水平推进效率高）
     - 左右平衡分析（如数据可用，接近 50/50 为理想）
3. **改进建议**：2-3 条具体、可操作的训练建议

### Running Dynamics 评估标准

AI 分析时参考以下专业标准：

| 指标 | 精英级 | 优秀 | 良好 | 需改进 |
|------|--------|------|------|--------|
| **步频** (spm) | 180+ | 170-180 | 160-170 | < 160 |
| **垂直振幅** (cm) | < 8 | 8-10 | 10-12 | > 12 |
| **触地时间** (ms) | < 200 | 200-240 | 240-280 | > 280 |
| **垂直步幅比** (%) | < 7 | 7-10 | 10-12 | > 12 |
| **左右平衡** | 50/50 | 49/51 | 48/52 | 偏差 > 3% |

**注意**：这些标准需结合跑者身高、体重、训练年限等因素综合评估。

### 分析输出

AI 分析报告将保存为同一目录下的独立 Markdown 文件：

- **健康数据文件**：`health/YYYY-MM-DD.md`
- **分析报告文件**：`health/YYYY-MM-DD_analysis.md`

### 分析示例

**用户**："分析我今天的跑步"

**AI**（读取健康文件后）：

1. 从 `health/2026-03-17.md` 提取跑步数据
2. 使用固定提示模板生成分析
3. 将报告保存到 `health/2026-03-17_analysis.md`
4. 向用户显示报告

**生成的报告**：

```markdown
# AI 跑步分析报告 — March 17, 2026

**生成时间**：2026-03-19 15:30:00
**数据来源**：health/2026-03-17.md

## 表现总结
**综合评分**：A-

这是一次高强度的乳酸阈值训练，您的表现相当出色！

50 分 38 秒完成 10.3 公里，平均配速 4:55/km，**配速水平已经接近业余跑者的精英级别**。平均心率 168bpm（约为最大心率的 93%），处于 Zone 4-Zone 5 的混氧/乳酸阈值区间。

**亮点**：
- ✅ 步频 176 spm 处于理想区间（170-180），技术动作经济高效
- ✅ 垂直振幅 9.0 cm（优秀，目标 < 10cm）
- ✅ 垂直步幅比 7.9%（优秀，目标 < 10%）
- ✅ VO2 Max 50 表明具备相当不错的有氧能力基础

## 归因分析

### 强度与负荷
- **训练类型**：乳酸阈值训练（Threshold Run）
- **心率区间**：平均 168bpm（约 90-93% HRmax），主要处于 Zone 4-Zone 5
- **负荷评估**：高强度，显著提升乳酸清除能力和心肺功能

### 效率与技术
- **步频步幅匹配**：176 spm × 1.1m = 优秀匹配，接近精英跑者标准
- **垂直振幅**：9.0 cm（优秀），垂直能量损耗小，前进效率高
- **触地时间**：241 ms（良好，接近优秀区间 200-240ms）
  - 略高于优秀标准，但已接近
  - 精英跑者通常 < 200ms，还有提升空间
- **垂直步幅比**：7.9%（优秀），水平推进效率高
- **技术评价**：整体跑步动态表现出色，技术动作稳定

## 改进建议

📋 **触地时间优化训练**（针对 241ms → 220ms）
- 每周 2 次跑步专项力量训练：
  - 单腿硬拉 3 组×12 次
  - 提踵 3 组×15 次
  - 跳绳 3 组×1 分钟（快速）
- 加入 6×80m 上坡冲刺跑（坡度 3-4%），强制缩短触地时间

📋 **维持现有优势**
- 继续保持 176 spm 高步频，这是您的技术亮点
- 垂直振幅 9.0 cm 控制优秀，无需额外干预
- 垂直步幅比 7.9% 表现出色，保持当前技术

📋 **恢复与营养**（针对高强度训练）
- 训练后 24-48 小时内以轻松跑或完全休息为主
- 保证 7-8 小时高质量睡眠
- 训练后 30 分钟内补充碳水 + 蛋白质（3:1 比例）
```

**AI 回复**：
```
✅ 分析完成！报告已保存至：health/2026-03-17_analysis.md

这是您的跑步分析报告：
[显示完整报告]
```

### 安装为 OpenClaw 技能

```bash
ln -s /path/to/garminskill ~/.openclaw/skills/garmin-connect
```

### 定时任务

安排同步每天早晨自动运行，使数据保持最新。无需凭据——同步使用一次性设置中缓存的令牌。可使用 OpenClaw 的 `cron` 工具或系统 crontab：

```bash
0 7 * * * uv run /path/to/garminskill/scripts/sync_garmin.py
```

## 故障排除

### "No profile from connectapi"

这是最常见的设置错误。通常意味着 Garmin 服务器暂时对请求进行了速率限制或通过 Cloudflare 阻止。这**不一定**意味着密码错误。

1. **等待几分钟后重试**。大多数情况下可解决问题。
2. **仔细检查密码**。错误凭据也可能导致此错误——Garmin 不一定返回明确的"密码错误"消息。
3. **检查 Garmin Connect 是否宕机**。尝试在浏览器中登录 [connect.garmin.com](https://connect.garmin.com)。

### 双因素认证 (2FA)

如果您的 Garmin 账户启用了 2FA，身份验证将失败。`garminconnect` 库不支持 2FA/MFA 流程。您需要禁用 Garmin 账户的 2FA 才能使用此技能：

1. 登录 [connect.garmin.com](https://connect.garmin.com)
2. 进入账户设置 → 安全
3. 禁用两步验证
4. 重新运行设置：`uv run scripts/sync_garmin.py --setup --email you@example.com`

### Cloudflare / 随机认证失败

本技能使用 [cloudscraper](https://github.com/VeNoMouS/cloudscraper) 绕过 Garmin SSO 的 Cloudflare 保护。Garmin 定期更新反机器人措施，可能导致暂时性故障。如果稳定运行一段时间后认证突然失败：

1. **更新依赖**：`uv cache clean` 然后重新运行同步（uv 将自动获取最新版本）
2. **等待并重试**。Cloudflare 阻止通常是暂时的。
3. **查看 [garminconnect issues 页面](https://github.com/cyberjunky/python-garminconnect/issues)**——其他人可能也遇到了同样的问题。

### 令牌过期

缓存的令牌有效期约一年。过期时，同步会提示重新运行设置。只需用邮箱重新运行设置命令——将出现新的密码提示并缓存新令牌。

## 认证说明

脚本使用 [garminconnect](https://github.com/cyberjunky/python-garminconnect) 配合 [cloudscraper](https://github.com/VeNoMouS/cloudscraper) 绕过 Garmin SSO 的 Cloudflare 保护。认证分为两个阶段：

1. **设置**（`--setup`）：在终端中运行一次进行身份验证。`getpass` 提示输入密码（不会回显到屏幕或存储在 shell 历史记录中）。OAuth 令牌缓存在 `~/.garminconnect/`（有效期约 1 年）。密码使用一次后即丢弃。
2. **同步**（默认）：仅使用缓存的令牌——无需凭据。令牌刷新是自动的（OAuth1 → OAuth2 交换，无需密码）。如果令牌过期或被 Garmin 撤销，重新运行设置。
