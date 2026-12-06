# AI 视频镜头生成

把剧本、参考图或已拍片段交给 agent，可以从当前卡住的一镜开始，也可以一次拿到整段剧情的分镜和提示词。腾讯 WorkBuddy、Kimi Code、Codex、Claude Code 和 GitHub Copilot CLI 使用同一份中文技能包。[下载 ai-video-workflow.zip](https://raw.githubusercontent.com/chushangweia-commits/ai-video-workflow/main/downloads/ai-video-workflow.zip) · [完整技能说明](SKILL.md)

## 它能帮你做什么

| 制作时遇到的问题 | 可以得到什么 |
| --- | --- |
| 有剧本、产品图或角色图，要开始拍 | 把剧情拆成逐镜镜头卡，写清主体动作、机位、灯光和落幅。交付可粘贴的提示词，并标出哪张参考图负责人物、场景或首尾构图。[分镜与素材绑定](references/shot-prep.md) · [Seedance 提示词](references/seedance-directing.md) |
| 群戏看不清谁在说话，或长镜头、音乐卡点难安排 | 排出人物站位、视线、摄影机路线和听者反应，把动作落到台词、鼓点或音效的具体一拍。[场面调度](references/scene-direction.md) · [声音与节拍](references/music-and-sync.md) |
| 上一镜已经采用，下一镜接不上 | 从剪辑出点核对人物朝向、持物、光线和声点，写出下一镜从哪个动作开始。可以直接提供出点帧，也可以用随附脚本调用本机的 Python 3 和 FFmpeg 提取首尾帧。[续拍与取帧](references/take-continuity.md) |
| 想试模型，或两条样片拿不准用哪条 | 按镜头最难控制的部分选择首图、首尾帧或多参考等模式。对比样片后标出可用区间、具体问题，以及剪掉几帧、局部修补或重拍的理由。[试镜与验收](references/generation.md) · [样片返修](references/take-continuity.md#决定是否重做) |
| 同一条片要交横版、竖版、短版或配音版 | 拍前规划裁框、字幕留白和可复用镜头。交付前对照实际文件检查画幅、时长、声轨、声画同步和需要单独交接的图层。[多版本交付](references/delivery-versions.md) |
| 看中某种拍法，想用到自己的片子里 | 从 33 条按片种整理的拍法示例找起点。拆公开案例时，分别核对作者说明、参考素材、画布参数和能看到的成片，再提炼适合本镜的做法。[片种拍法](references/genre-setups.md) · [公开案例拆解](references/cases-and-tools.md) |

分镜和提示词可以直接在对话里完成。实际在 LibTV、即梦或 TapNow 建节点和提交生成，需要当前客户端能访问对应的平台和项目。只有对话可用时，交付物会写明逐镜提示词、素材绑定、参数和待提交状态。

支持自动选择技能的客户端可按任务调用。例如讨论接拍时，只说“这条接不上”，就会沿用前文已采用的版本。经样片验证的改法和用户明确的长期偏好可保存到个人技能副本。安装目录只读时，使用已有且获准写入的制作约定，或交付一条可复制的待保存规则。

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

## 来源

部分导演、续拍和返修方法参考了 Emily2040 的 Seedance 2.0 Skill OS v6.7.0。随附的取帧脚本和验收记录格式保留上游 MIT 许可。[上游版本](https://github.com/Emily2040/seedance-2.0/tree/v6.7.0) · [随附许可](vendor/seedance-2.0/LICENSE)
