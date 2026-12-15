Autopilot skills export for acedocsify (exported 2026-12-15)
Autopilot skill 导出（acedocsify，2026-12-15）

共 52 个 skill：44 个 Mintlify 内置（global），8 个本站自定义（文件名以 acedocsify- 开头）。
每个文件开头是 id、名称、适用范围、描述和相关 skill，分隔线以下是 skill 原文。
本 PR 仅用于下载学习，请勿合并。

推荐阅读顺序（从代码变更更新文档）
1. acedocsify-docs-from-mint-test-merges.txt   mint-test 合并后触发的自定义 skill
2. update-docs-from-code-changes-trigger.txt   核心方法论
3. run-scope-trigger.txt                        如何界定范围、读取 PR 和 diff
4. acedocsify-docs-quality.txt                  本站所有 PR 的质量规则
5. creating-pr.txt / notify-users.txt / email-notify.txt   开 PR 与通知
6. update-docs-from-code-changes-cron.txt + acedocsify-update-from-code-changes.txt   周二/周四兜底任务

分类
- 范围界定：run-scope-trigger, run-scope-cron
- 代码变更：update-docs-from-code-changes-trigger, update-docs-from-code-changes-cron, github-releases, update-docs-from-github-issues
- 维护类：typo-check, broken-link-detection, seo-metadata-audit, not-found-redirects, translations, changelog
- 读者反馈：update-docs-from-support-feedback, assistant-questions-grounded/ungrounded, page-feedback-grounded/ungrounded
- Slack：slack-channel-requests, slack-channel-scan, slack-notify, chat-cards
- PR 与通知：creating-pr, notify-users, email-notify, responding-to-pr-comments, auto-merge, github-public-repo-access
- 大型发布：feature-release, release-started-email, release-watch
- 截图：catalog-assets, screenshots-cold-start
- 启用与引导：runner-cold-start, runner-cold-start-auto-enabled, mintlify-bot-pull-requests, autopilot-billing
- 向团队提请求：user-asks, user-ask-*
- 本站自定义：acedocsify-*
