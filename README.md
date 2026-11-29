# Mika

应用源码和构建说明见 [main 分支](https://github.com/Jiansen/Mika/tree/main)。本地开发可用 `git clone --branch main https://github.com/Jiansen/Mika.git`。

本仓库的默认分支 `codex/fork-sync` 用于运行 GitHub Actions。同步任务每 6 小时检查一次，将 `main` 快进到上游同名分支的提交。如果两个分支的历史分叉，任务会报错并保留现有提交。[运行记录和手动同步](https://github.com/Jiansen/Mika/actions/workflows/sync-upstream.yml)

GitHub 会在公共仓库连续 60 天没有活动时暂停定时任务，可在 Actions 页面重新启用。[GitHub 定时任务文档](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
