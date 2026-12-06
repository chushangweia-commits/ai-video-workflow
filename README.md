# AI 视频镜头生成

一个中文 Codex 技能。把剧本或参考片拆成分镜，写可直接使用的镜头提示词，按镜头选择 LibTV、即梦等平台的输入模式，试镜并验收素材。也可以用它接上一镜、挑选样片或准备横竖版交付。[技能说明](SKILL.md)

## 在新环境安装

使用 Codex 默认个人技能目录时，运行以下命令。

```sh
git clone https://github.com/chushangweia-commits/ai-video-workflow.git ~/.codex/skills/ai-video-workflow
```

在 Codex 里直接说“把这段剧本拆成三个镜头”或“这两版哪条更适合接上一镜”，即可按任务调用。技能会根据长期偏好和已验证的样片结果改进本地规则。

## 来源

部分导演、续拍和返修方法参考了 Emily2040 的 Seedance 2.0 Skill OS v6.7.0。随附的取帧脚本和验收记录格式保留上游 MIT 许可。[上游版本](https://github.com/Emily2040/seedance-2.0/tree/v6.7.0) · [随附许可](vendor/seedance-2.0/LICENSE)
