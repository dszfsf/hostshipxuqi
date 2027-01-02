# host-ship 自动续期

[host-ship.com](https://panel.host-ship.com) 免费服务器（Jexactyl 面板）的自动续期。
**纯 HTTP 调面板 client API，不用浏览器、不过 Cloudflare 盾、零第三方依赖。**

## 续期机制（面板前端 bundle + 面板 400 文案实测）

- `POST /api/client/servers/{uuid}/renew` → `204`，无 body，认证 `Authorization: Bearer <client API key>`
- 一次续期直接顶到面板的**续期封顶**；两次续期之间**冷却 60 秒**
- **封顶天数由平台定、会变**：2026-10 实测为 30 天，2026-11 实测为 **14 天**
- 已到封顶再点 → `400 {"detail":"You cannot add more than N days of renewal time."}` —— 这是**正常状态，不是故障**
- 服务器**被停用后不续会被永久删除**

> 2026-11 平台把封顶从 30 天改成 14 天，旧脚本写死「封顶 30 天」且只认 `"more than 30 days"` 文案，
> 导致续满后第 2 轮撞 400 被当成失败、发了误报告警。现已改为 **按语义识别 `cannot add more than ... days`**，
> 不写死天数，平台以后再改也不会误报。

## 脚本行为

| 情况 | 动作 |
|---|---|
| 每次运行 | 都尝试续期到封顶（最多 `HS_MAX_ROUNDS`，默认 2 轮），不再按剩余天数守门跳过 |
| 成功（天数真的涨了） | 发 1 条通知（TG + 企业微信）：`before → after`、轮数、仓库地址 |
| 已到封顶 / 本来就达标 | 发 1 条状态通知「已达续期封顶，剩余 X 天」，不告警 |
| 真失败 / 被停用 / 固定到期日 | 发通知告警 + `exit 1`（Actions 变红） |

## 部署 / 配置

1. 面板 → Account → API → 建一枚 client API key（`ptlc_...`，只显示一次）
2. 仓库 Secrets（Settings → Secrets and variables → Actions）：

| Secret | 说明 |
|---|---|
| `HS_API_KEY` | 面板 client API key（`ptlc_...`） |
| `HS_UUID` | 服务器 UUID（面板 URL `/server/<short>` → 详情里取完整 UUID） |
| `HS2_API_KEY` | **2 号服务器的** client API key（用 `renew-2.yml` 时必填） |
| `HS2_UUID` | **2 号服务器的** UUID / short id |
| `HS_BASE` | `https://panel.host-ship.com` |
| `TG_BOT_TOKEN` | Telegram bot token |
| `TG_CHAT_ID` | 通知目标 chat id |
| `TG_THREAD_ID` | （可选）话题线程 id；DM 无话题时留空即可 |
| `WECOM_WEBHOOK_URL` | （可选）企业微信群机器人 webhook 完整地址，与 TG 可同时配置 |
| `WECOM_WEBHOOK_KEY` | （可选）企业微信群机器人 key（与 WECOM_WEBHOOK_URL 二选一） |

环境变量（workflow 里已设，本地可调）：`HS_TOPUP_DAYS=14`（目标天数）、`HS_MAX_ROUNDS=2`、`HS_COOLDOWN=65`。企业微信群机器人不要开启「加签」，webhook 只填 Secrets。

3. 手动试跑：`Actions → 自动续期 → Run workflow`
4. **定时靠 cron-job.org 外部触发**（GitHub 原生 schedule 经常丢 tick）：
   - URL: `https://api.github.com/repos/<owner>/<repo>/actions/workflows/renew.yml/dispatches`
   - Method: `POST`，Header `Authorization: Bearer <fine-grained PAT，actions:write>` + `Content-Type: application/json`
   - Body: `{"ref":"main"}` → `204` 即触发成功
   - 频率：每 4 天一次（与 workflow 里 GitHub schedule 的 `*/4` 保持一致；外部触发不改的话仍会每天跑）

## 多台服务器（2 号腿）

同一个面板账号可以只有 1 台服，但**同一平台多个账号各 1 台**时，用第二个 workflow 并行跑，
不共用一个 `HS_UUID`（改动 1 号腿的凭据容易连坐）：

- `renew.yml` → 1 号：`HS_API_KEY` / `HS_UUID`（cron-job.org job `8630217`）
- `renew-2.yml` → 2 号：`HS2_API_KEY` / `HS2_UUID`（cron-job.org job 另建一条）
- 两条腿都调同一个 `renew.py`，靠环境变量区分；`HS_LABEL` 只用来给通知消息加前缀，例如
  `[host-ship 2号 btpphs2-node] ✅ host-ship 续期成功：10 天 → 14 天（2 轮）`

> 2 号腿的部署记录（2026-12-16）：账号 `btpphs2`、服务器 `btpphs2-node`（`#e25c8a2f`、DE-02 节点）。
> 注意 DE-02 这台母机 2026-12 起多次整机闪断 —— 那属于平台侧故障，续期腿（纯面板数据库操作）不受影响。

## 本地自测

```bash
HS_API_KEY=ptlc_xxx HS_UUID=xxxx-... python3 renew.py
```
（不带 TG_*/WECOM_* 时只在 stdout 打印，不发通知）

只验证「能打到 /renew、不改天数」：`HS_SMOKE=1 python3 renew.py`
只验证通知链路、不碰面板：`HS_NOTIFY_TEST=1 python3 renew.py`
