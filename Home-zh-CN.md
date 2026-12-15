# Theatrical: StageDesk 百科

Theatrical: StageDesk(Theatrical 的附属模组)为 Minecraft 1.19.2 和 1.20.1(Fabric 与 Forge)添加了全尺寸触控 DMX 灯光控台:小巧的 **SD-1** 和更大的 **SD-X**。
它复刻了 **ETC Eos**:命令行、按键、软键和显示页面的工作方式都与 Eos 相同,所以只要你会给 Eos 控台编程,就能直接上手(爱好者制作,与 ETC 无关联)。
它通过 DMX 驱动 [Theatrical](https://modrinth.com/mod/theatrical) 灯具。

![The SD-1](https://raw.githubusercontent.com/TonyD365/theatrical-stagedesk/main/docs/images/sd1.png)

## 从这里开始

| 如果你想…… | 请阅读 |
| --- | --- |
| 安装模组、放置控台、给灯具做 Patch | [快速上手](Getting-started-zh-CN) |
| 从零搭建一场演出并运行 | [示例演出](Example-show-zh-CN) |
| 了解按键、推子和电平轮 | [控台面板](The-desk-surface-zh-CN) |
| 了解每个显示页面显示什么、怎么用 | [显示页面](The-displays-zh-CN) |
| 查某条命令 | [命令行](Command-line-zh-CN) |
| 使用大型控台 | [SD-X](The-SD-X-zh-CN) |
| 在网页浏览器里使用控台 | [网页镜像](https://github.com/TonyD365/theatrical-stagedesk/blob/main/docs/guide/web.zh-CN.md) |
| [灯具配置文件](https://github.com/TonyD365/theatrical-stagedesk/blob/main/docs/guide/fixture-profiles.zh-CN.md) | 用 JSON 文件把自己的灯加进灯库;模组如何自带 |
| 解决问题 | [常见问题与故障排除](FAQ-zh-CN) |

## 页面一览

| 页面 | 内容 |
| --- | --- |
| [快速上手](Getting-started-zh-CN) | 安装、放置控台、选择网络、Patch |
| [控台面板](The-desk-surface-zh-CN) | 推子、播放区、键盘的每一个按键、电平轮、网络下拉菜单 |
| [显示页面](The-displays-zh-CN) | 两块显示器上的每一个显示页面,以及 Browser、Home 和 Quick Access |
| [SD-X(大型控台)](The-SD-X-zh-CN) | 推子翼、target 键、编码器、键盘触摸屏 |
| [网页镜像](https://github.com/TonyD365/theatrical-stagedesk/blob/main/docs/guide/web.zh-CN.md) | 在浏览器里查看两块显示器和按键,也可以拆成独立窗口 |
| [命令行](Command-line-zh-CN) | 语法参考与示例 |
| [示例演出](Example-show-zh-CN) | 从空白控台到 GO 的完整示例 |
| [常见问题与故障排除](FAQ-zh-CN) | 常见问题 |

## 四张图看全貌

| | |
| --- | --- |
| ![Live Summary](https://raw.githubusercontent.com/TonyD365/theatrical-stagedesk/main/docs/images/wiki/doc-cl-live.jpg) | **Live。** 每个通道一块磁贴,电平颜色与 Eos 一致。选择通道、设置电平,查看舞台上正在亮的灯。[通道](The-displays-zh-CN#channels--live-tabletab-1) |
| ![ML Controls](https://raw.githubusercontent.com/TonyD365/theatrical-stagedesk/main/docs/images/wiki/doc-ml-spot.jpg) | **电脑灯。** Pan/Tilt、Color Picker、gobo 以及所有光束参数,配合编码器使用。[ML Controls](The-displays-zh-CN#ml-controlstab-5) |
| ![Magic Sheet](https://raw.githubusercontent.com/TonyD365/theatrical-stagedesk/main/docs/images/wiki/doc-magic-sheet.jpg) | **Magic Sheet。** 把灯位排成舞台平面图,点选灯具、编组和调色板。[Magic Sheet](The-displays-zh-CN#magic-sheettab-3与-magic-sheet-listtab-14) |
| ![Home](https://raw.githubusercontent.com/TonyD365/theatrical-stagedesk/main/docs/images/wiki/doc-home-workspaces.jpg) | **你的布局。** 工作区、显示器快照和 Quick Access 弹出面板。[Home](The-displays-zh-CN#home) |

## 与 Eos 的差别

只有两点:

- 可以用电脑键盘在命令行上打字;遇到不认识的词会显示 `Do you mean ...?`。
- 命令行上 At 键显示为 `@`。

## 速览

同一时间在一个 Universe 上有 512 个通道(每场演出可用 Universe 1-64),80 个子推子(submaster,2 页共 40 个实体推子),
多个带跟踪(tracking)的 cue 列表,五类调色板(强度、焦点、颜色、光束、预设),
效果、宏、快照、Magic Sheet,以及保存在全世界通用的存档中的演出文件。电脑灯可以跟随玩家
([Focus Points](The-displays-zh-CN#focus-pointstab-43与-trackablestab-44))。

---

<sub>This page is copied from [`docs/guide`](https://github.com/TonyD365/theatrical-stagedesk/tree/main/docs/guide) in the repository. To change it, edit the file there (a pull request is welcome); edits made only here would be overwritten by the next copy.</sub>
