# 许公子的工具包

> macOS App · 内容创作者的本地工具集 · Tauri 2.0 + React + Apple Silicon 原生

一个用 Claude Code 做的 macOS 桌面 App，把短视频创作者最高频的 5 个本地 ETL 任务（下载 / 转写 / 抓取 / 解密 / 分离）集成到一个窗口里跑。不联网、不上传任何数据。

## 下载

去 [Releases](../../releases/latest) 拿最新版 dmg → 拖到「应用程序」→ 首次打开右键选「打开」（绕过未公证警告）。

仅支持 **Apple Silicon Mac**（M1/M2/M3/M4）。

## 6 个功能

| Tab | 用途 |
|---|---|
| 💡 灵感提取 | 单条视频 URL → 下载 → mlx_whisper 转写 → 存到「灵感池」（抖音/小红书/B站/YouTube）|
| 📥 抓整个号 | 抖音主页 URL → 列全部作品 → 用户筛选 → 批量下载 + 转写 |
| 📁 本地视频 | 本地 mp4/mp3/wav → 转写为 md（支持批量 + 拖拽）|
| 🎵 音乐解密 | .ncm（网易云加密）→ .mp3/.flac 纯本地算法解密 |
| 🎤 人声分离 | 音频/视频 → 人声 + 鼓 + 贝斯 + 其他 多轨分离（UVR 引擎）|
| ⏱ 任务进度 | 后台任务实时状态 |

## 系统依赖

App 首次打开会在「⚙ 设置 → 系统依赖」面板里检测 + 一键安装：

- **Homebrew**（必须手动装 [brew.sh](https://brew.sh)，5 分钟）
- **yt-dlp / ffmpeg**（一键 `brew install`）
- **mlx_whisper / f2 / audio-separator**（一键 `uv` 装到独立 Python 3.11 venv，不依赖系统 Python）

## 版本节奏

每个版本的更新内容看 [Releases](../../releases) 页面。App 内「⚙ 设置 → App 本体更新」可一键检查云端最新版。

## 给学员的话

- App 里所有数据都存在你自己机器（`~/.xugongzi-toolkit/` + 你在设置里指定的保存目录）
- 不联网、不上传、不收集任何使用数据
- 出问题去 [Issues](../../issues) 反馈或者直接微信找我

---

出品：**俗人金鳞📯Monk** · 抖音号 MONKKKK
