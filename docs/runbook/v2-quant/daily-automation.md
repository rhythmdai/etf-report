# 每日自动化与信号推送

> **触发词**: `每日自动化` `收盘推送` `计划任务` `信号推送`

本文件说明日常自动化的数据流、触发架构和故障排查。

## 数据流

```text
batchfiles/preclose_push.bat
  → scripts/preclose_push.py
  → 确保 Tuner 运行
  → /api/refresh_data
  → /api/run
  → Server酱推送 Top12

batchfiles/postmarket_update.bat
  → scripts/quant_data_fetcher.py --start <today> --end <today>

batchfiles/daily_report.bat
  → scripts/quant_data_fetcher.py --start <today> --end <today>
  → scripts/update_report.py --publish
```

## 远端定时触发（腾讯云 SCF）

收盘前信号推送的**精确触发**由腾讯云 SCF 定时触发器负责，解决 GitHub Actions 自带 cron 的队列延迟（BUG-066）。

### 触发链路

```text
腾讯云 SCF 两个定时触发器 (Mon-Fri)
  ├─ 11:20 早盘（应对 QDII 如 513310 有时仅上午可交易，需提前调仓）
  └─ 14:48 尾盘（主信号）
  → POST workflow_dispatch API（inputs.dry_run=false）
    → signal_push.yml → preclose_push.py → Server酱推送
```

两个触发器推的是**同一份全池信号**（gam-0，54 支 ETF），只差时点：早盘用上午实时价，尾盘用尾盘实时价。

### 为什么是 14:48（不是 14:50）

推送在 GitHub 上有执行耗时（热缓存 ~60-90s），触发要提前：

| 环节 | 耗时 |
|---|---|
| workflow_dispatch API → runner 启动 | ~10-30s |
| runner 启动 → 推送发出 | ~40-60s |
| **合计** | **~60-90s** |

14:48 触发 → 推送约 14:49:30，最接近 14:50 收到。

冷启动（全量拉取 ~7min）实际不会发生：SCF 每天工作日触发，非交易日也会 restore/save 缓存（preclose_push 检测非交易日提前退出、不推送），缓存最长 2 天被访问一次，7 天过期触发不了。

### 云函数配置

- 函数名 `trigger-signal-push`，Python 3.9，标准库 `urllib`（无第三方依赖）
- 环境变量 `ETF_REPORT_GITHUB_PAT` = Fine-grained PAT（仅 `actions: write`、仅 etf-report 仓）
- 定时 Cron（两个触发器，7 段：秒 分 时 日 月 星期 年）：
  - 早盘 `0 20 11 * * MON-FRI *`（11:20 触发 → ~11:21:30 推送，赶在 11:30 收盘前）
  - 尾盘 `0 48 14 * * MON-FRI *`（14:48 触发 → ~14:49:30 推送）
- 超时时间 30s、异步重试次数 0 —— 函数源码与部署配置的版本化记录见 [scf-trigger-function.md](scf-trigger-function.md)

### PAT 最小权限

触发 workflow_dispatch 只需 `actions: write`。用 **Fine-grained PAT**（`github_pat_` 开头），只授权 etf-report 单仓 + Actions 读写，**不要用经典 `ghp_` token**（`repo` 全量读写会暴露仓库 secret）。

**有效期**：Fine-grained PAT 过期时间最长 **1 年**。生成页把 Expiration 设成超过 1 年，点 Generate 会**静默无反应**（前端不报错），改回 1 年以内即可。

### 换 PAT 流程（到期 / 被吊销时）

> 触发信号：收到 GitHub 邮件提示 fine-grained token 即将过期 / 已过期；或 SCF 测试返回 401 / 403。

1. **重建 PAT**：GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
   - Token name：`etf-report-scf-trigger`
   - Expiration：**≤ 1 年**（超过会静默失效，见上）
   - Resource owner：`JulenSanchez`
   - Repository access：Only select repositories → 只勾 `etf-report`
   - Permissions → Repository permissions → Actions → **Read and write**
   - 生成后立即复制（`github_pat_...`，只显示一次）
2. **更新 SCF 环境变量**：腾讯云控制台（console.cloud.tencent.com/scf/list）→ `trigger-signal-push` → 函数配置 → 环境变量 → 替换 `ETF_REPORT_GITHUB_PAT` 的值
3. **验证**：SCF 控制台点「测试」→ **204** = 成功；**401 / 403** = 无效（检查 token 是否复制完整、Actions 权限是否为 Read and write）

### 排障

| 症状 | 处理 |
|---|---|
| 收到 GitHub 邮件提示 PAT 即将过期 / 已过期 | 走「换 PAT 流程」重建并更新，测试 204 验证 |
| SCF 测试非 204 | 查函数环境变量 PAT 是否设置 / 是否已被吊销 |
| 返回 204 但手机没推送 | 去 GitHub Actions 查 signal_push run 是否启动、是否报错 |
| 推送晚到（>14:50） | 查 run 日志是否出现 `--full`（说明缓存被手动清了，正常不会） |
| 推送重复（同一档两条，间隔约 60s） | SCF 异步重试所致。已根治：catch `URLError` + 超时 30s + 重试次数 0；复现先查这三项是否被改回 |

## 常见故障

| 症状 | 处理 |
|---|---|
| 计划任务 LastResult 非 0 | 手动运行对应 bat 复现 |
| Tuner 未启动 | 手动运行 `python scripts/quant_tuner.py` 检查 preload |
| Server酱未推送 | 检查 `config/secrets.yaml` 中 sendkey |

## 交易日检查

```bash
python scripts/trading_calendar.py --is-trading-day
```
→ 预期: 交易日 EXIT=0，非交易日 EXIT=1。

非交易日时计划任务仍然触发但脚本应自行跳过（preclose_push.py / update_report.py 内置了交易日检测）。

## 正常状态

| 时间 | 检查点 | 预期 |
|------|--------|------|
| 14:49~14:50 | Server酱推送 | 收到"收盘前信号"微信消息（腾讯云 SCF 14:48 触发，热缓存 ~90s 落地） |
| 15:10+ | CSV 更新 | `data/quant/*.csv` 最后一行日期为今日 |
| 16:00+ | 正式页更新 | `index.html` 报告日期为今日，GitHub Pages 部署 |

→ **AI 验证**: 若用户报告某项异常，先按上表检查对应时间点的状态，定位是计划任务未触发 / 脚本报错 / 推送失败。
