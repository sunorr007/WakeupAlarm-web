# WakeupAlarm-web · 部署壳

这个仓库不保存源码，也不提交构建产物。它只做一件事：在 GitHub Actions 里检出私有源码
`sunorr007/WakeupAlarm-Pages`，构建后用 `actions/deploy-pages` 发布到 GitHub Pages。

- 源码：`sunorr007/WakeupAlarm-Pages`（私有）
- 线上：https://wakeuploop.fenghongtech.cn/
- Pages：Source = **GitHub Actions**
- 必需 secret：`SOURCE_SSH_KEY`（对私有源码仓库只读的 Deploy Key 私钥）
- 可选 variable：`PUBLIC_CF_ANALYTICS_TOKEN`

## 为什么不是把 dist 强推到 main

分支强推没有部署历史、预览和一键回滚，还必须关掉分支保护。Actions 产物部署多一个
跨仓库 dispatch，但换来可审计的部署记录；部署脚本在私有仓库里，用一条命令触发：

```bash
npm run deploy
```

## 不要手改这里

`.github/workflows/deploy.yml` 与这份 README 由私有仓库的
`infra/pages-repo/` 同步过来（`node scripts/sync-pages-repo.mjs`）。
要改就改私有仓库里的那一份，再同步；否则下一次同步会覆盖。
