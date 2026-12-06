# TapNow 操作

## 连接与公开画布

- 需要核对连接时，用 `list_visual_projects` 等只读操作验证，再查看已授权工具的能力。插件默认授权如返回 `invalid_scope`，以所连接 MCP 资源的元数据为准。在 OpenAI 专用端点显式请求 `mcp.tools.read` 和 `mcp.tools.invoke` 曾成功列出画布。使用自定义 MCP 时，按当前 TapNow 站点匹配官方地址。[TapNow 接入指南](https://docs.tapnow.ai/zh/docs/mcp/add-a-custom-connector) · [插件 MCP 权限范围](https://mcp.tapnow.ai/.well-known/oauth-protected-resource/api/agent-gateway/mcp/openai/mcp)
- TapTV 的「查看创作过程 → 打开画布」进入只读预览。用「重置」缩放全图，沿连线查看参考素材，点视频节点核对提示词、模型和模式。「解读创作思路」会克隆工程、启动平台 Agent 并消耗 Tapies。仅研究案例时使用只读预览。[TapTV 公开画布说明](https://docs.tapnow.ai/zh/docs/publish/publish-to-taptv) · [已拆解案例](tapnow-cases.md)

## 模型核对与制作

- 以目标画布的视频节点参数或当前 TapNow 工具提供的能力为准。查看模型版本、首尾帧或全能参考模式、素材组合、画幅、时长和音频选项。当前 `create_video` 的直接参考参数是 `image_ids`。需要绑定源视频时，查 TapNow 画布或当前支持该任务的工具。用户要求续拍并换场景时，把场景变化安排在新增片段里。要求保留原声时，核对哪些区间有可复用的原声及同步方式。[在其他 Agent 中使用 TapNow](https://docs.tapnow.ai/zh/docs/mcp/use-tapnow-in-other-agents)
- 用 `create_video` 提交后，将返回的 `node_ids` 和 `project_id` 传给 `get_production_result`。走 TapNow Agent 任务时，用 `tapnow_get_task` 查对应的 `task_id`。结果完成后，在目标画布或交付文件核对媒体能否播放以及实际应用的参数。
