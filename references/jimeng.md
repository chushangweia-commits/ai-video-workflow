# 即梦操作

视频生成以主技能中的平台顺序为准。选定即梦后，按用户指定的网页或画布入口处理。需要操作国内即梦画布且未指定入口时，优先用已安装的官方全能画布 CLI `dreamina-canvas`，按命令名或当前机器上的实际路径调用。仅有网页入口时，可在获准访问的即梦画布中完成素材绑定和操作。官网另有短剧创作 CLI，按交付物选择。国内即梦画布使用即梦账号与对应空间的权益。[即梦官方安装页](https://jimeng.jianying.com/ai-tool/install?from_page=banner)

## 连接与模型

- 用 `auth status` 查本机登录状态，用 `canvas ls` 只读验证能否访问当前账号或空间的画布。只有需要登录时才执行 `auth login`，用本次的官方链接让用户授权。非交互模式收到设备授权请求后，用同一次的 `auth wait` 完成授权，再验证画布访问。
- 用 `model list --type video` 或 `model find` 查当前模型与模式，参数以已装 CLI 的帮助和返回值为准。需要定位已有作品的素材时，可用 `node find` 查所在画布，用 `node show` 查具体节点。执行前确认目标画布与空间。用显式项目 ID 时按命令的 `--project-id` 参数传入。

## 参考与生成

- 当前 CLI 将首尾帧和多模态参考分为不同模式。已有画布素材可用 `--ref node:<节点 ID>` 绑定，提示词按需用 `{{node:<节点 ID>}}` 指定具体引用。网页全能参考里的 `@素材` 和 CLI 节点引用各按对应入口使用。生成前核对素材、模型、模式、时长与画幅。[即梦 Seedance 2.5](https://jimeng.jianying.com/tools/seedance-2-5) · [即梦画布说明](https://jimeng.jianying.com/tutorials/drama-studio/canvas)
- `node create video` 会保存节点。实际生成按当前 CLI 的报价、授权和执行流程处理。提交后保留项目 ID、节点 ID 和提交 ID。状态不明时，先用 `operation status` 或 `operation wait` 查原任务。结果完成后核对可播放媒体及节点绑定。
- 做多镜头短剧时，可先审阅同组分镜，再用工作室的「智能预演」把关键分镜图插回相应片段。用预演检查相邻镜头的站位、走向与景别，再处理需调整的片段。[即梦智能预演手册](https://jimeng.jianying.com/tutorials/drama-studio/preview)

公开作品详情可核对作者提示词、参考条目、模式、时长与画幅。用播放器核对选取的画面。工作方法见 [即梦案例](jimeng-cases.md)。
