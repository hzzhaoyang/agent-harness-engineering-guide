# GitHub 入门：用仓库、分支和 PR 管理 AI 改动

> 模块：05 · 手搓 Agent 实战基础｜来源：第 098 期 GitHub 入门口播（视频采用的纯口播版本）
>
> 核心结论：用 GitHub 保存已提交的版本，以分支隔离改动，通过 Pull Request 检查后再合并；AI 生成的内容同样需要人工审查。

## 一屏速查

| 概念 | 用途 | 使用时注意 |
| --- | --- | --- |
| Repository（仓库） | 存放项目文件和版本历史 | 公开仓库的内容对外可见，不要放密码或密钥 |
| Commit（提交） | 给一组已记录的更改建立版本节点 | 未提交或未推送的内容不一定在远端 |
| Branch（分支） | 在独立线上开展修改 | 合并时仍可能发生冲突，需检查处理 |
| Pull Request（PR） | 提议将一组改动合入目标分支 | 审查差异、测试和权限后再合并 |
| Fork（复刻） | 在自己的账户下建立另一个仓库副本 | 来源仓库的许可证决定可如何使用内容 |
| Issue（议题） | 跟踪问题、任务和讨论 | 写清目标、复现方式或验收条件 |
| Star（星标） | 标记感兴趣的仓库 | 数量不是安全性或质量保证 |
| README | 项目介绍和使用说明 | 先阅读安装、依赖、许可证及维护说明 |

> **核心判断**：GitHub 能帮助追踪提交和协作，但不等于永久备份，也不能保证合并永无冲突。重要内容应另行备份，并检查仓库访问权限。

## 不使用命令行开始

1. [注册 GitHub 账号](https://github.com/signup)，在账号设置中[配置双重身份验证](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)。保管好恢复方式。
2. 创建一个练习仓库并添加 README。若不希望内容公开，创建时选择私有仓库；检查当前账户适用的功能和权限。
3. 在网页上编辑 `README.md` 并提交，查看提交历史和差异。提交仅记录已纳入该提交的更改。
4. 再做一次修改，选择新建分支并发起 Pull Request；检查改动，再按仓库规则合并。界面和权限可能因账户或仓库设置而不同。
5. 需要在电脑上使用图形界面同步时，可查看 [GitHub Desktop 文档](https://docs.github.com/en/desktop)。先理解本地提交与推送到远端是两个步骤。

操作参考：[创建仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)、[在 GitHub 上编辑文件](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)、[创建 Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)。

## 下载与使用开源项目

先读 README，确认系统要求、安装方法、来源和许可证。项目若提供构建好的安装包，通常可在 Releases 的 Assets 中找到适合系统的文件；并非所有项目都有安装包，具体以项目说明为准。绿色 Code 菜单可用于获取源代码，源代码是否能直接运行取决于项目。

不要只看 Star 或最后一次提交时间判断安全与维护状态；还应检查发布记录、活跃议题、来源和权限请求。下载安装文件前确认来源并按自己的环境进行安全检查。公开仓库也不意味着所有内容都可任意使用，请查看具体许可证。

参考：[从 GitHub 下载文件](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-files-from-github)、[仓库许可证](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)。

## 让 AI 参与协作

```text
描述任务和验收条件 → 在练习仓库创建分支 → AI 提出改动
    → 检查文件差异与测试结果 → 人工决定是否合并
```

- **理解项目**：让 AI 根据 README 解释项目用途、依赖与安装步骤；再对照原文和官方资料核实。
- **本地执行**：在授权范围内让编程 Agent 修改练习仓库，查看它实际执行的命令和产生的差异。提交、推送及创建 PR 是否自动执行取决于工具、权限和用户授权。
- **云端任务**：部分 GitHub 编程 Agent 支持从 Issue 发起任务并创建 PR；可用性、配置、费用和权限因产品及账户而异。参考 [GitHub 第三方编程 Agent](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents) 和 [Copilot 云端 Agent 排障](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/troubleshoot-cloud-agent)。

> **工程边界**：分支和 PR 只提供隔离与审查入口，不能自动保证正确或安全；检查敏感信息、权限、依赖和测试后再合并。密码、令牌及 API Key 不应写入仓库；如果已经泄露，应立即撤销或轮换，并按服务方指引处理，单纯删除当前文件不等于清除历史。

参考：[从仓库中移除敏感数据](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)。

## 延伸阅读

- [GitHub Pages 入门](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)：发布个人主页或项目文档，具体可用性和限制以官方说明为准。
- [管理个人资料 README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)：了解同名公开仓库的个人资料展示规则。
