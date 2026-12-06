# 多版本与交付检查

先记用户要交的版本与规格。只做分镜或提示词时，按需求安排构图、留白和素材。验收以实际生成片、实拍片或送审文件为据。精确剪辑、配音混音、字幕制作、调色和导出依本次约定的后期交付执行。

## 在分镜阶段为各版本取景

| 交付需要 | 取景与素材决策 |
| --- | --- |
| 横版和竖版共用 | 按实际裁框和投放界面遮挡区预览，逐镜检查脸、手、产品证据、字幕位置，以及横向运动会不会出框。两人横向分站时若无法同时保住关系，可改前后景、另构竖版镜或单拍插镜。 |
| 主片和短版 | 从目标时长反推必留的钩子、产品或剧情证据、最后要读清的画面。优先缩短可调整的过场，给锁定的拍点留足阅读时间。装不下时标出时长缺口。 |
| 多语种或无字底片 | 留出可放字幕和版本文案的干净区域，保留无字画面及可替换标题层。分清口播语言、字幕语言和市场版本。中文字幕可注明简繁，字幕换行和停留时长按目标语言实看。需要无障碍字幕时补必要的声音和说话人。 |
| 品牌、调色和声音交接 | 用定版产品图与客户色样对照外形和颜色。第三方音乐、声音、品牌图或人物素材按项目实际使用范围记录来源。需替换时给出授权素材或可独立替换的原创画面和音轨。 |

例如一条首饰盒广告要出横版、竖版和无字底片。开盖手和扣件在竖版裁框内都要读得清。若横版两端分别是手和盒，单拍竖构图的开盖动作比裁掉一只手更可靠。盒盖停稳的定版镜可供两版共用，字标、字幕与市场文案按约定放在可替换的图层。

## 从文件取数，再看实际画面

有本地样片时，用 `ffprobe` 读取容器时长、视频尺寸、像素宽高比、帧率信息、旋转元数据、色彩标记和音轨。以下用本机即梦自带的工具，有系统版时可直接运行 `ffprobe`。

```sh
"/Applications/即梦 AI.app/Contents/Resources/agent/tools/ffmpeg/bin/ffprobe" \
  -v error -show_entries \
  'format=duration:stream=index,codec_type,codec_name,width,height,sample_aspect_ratio,display_aspect_ratio,avg_frame_rate,r_frame_rate,pix_fmt,color_range,color_space,color_transfer,color_primaries,sample_rate,channels,channel_layout:stream_side_data=rotation:stream_tags=language,rotate' \
  -of json "/项目/交付/候选.mp4"
```

- **画面。** 用实际显示方向和像素宽高比判断横竖版。检查全速播放、按目标裁框预览、再停在容易出错的帧上，看抖动、闪烁、色带、口型和字幕遮挡。平均帧率用于初查，有变帧率或精确同步要求时再看逐帧时间戳。元数据缺项记作未知。
- **色彩。** 提示词写灯源、反光和材料层次。后期按源文件的实际色彩解释、项目工作空间和约定输出变换交接。标为 Rec.709、HDR 或进入 ACES 流程的项目，还要用监看、示波器和色样核对高光、肤色、产品色及各版转换结果。
- **声音。** 有音轨只说明容器里有音频。按全速听对白和声点，换帧率后再查口型。响度和真峰值用最终混音实测，与收片指标比较。交配音版时核实无字底片、对白、音乐、效果和环境声哪些有独立文件，有无去掉原对白的音乐效果混合轨（M&E）。只有总混时，标明待补的层。[声音与节拍](music-and-sync.md)
- **交接。** 把版本、镜号、文件、比例、语言、拟用区间和已发现的问题关联起来，区分样片、已采用素材和待做的版本。用户只要某一种交付时只准备对应材料。

怀疑只有静音轨时，可用同目录的 `ffmpeg` 解码选定音轨，配合监听检查。以下命令统计第一条音轨全段的采样，若各声道峰值和 RMS 均为 `-inf`，解码结果为数字静音。有信号的音轨还要与原录音或声点对照，才能核实是否为所需原声。

```sh
"/Applications/即梦 AI.app/Contents/Resources/agent/tools/ffmpeg/bin/ffmpeg" \
  -nostdin -hide_banner -i "/项目/交付/候选.mp4" -map 0:a:0 \
  -af astats=metadata=0:reset=0 -f null -
```

本页依据[上游多画幅规划](https://github.com/Emily2040/seedance-2.0/blob/v6.7.0/references/aspect-ratio-delivery.md)、[色彩交接](https://github.com/Emily2040/seedance-2.0/blob/v6.7.0/references/color-pipeline-aces.md)、[字幕和本地化](https://github.com/Emily2040/seedance-2.0/blob/v6.7.0/references/subtitles-localization.md)与[交付验收](https://github.com/Emily2040/seedance-2.0/blob/v6.7.0/references/delivery-qc.md)整理。
