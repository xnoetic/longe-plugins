# AGENTS.md

## 每个新任务先查 fleet 主干

在所有者机器上，**每个新任务开工时**（含纯文档任务）先用 `gh api repos/xnoetic/fleet/git/ref/heads/main --jq .object.sha` 核对 fleet 的远端 `origin/main`，读该 SHA 的[变更记录](https://github.com/xnoetic/fleet/blob/main/CHANGELOG.md)和适用规则；本地缓存或上次读过不能替代。calltable 的提交、等待和取证统一看 [fleet 使用手册](https://github.com/xnoetic/fleet/blob/main/CALLTABLE.md)，选主机看[验证路由](https://github.com/xnoetic/fleet/blob/main/VERIFICATION.md)。本项目仍决定跑什么、怎样算通过。无 fleet 权限的外部贡献者按项目说明做；所有者机器临时无法核对时说明原因，不绕过规则。

本仓库由 xnoetic/longe 的 `npm run plugins:publish` 生成，插件内容不要在这里手改；本文件在发布时保留。

## 验证不依赖 GitHub CI

2026-11-25 起，本仓库不用 GitHub Actions 做验证，也不用它构建、发布或部署。`.github/workflows/` 里不要新建工作流。

- 插件的测试与检查在 longe 仓库里跑（本机或经 calltable `ct` 在验证机），通过后再发布到这里。
- 提交和推送说明里写实际跑过的命令和环境，不写「CI 通过」，也不要等 CI 结果。
