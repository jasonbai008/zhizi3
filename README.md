# zhizi3 · 智子 3.0 Live

智子 —— 基于 Gemini Live API 的实时语音聊天机器人。单页应用，无构建、无框架依赖，浏览器直接打开即可对话。

## 功能特性

- **实时语音对话**：通过 WebSocket 连接 Gemini Live API，边说边聊，全双工交互
- **模型切换**：内置 4 个 Live 模型（默认 `gemini-4-live`），选择持久化到 `localStorage`（key: `zhiziLiveModel`）
- **声音切换**：内置 8 个预置音色（Zephyr、Puck、Charon、Kore 等），持久化到 `localStorage`（key: `zhiziLiveVoice`）
- **实时字幕**：基于 `inputTranscription` / `outputTranscription` 增量片段拼接，实时显示用户与 AI 的对话文本
- **语音打断**：检测到用户插话（`interrupted`）立即停止 AI 播放，自然抢话
- **动态视觉**：Lottie 嘴部动画随播放状态开合，球体（Orb）随麦克风输入与 AI 输出的实时电平起伏
- **屏幕常亮**：通话中请求 Screen Wake Lock，移动端息屏时自动降级为隐藏视频兜底方案
- **开场提示音**：连接建立（`setupComplete`）后播放 `stream-start.ogg`，在用户点击手势内预先解锁，兼容 iOS Safari

## 技术实现

| 环节 | 说明 |
| --- | --- |
| 上行音频 | `getUserMedia` 采集麦克风 → `ScriptProcessor` 取样 → 降采样到 16 kHz → 16-bit PCM → Base64 上行 |
| 下行音频 | Gemini 返回 24 kHz PCM（Base64 inlineData）→ 解码排队 → 按 `nextPlayTime` 时间线无缝连续播放 |
| 协议 | 连接后发送 `setup`（模型、音色、systemInstruction、双向转写配置），之后处理 `serverContent` 消息流 |
| 代理 | 实时语音接口 |
| 转写 | 增量片段只追加不覆盖；`turnComplete` 仅收口用户气泡，AI 气泡等待迟到的转写片段 |

## 文件结构

```
zhizi3/
├── index.html         # 全部页面、样式与逻辑（单文件应用）
├── lottie.min.js      # Lottie 动画库
├── talk.json          # 嘴部动画资源
└── stream-start.ogg   # 连接成功提示音
```

## 使用方法

1. 用现代浏览器（Chrome / Edge / Safari 等）打开 `index.html`
2. 点击「开启实时对话」，授予麦克风权限
3. 顶部可切换 Live 模型与音色，底端按钮随时结束对话
4. 需要访问代理域名的网络环境；HTTPS 或 localhost 下才可使用麦克风与 Wake Lock
