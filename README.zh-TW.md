# bouob-plugins

[English](./README.md)

由 [Victor](https://github.com/bouob) 維護的 Claude Code plugin marketplace。

## Plugins

| Plugin | 說明 |
|--------|------|
| [agent-harness](https://github.com/bouob/agent-harness) | 多代理人編排架構 — Planner→Generator→Evaluator Sprint 以背景 dynamic workflow 執行，搭配 fable/opus/sonnet/haiku model routing |
| [claude-statusline](https://github.com/bouob/claude-statusline) | 零相依性狀態列，內建彩虹進度條、10 種主題、rate limit 監控、自然語言設定 |
| [coding-skills](https://github.com/bouob/coding-skills) | TypeScript、React、Python 開發方法論 — TDD、SOLID、spec-driven 設計與 code review |
| [repo-vet](https://github.com/bouob/repo-vet) | 第三方 repo 使用前安全審查 — 靜態分析偷 key、隱藏對外連線、安裝期攻擊、混淆 payload 與供應鏈風險 |
| [sysadmin-skills](https://github.com/bouob/sysadmin-skills) | 對齊 ITIL v5 的 IT 維運技能 — 事件回應、變更管理與 CAB 審查、狀態溝通 |

## 使用方式

```bash
# 加入 marketplace（只需一次）
/plugin marketplace add bouob/claude-plugins

# 瀏覽並安裝
/plugin
# → Discover 分頁會列出所有 plugins

# 或直接安裝
/plugin install agent-harness@bouob-plugins
/plugin install claude-statusline@bouob-plugins
/plugin install coding-skills@bouob-plugins
/plugin install repo-vet@bouob-plugins
/plugin install sysadmin-skills@bouob-plugins

# 之後更新：/plugin → Marketplaces → bouob-plugins → Update marketplace
# 或在 shell 更新單一 plugin
claude plugin update agent-harness@bouob-plugins
```

## 授權

MIT
