# LibTV 操作与能力核对

## 核对模型与模式

- 按 [LibTV 选模](generation.md#libtv-选模) 核对暂时排除的模型，并结合镜头需求找候选。模型搜索用于核实能力和寻找备选。
- 用 `search_models` 的 `recommend-video` 按镜头条件找候选。`needs` 填必需控制，按需带上 `durationSeconds`、`aspectRatio` 和 `qualityPriorities`。对入围版本用 `get_model` 核对 `inputContract`。标准版和 Flash 版分别核对。搜索分数用于初筛。
- 搜索结果可能合并不同模式的能力。比如一次查询中 Kling 4.0 进入首尾帧初选，返回的参数定义未明确列出独立的首尾帧输入。后续合同查询已明确列出 H3 标准版、H3-Highspeed、Kling 3.0（O3）和 Wan 3.0 的独立首尾帧输入。开工前按当前连接查具体模式与输入组合。预算或交期有要求时查看当时价格与排队情况。连接异常时可用 `doctor`。[LibTV 视频模型能力清单](https://resonate.feishu.cn/wiki/Loxfw6XHziYRk0kKzdjcFfp9nhb#I9tkdrDkHo7bUhxlnqTcWSLQnuf)
- 画幅或原图精度超出当前模式时，可改为生成局部素材供后期合成。一次实际查询中，10240×2304 的 40:9 五秒循环未找到适用模式。按当前查询结果核实。[选型、生成与素材交接](generation.md)

## 画布操作

- 跨镜头可按模式复用主体库，并检查多视角和描述。复杂走位可在 3D 导演台分开设定演员与摄影机路径，从机位视角预演。[主体库](https://resonate.feishu.cn/wiki/Loxfw6XHziYRk0kKzdjcFfp9nhb#PqFQdKfDfotNY2xIST7cUffMnig) · [导演台轨迹](https://resonate.feishu.cn/wiki/Loxfw6XHziYRk0kKzdjcFfp9nhb#RlaFdl1vQoqSpyxmgD4cU6Llnac)
- 确认目标项目和素材节点。多模态生成按当前工具使用 `referenceImageNodes`、`referenceVideoNodes`、`referenceAudioNodes` 和相应的节点引用。首尾帧插值查 `interpolate` 的 `startFrameNode` 与 `endFrameNode`。单首帧按对应模式绑定。[视频节点说明](https://resonate.feishu.cn/wiki/Loxfw6XHziYRk0kKzdjcFfp9nhb#UsjudZSwSoXfaJxJrVDcLGOwn4e)
- `generate_video` 的 `run=false` 也会创建画布节点。按用户授权范围使用。重试时如工具支持，复用幂等键。需要查看相邻镜头是否接得上时，可按任务范围查看已有的视频合成或预演节点。[视频合成](https://resonate.feishu.cn/wiki/Loxfw6XHziYRk0kKzdjcFfp9nhb#DuS7d7x3koYV4GxBy69ckz7inRF)

公开作品可从「查看创作过程」核对节点、连线和镜序。已有证据见 [LibTV 模型案例](libtv-model-cases.md)。
