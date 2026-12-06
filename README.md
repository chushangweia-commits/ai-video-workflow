# AI 视频镜头生成

用中文把剧本或参考片拆成分镜，写可提交的镜头提示词，从采用片段的剪辑出点续拍，或比较两条样片哪条更适合剪进成片。腾讯 WorkBuddy、Kimi Code、Codex、Claude Code 和 GitHub Copilot CLI 使用同一份技能包。[下载 ai-video-workflow.zip](https://raw.githubusercontent.com/chushangweia-commits/ai-video-workflow/main/downloads/ai-video-workflow.zip) · [完整技能说明](SKILL.md)

## 腾讯 WorkBuddy

下载上面的 ZIP。在 WorkBuddy 左侧打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，直接选中 ZIP。在「已安装」中确认 `ai-video-workflow` 已开启。新建任务，附上剧本或参考图，就可以用中文描述要做的镜头。[WorkBuddy 官方技能指南](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)

> 把这个 10 秒咖啡广告拆成三个镜头。保留包装图上的字标，最后两秒定在产品上。给我每镜可粘贴到即梦的提示词和要绑定的参考图，先只做分镜和提示词。

## Kimi Code、Codex、Claude Code 和 GitHub Copilot CLI

在要制作视频的项目根目录，按下表建立技能目录，将 ZIP 的内容解压到里面。解压后应直接看到 `SKILL.md`、`references/` 和 `vendor/`。打开该项目并新开会话即可使用。

| 客户端 | 项目内的解压位置 | 调用或检查方式 |
| --- | --- | --- |
| Kimi Code 桌面端和 CLI | `.agents/skills/ai-video-workflow/` | 输入 `/skill:ai-video-workflow` 再写任务。桌面端也可输入 `/` 选择技能。[桌面端说明](https://www.kimi.com/code/docs/kimi-code-desktop/settings-and-extensions.html) · [CLI 说明](https://www.kimi.com/code/docs/kimi-code-cli/customization/skills.html) |
| Codex | `.agents/skills/ai-video-workflow/` | 直接描述镜头任务，或输入 `$ai-video-workflow` 指定技能。[Codex 技能说明](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | `.claude/skills/ai-video-workflow/` | 输入 `/ai-video-workflow` 再写任务。[Claude Code 技能说明](https://code.claude.com/docs/en/skills) |
| GitHub Copilot CLI | `.agents/skills/ai-video-workflow/` | 已打开的会话可用 `/skills reload` 刷新，再用 `/skills get ai-video-workflow` 检查，随后描述任务。[Copilot CLI 技能说明](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |

沿用 Codex 个人技能目录的用户，也可以用 Git 安装。

```sh
git clone https://github.com/chushangweia-commits/ai-video-workflow.git ~/.codex/skills/ai-video-workflow
```

## 可以直接做什么

- 分镜、提示词、参考素材绑定清单和试镜方案可以在对话里完成。实际在 LibTV、即梦或 TapNow 建节点、提交生成，需要当前客户端能访问对应的平台和项目。只有对话可用时，技能会给出可粘贴的提示词和设置，并标明哪些镜头待提交。
- 上传样片后，可按实际能看到和听到的内容验收动作、接点、声音及横竖版裁框。需要从本地视频提取首尾帧时可用随附脚本，需 Python 3 和 FFmpeg。也可以提供从采用片段剪辑出点导出的画面。[续拍与取帧](references/take-continuity.md) · [交付检查](references/delivery-versions.md)
- 长期偏好和经样片验证、可以复用的改法会进入个人可写的技能副本。安装目录只读时，技能会根据可用权限保存到已有制作约定，或把待保存的条目随交付给出。

## 来源

部分导演、续拍和返修方法参考了 Emily2040 的 Seedance 2.0 Skill OS v6.7.0。随附的取帧脚本和验收记录格式保留上游 MIT 许可。[上游版本](https://github.com/Emily2040/seedance-2.0/tree/v6.7.0) · [随附许可](vendor/seedance-2.0/LICENSE)
