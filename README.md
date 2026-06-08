# Codex 第一公里工具包

这是《Codex 新手教程》文章的配套工具包，不是完整教程。

文章负责讲清楚为什么、怎么用、怎么避坑；这个仓库只放可以直接复制、检查、复用的材料。

## 适合谁

- 刚听说 Codex，但不知道该从 App、CLI、IDE 还是 ChatGPT Codex 开始的人
- 卡在登录、订阅、入口、AGENTS.md、CLI、权限问题的人
- 想让 Codex 跑通第一个真实任务，而不是继续收藏教程的人

## 30 分钟使用路线

1. 先看 [入口选择检查清单](checklists/入口选择检查清单.md)，选一个入口。
2. 复制 [AGENTS.basic.md](templates/AGENTS.basic.md) 到你的项目。
3. 使用 [first-task-prompt.md](templates/first-task-prompt.md) 让 Codex 读懂项目。
4. 跑通一个真实小任务，不要从重构大项目开始。
5. 用 [新手启动检查清单](checklists/新手启动检查清单.md) 和排障文档定位卡点。
6. 把重复任务沉淀成 workflow 或 skill。

## 最值得收藏的 5 个文件

- [templates/AGENTS.basic.md](templates/AGENTS.basic.md)
- [templates/first-task-prompt.md](templates/first-task-prompt.md)
- [checklists/新手启动检查清单.md](checklists/新手启动检查清单.md)
- [workflows/第一个真实任务流程卡.md](workflows/第一个真实任务流程卡.md)
- [troubleshooting/手机号验证问题.md](troubleshooting/手机号验证问题.md)

## 仓库里有什么

- `templates/`: 可以复制到项目里的 AGENTS、任务提示词、Skill 模板
- `checklists/`: 新手卡住时逐项打勾排查
- `workflows/`: 第一个任务、读项目、修 bug、写测试、沉淀 Skill 的流程卡
- `examples/`: 可复制 prompt、模糊请求到好请求的对比、任务总结样例
- `troubleshooting/`: 登录订阅、CLI、权限、手机号验证等常见问题
- `assets/`: Mermaid 入口地图和首个任务流程图源文件

## 不在这里讲的内容

- Codex 的完整教程正文
- Codex 官方文档搬运
- 大而全的功能百科
- 平台风控、验证码或登录安全机制绕过方法
- 任何真实 API key、token、cookie、密码、auth header、私信原文

完整教程会放在文章里。这个仓库只负责让你能复制、能检查、能跑通。

