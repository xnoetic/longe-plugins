# AGENTS.md

本仓库由 xnoetic/longe 的 `npm run plugins:publish` 生成，插件内容不要在这里手改；本文件在发布时保留。

## 验证不依赖 GitHub CI

2026-11-25 起，本仓库不用 GitHub Actions 做验证，也不用它构建、发布或部署。`.github/workflows/` 里不要新建工作流。

- 插件的测试与检查在 longe 仓库里跑（本机或经 calltable `ct` 在验证机），通过后再发布到这里。
- 提交和推送说明里写实际跑过的命令和环境，不写「CI 通过」，也不要等 CI 结果。
