# Matrix Design

一份给 AI 编程助手用的中文设计技能。从一个具体场景出发，设计官网、工作台和聊天界面，也可以把这套方法用于其他产品。

**用户把一件事交出去，离开后发生了什么，回来又能从哪里接手？**

[阅读技能](SKILL.md) · [官网](references/site.md) · [工作台](references/studio.md) · [MatrixChat](references/chat.md)

![Matrix 官网首屏，GitHub 的一次 CI 失败触发排查和补测试两项任务](references/screens/home.png)

## 在 Codex 中使用

在 macOS 或 Linux 上，用 GitHub CLI 将整个仓库装到个人技能目录。

```sh
gh repo clone RyaoVen/matrix-design "${CODEX_HOME:-$HOME/.codex}/skills/matrix-design"
```

打开新会话，用 `$matrix-design` 指定技能。可以直接试试这条请求。

> 用 $matrix-design 设计一个资料检索工作台。用户发现两份原文说法不同，应该能对照段落，点开出处，再回到刚才的位置。给出桌面和手机布局，以及其中一份原文无法打开时的处理方式。

其他支持 Agent Skills 的工具也可以直接读取根目录的 [SKILL.md](SKILL.md)。请保留同级的 `references/` 目录，里面有三份设计参考和 15 张界面图。

## 一次失败的 CI，三种看法

| [官网演示](references/site.md) | [工作台队列](references/studio.md) | [调度白板](references/studio.md) |
| --- | --- | --- |
| [![选择事件源，查看两项分工和结果](references/screens/demo.png)](references/screens/demo.png) | [![按状态排列任务，突出待确认的操作](references/screens/queue.png)](references/screens/queue.png) | [![有因果关系的任务用箭头连接，独立任务各自排列](references/screens/flow-dark.png)](references/screens/flow-dark.png) |
| 访客想知道出错后能交给谁。让他换一个事件源，看看分工如何变化。 | 开发者回来后要找等自己确认的操作。把它单列出来，点开就能核对范围。 | 同一次请求里有几项任务，哪些互相依赖？只有能确认因果关系时才画连线。 |

## 从工作台到对话

[MatrixChat 设计预览](references/chat.md) 把同一个问题换成了「昨天聊到哪儿了」。用一张照片、一处可引用的细节和一句有立场的回应，让用户能接着聊。

![MatrixChat 设计预览，聊天双方围绕猫窝和纸箱展开对话](references/screens/chat-wide.png)

本仓库仅包含设计技能与参考图。界面图来自本地浏览器，使用演示流程、虚构账户与预设对话。产品入口和功能以目标项目的实际版本为准。
