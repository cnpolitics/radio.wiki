## 播客管理员操作指南（五）：协同工作
协同流程基于 [Git][git-get-start] 搭建，借助 [SourceTree][install-sourcetree] 降低操作难度。建议将 SourceTree 界面设为英文。管理员协同工作在 `master` 分支上进行。

#### 基本操作
- **Commit**（提交）：Git 自动追踪并列出本地新增或新修改过的文件，将它们添加到暂存区（stage）中后，即可执行 `commit` 操作，以形成一次源文件修改记录；当所有新增或修改的文件都被 `commit`，workspace 将处于**清空**状态。
- **Fetch**（抓取）：获取远端代码仓库（remote repo，即 GitHub 上的代码仓库）的最新状态。
- **Pull**（拉取）：将远端代码仓库的最新信息（源代码状态及所有历史记录）同步到本地，并自动合并（merge）；`pull` 之前必须确保 workspace 已**清空**。
- **Push**（推送）：将本地最新生成的代码修改记录（通常由 `commit` 及 `pull` 操作形成），推送到远端代码仓库。

#### 协同理念
- 通过合理地分配 `commit` 操作，将自己的「新增」及「修改」操作，有序地用一个或多个历史记录保存下来，并附带注释（message），以便同事了解工作进度。
- 通过 `pull` 操作，获取同事的工作进度并与自己的工作进度汇合，以便综合所有人的工作进度来推进整体进展。
- 通过 `push` 操作，将自己的工作进度推送并保存在远端代码仓库中，以便与其他同事分享和同步。

#### 常规流程
1. 随时 `fetch`；
2. 清空 workspace 并 `pull`，若有冲突（conflict）则手工解决；
3. 进行自己的新工作；
4. 用 `commit` 操作提交自己的工作进度；
5. 检查无误后 `push`。

* * *

#### 协同操作 1：`fetch`
随时 `fetch`，确认远端代码仓库的进度：

- 若远端有「超前」本地的进度，准备执行 `pull`；
- 若远端与本地进度一致，或「落后」于本地，则可直接开始自己的下一步工作。

#### 协同操作 2：`pull`
远端进度超前，进行 `pull` 操作：

1. 用 `commit` 操作**清空** workspace。
2. 执行 `pull`——点击 `pull` 按钮后，只选中下方第 2 个选项（Include messages … merge commit）。
3. 若收到冲突（conflict）提示，仔细检查发生变化的文件，并**解决冲突**。

#### 协同操作 3：解决冲突
针对单个文件的各种修改，Git 系统会自动合并；如果各修改记录间有冲突，则会标记并提示。常见的标记如下（以文本形式直接记录在对应文件中）：

```git
<<<<<<< HEAD
你最近做的修改
=======
由 pull 操作引入的其他修改记录（与上方你的修改产生冲突的部分）
>>>>>>> SOME BRANCH/COMMIT INFO
```

打开对应文件，手工修改有冲突的部分：**删除冲突标记**，并将文本内容改成你想要的状态。

#### 协同操作 4：`commit`
- 尽可能将各个文件分开 `commit`。
- 写下简短但有意义的 commit message。
- 如有必要，可随时将自己的工作进度部分或全部地进行 `commit`。

#### 协同操作 5：`push`
**谨慎**地 `push`。

- 在 `push` 前，先执行 `fetch` 及 `pull` 操作，保证自己的进度不落后于远端代码仓库。
- 待完成自己的工作，检查并确认无误，最后一次性完成 `push`。

[git-get-start]: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
[install-sourcetree]: https://github.com/cnpolitics/radio/wiki/Operator-Guide-B#%E7%AC%AC-4-%E6%AD%A5%E7%94%A8-sourcetree-%E4%B8%8B%E8%BD%BD%E6%92%AD%E5%AE%A2%E5%8F%91%E5%B8%83%E5%B7%A5%E5%85%B7

* * *

#### 相关指南
- [播客管理员操作指南（一）：环境搭建](https://github.com/cnpolitics/radio/wiki/Operator-Guide-A)
- [播客管理员操作指南（二）：发布工具](https://github.com/cnpolitics/radio/wiki/Operator-Guide-B)
- [播客管理员操作指南（三）：节目发布](https://github.com/cnpolitics/radio/wiki/Operator-Guide-C)
- [播客管理员操作指南（四）：工具升级](https://github.com/cnpolitics/radio/wiki/Operator-Guide-D)
-  播客管理员操作指南（五）：协同工作