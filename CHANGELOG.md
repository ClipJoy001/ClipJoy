# Release notes · 版本记录

## v3.0.3 · More HTTPS sites / 更多网站支持

**[Download ClipJoy-3.0.3.zip · 下载安装包](https://github.com/ClipJoy001/ClipJoy/releases/download/v3.0.3/ClipJoy-3.0.3.zip)** · [English guide](https://github.com/ClipJoy001/ClipJoy/blob/main/README.md) · [中文教程](https://github.com/ClipJoy001/ClipJoy/blob/main/README.zh-CN.md)

### English

- Try video detection on more public HTTPS pages. Play the video first, then open ClipJoy. For media hosted on another domain, review the site and select **Allow media access** if you trust it.
- Save MP4 files and compatible unencrypted HLS videos on demand. This update improves audio and video merging for separate fMP4 tracks, audio selection and handling of slow downloads.
- Paste up to 10 links separated by spaces or line breaks. ClipJoy processes up to three at once. The limit is 512 MiB per video. YouTube, live streams and DRM-protected media are excluded.

### 简体中文

- 新增通用网页识别，可在更多公开 HTTPS 页面尝试提取视频。先播放视频，再打开 ClipJoy。若媒体来自其他域名，请核对域名，确认可信后点击「允许访问视频源」。
- 支持 MP4 和兼容的未加密 HLS 点播视频。改进独立 fMP4 音视频轨道合并、音轨选择和慢速下载处理。
- 每批可粘贴最多 10 条链接，用空格或换行分隔，最多同时处理 3 条。单个视频上限为 512 MiB。不支持 YouTube、直播或受 DRM 保护的内容。

**Installation / 安装** — Extract **ClipJoy-3.0.3.zip** and load the folder containing `manifest.json` in Chrome 116+ with Developer mode enabled. 解压 **ClipJoy-3.0.3.zip**，在桌面版 Chrome 116 或更高版本中开启开发者模式，加载包含 `manifest.json` 的文件夹。请勿下载 GitHub 自动生成的 **Source code** 压缩包。

SHA-256 `b29831b73ec97fc5be84e9c54a3f572ffdf4863f4d35b71048e280c34ec710ab`

## v3.0.2 · Paste links / 链接提取

**[Download ClipJoy-3.0.2.zip · 下载安装包](https://github.com/ClipJoy001/ClipJoy/releases/download/v3.0.2/ClipJoy-3.0.2.zip)** · [English guide](https://github.com/ClipJoy001/ClipJoy/blob/main/README.md) · [中文教程](https://github.com/ClipJoy001/ClipJoy/blob/main/README.zh-CN.md)

- Paste up to 10 unique links separated by spaces or line breaks. ClipJoy processes up to three at once and reports errors for each link.
- Improved TikTok media selection and response checks to reduce HTTP 403 failures. Playback of original H.264 or HEVC video depends on your system and player.
- 一次可粘贴最多 10 条不同链接，用空格或换行分隔。最多同时处理 3 条，失败时逐条显示原因。
- 优化 TikTok 在当前浏览器会话中的视频源选择与响应检查，减少 HTTP 403 错误。原始视频可能采用 H.264 或 HEVC 编码，播放效果取决于系统和播放器。

Extract the ZIP and load the folder containing `manifest.json` in Chrome 116+ with Developer mode enabled. The automatic **Source code** archives contain documentation only.

解压安装包，在桌面版 Chrome 116 或更高版本中开启开发者模式，加载包含 `manifest.json` 的文件夹。GitHub 自动生成的 **Source code** 压缩包仅含说明和品牌图片。

SHA-256 `394823161163513492d70f8fc2525bc2ea4a63a22f86fc903b1652fa68e5d265`

## v3.0.1

Improved video detection on X (Twitter).

改进 X（Twitter）视频识别。
