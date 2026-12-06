# 案例与工具

案例里的参数记录当时的生成条件。判断能否复用某个办法时，区分作者陈述、实际节点输入、生成结果和已进入成片的镜头。当前能力从目标平台实际核对。

## 按镜头找案例

| 需要研究的镜头 | 可查的公开案例 |
| --- | --- |
| 多人对白、动作接续与反应点 | [LibTV 模型案例](libtv-model-cases.md)里的《坠星》《持械入宋》，[TapNow 案例](tapnow-cases.md)里的《北醫跨領域學士宣傳片》 |
| 产品特写、运镜揭晓与广告落版 | [LibTV 模型案例](libtv-model-cases.md)里的智能穿戴 TVC 与产品视觉调性模板，[即梦案例](jimeng-cases.md)里的《护肤品展示》，[TapNow 案例](tapnow-cases.md)里的《柠檬苏打 TVC》 |
| 动作奇观、空间连续性与歌词动画 | [即梦案例](jimeng-cases.md)里的《Seedance2.0黑马》，[TapNow 案例](tapnow-cases.md)里的《天台决斗》《无人之梦》《Neon Pixel Pastel》 |
| 参考视频换角色和场景、短剧情绪转折 | [即梦案例](jimeng-cases.md)里的《诺姆》和君心如月的演讲片段 |
| 国风实拍质感、手机 Vlog、多参考落到具体镜头 | [SansanYe 的抖音案例和公开教程](sansanye-cases.md) |
| 固定构图、前中后景、焦点和景深、摇移推拉、焦距变化、镜头落幅 | [Higgsfield 摄影案例与提示词](higgsfield-cases.md) |

- **《铁兵小队》一键出片工作流＋角色裂变，YOUNG。** 可见按秒分段的提示词，涵盖角色造型、武器、逐人动作、遮挡接镜、队形参考和收尾微动。拍群像可先定尾帧队形，再安排每人一个可辨识动作。收尾核对人数、站位、武器和轮廓。[LibTV 作品](https://www.liblib.tv/detail/df97cefa6fbf4d4fa9c7f08a0020c024)
- **《金蝉脱壳》，牛斗。** 可见歌词、场景、分镜宫格与废弃初稿，节点标注了曝光、特写和变脸等问题。可参考其做法保留未选版本和原因，再针对出问题的镜头返工。[LibTV 作品](https://www.liblib.tv/detail/f730b77dd2d34b2fa2a1104eecefd2bc)

继续查找公开作品可从 [LibTV 创作精选](https://www.liblib.tv/wappro)、[宝藏画布发现计划](https://www.liblib.tv/activity/73) 和 [TapTV](https://app.tapnow.ai/home/taptv) 开始。

## 外部参考

以下资源按需查阅。当前可调用的工具以所在环境为准。

- 火山方舟的 `sd25-pe` 和 `sd2-pe` 分别用于 Seedance 2.5 和 2.0 的提示词优化。字节跳动的 GitHub 示例针对 2.0。技能已采用的写法见 [分镜与提示词](shot-prep.md)。[火山方舟技能目录](https://docs.volcengine.com/docs/ark/ark-document-skills) · [Seedance 2.0 示例](https://github.com/bytedance/agentkit-samples/blob/main/skills/byted-sol-seedance-prompt/SKILL.md)
- `libtv-video-agent` 是从分镜、关键帧到 FFmpeg 剪辑的社区示例。项目参数按所用模型和交付方式设置。[libtv-video-agent](https://github.com/PomeloR611/libtv-video-agent)
- LibTV 插件目录有白模预演、配乐驱动广告和导演提案的工作流。平台技能目录里的标题可用于发现资源，具体操作依据已查阅的正文或画布。[LibTV 插件目录](https://github.com/liblib-ai/marketplace/blob/main/README.md)
- 故事节拍可查 fal 的 Storytelling，图生视频动作表达可查 Runway 指南。若项目选择相应平台，另查可用连接。[fal Storytelling](https://github.com/fal-ai-community/skills/blob/main/skills/storytelling/SKILL.md) · [Runway 提示词指南](https://academy.runwayml.com/guides/prompting-guide) · [Runway Studio Skills](https://github.com/runwayml/runway-studio-skills) · [Higgsfield Generate](https://github.com/higgsfield-ai/skills/blob/main/skills/higgsfield-generate/SKILL.md)
