<div align="center">

# 🎬 许公子的工具包

**一台 Mac，一个 App，把抖音视频变成可二创的文案。**

[![Latest Release](https://img.shields.io/github/v/release/xupengcheng708-ux/xugongzi-app?style=flat-square&color=007aff&label=最新版本)](https://github.com/xupengcheng708-ux/xugongzi-app/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xupengcheng708-ux/xugongzi-app/total?style=flat-square&color=34c759&label=累计下载)](https://github.com/xupengcheng708-ux/xugongzi-app/releases)
[![Platform](https://img.shields.io/badge/平台-macOS%20Apple%20Silicon-1d1d1f?style=flat-square)](https://github.com/xupengcheng708-ux/xugongzi-app/releases/latest)
[![License](https://img.shields.io/badge/许可证-个人学习使用-86868b?style=flat-square)](#)

### [⬇ 下载最新版本 (.dmg)](https://github.com/xupengcheng708-ux/xugongzi-app/releases/latest)

<sub>下载后双击挂载 · 拖到「应用程序」· 第一次打开看 [FAQ §1](#-faq-五条最常被问)</sub>

---

</div>

<br/>

## 💡 这是什么

许公子的工具包是一个**只跑在你自己 Mac 上**的桌面 App。

把一条抖音/B站/小红书/YouTube 的视频链接粘进去，几秒钟之后，你会得到：

- 一份带**时间码**的逐字稿（Markdown 格式）
- 一份自动整理好的文案（去口语化、分段、可直接复制）
- 如果你愿意，再附带一份**对标拆解 prompt**——丢给 ChatGPT 或 Claude，就能直接看到这条视频的钩子、框架、金句

整个过程不联网（除了下视频本身），不上传，不收钱，不要登录。

<br/>

## 👀 给谁用

- 内容创作者，每天要刷大量同行视频、找选题、做对标
- 半堂好课、训练营学员，需要把上课录音、嘉宾分享转成文字稿
- 任何**「我看到一条好视频，想要它的文案」**的人

## 🚫 不是给谁用

- 想批量搬运视频去重新发布的——这个 App 不是为搬运设计的，请绕路
- 完全不会用 Mac 的小白——你至少需要会双击 .dmg、会拖文件、会打开「系统设置」
- Intel Mac 用户——目前只支持 Apple Silicon（M1/M2/M3/M4）

<br/>

---

## ⚡ 三步上手

<table>
<tr>
<td width="33%" valign="top">

### 1️⃣ 下载

去 [Releases 页面](https://github.com/xupengcheng708-ux/xugongzi-app/releases/latest) 下最新的 `.dmg`，双击挂载，把 App 图标拖到「应用程序」文件夹。

</td>
<td width="33%" valign="top">

### 2️⃣ 装依赖

第一次打开 App，去 **⚙ 设置 → 系统依赖**，点「一键安装」。会装 5 个工具，需要 3-5 分钟。

</td>
<td width="33%" valign="top">

### 3️⃣ 开用

粘一条抖音链接进去，按回车。文案会自动出现在你设置的「保存目录」里。

</td>
</tr>
</table>

> [!TIP]
> 第一次打开如果弹「**无法验证开发者**」，别慌。这是 macOS 拦截没有花 99$/年公证的 App，不是病毒。看 [FAQ §1](#-faq-五条最常被问)。

<br/>

---

## 🎁 6 大功能

> 一句话原则：**每个功能都是「粘一个链接，等几秒，拿一份 .md」**。

<br/>

### ⭐ 💡 灵感提取（最常用）

粘一条视频链接 → 自动下载 → 转写 → 整理 → 存到「灵感池」目录。
适合刷到一条好视频想立刻把文案存下来。

### 📥 抓整个号

输入一个抖音主页链接 → 拉出他全部作品列表 → **勾选你想要的那几条** → 批量下载 + 批量转写。
适合做对标账号深度拆解、扒同行的爆款规律。

### 📁 本地视频转写

不依赖网络。把本地的 .mp4 / .mov / .mp3 / .m4a 拖进去，转成带时间码的 .md。
适合处理上课录音、嘉宾分享、自己拍的素材。

### 🎵 音乐解密

把网易云、QQ 音乐离线下载的加密文件（.ncm / .qmc）解成正常 .mp3。
适合需要用音频做剪辑配乐的人。

### 🎤 人声分离

把一首歌或一段视频音轨拆成「纯人声」和「纯伴奏」两个文件。
适合做翻唱、做卡拉 OK、想要纯净人声素材。

### ⏱ 任务进度

不是独立功能，是一个**总控台**——所有后台任务（下载、转写、解密、分离）的实时状态都在这里看。
点错了？取消。卡住了？重试。

<br/>

---

## 📋 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | macOS 14 (Sonoma) 及以上 |
| 芯片 | Apple Silicon（M1 / M2 / M3 / M4），**不支持 Intel** |
| 磁盘 | 至少 5 GB 空闲（用来存模型和素材） |
| 内存 | 8 GB 起步，推荐 16 GB |
| 网络 | 首次装依赖需要联网；之后只下视频时需要网 |

### 需要的命令行工具（App 会自动帮你装）

5 个开源工具，全部通过 [Homebrew](https://brew.sh) 安装：

| 工具 | 用途 | 大小 |
|---|---|---|
| `yt-dlp` | 视频下载（B站 / YouTube 等） | ~30 MB |
| `ffmpeg` | 音视频格式转换 | ~100 MB |
| `mlx_whisper` | 苹果芯片专用的本地转写引擎 | ~500 MB |
| `python@3.11 + f2` | 抖音作品列表抓取 | ~200 MB |
| `demucs` | 人声分离模型 | ~1.5 GB |

> [!NOTE]
> 你电脑里可能已经装过其中几个。App 会自动检测，缺什么装什么，已装的不会重复装。

<br/>

---

## ❓ FAQ（五条最常被问）

<details>
<summary><b>① 第一次打开弹「无法验证开发者」/「已损坏」，怎么办？</b></summary>

<br/>

**这是 macOS 拦截没有花 99$/年公证的 App，不是 App 本身的问题。** 解决方法：

**方案 A（推荐）**：
1. 看到警告 → 点「**完成**」（**千万别点「移到废纸篓」**）
2. 打开 **系统设置** → 左侧 **隐私与安全性**
3. 滚到「安全性」区，会看到一行「**已阻止『许公子的工具包』**」
4. 点旁边的「**仍要打开**」按钮 → 输入开机密码 → 启动 ✓

**方案 B**（弹「已损坏」用这个）：
打开「终端」，粘贴这条命令：

```bash
xattr -cr /Applications/许公子的工具包.app
```

回车 → 没报错 → 回 Applications 双击 App 就能打开。

> 这一步只做一次，之后每次双击直接开。详细图文版看 [使用指南](./dmg-extra/使用指南.html) 或 [macos-first-open.html](./docs/macos-first-open.html)。

</details>

<details>
<summary><b>② 为什么下载 .dmg 这么慢？</b></summary>

<br/>

`.dmg` 文件 80-120 MB，从 GitHub 下载在国内可能比较慢。**三个加速方案**：

- **挂代理**（最稳）：把 GitHub 走代理
- **镜像下载**：去 https://ghproxy.com/ 或 https://gh.api.99988866.xyz/ 粘 release 链接
- **加许公子微信要直链**：班主任会给你内部 OSS 加速链

</details>

<details>
<summary><b>③ 装完为什么打开版本号还是旧的？</b></summary>

<br/>

99% 是新版本 `.dmg` **没有真的覆盖掉旧 App**。检查：

1. 退出 App（菜单栏 → 许公子的工具包 → 退出，**或 Cmd+Q**）
2. 去「访达 → 应用程序」找到「许公子的工具包」**右键 → 显示简介**
3. 看版本号是不是新的；如果不是，说明刚才拖进去的时候 macOS 弹「替换？」你点了「保留两者」
4. 删掉旧的那个，重新装一次

> 配置、cookie、历史记录都会保留，放心覆盖。

</details>

<details>
<summary><b>④ 抓抖音视频提示「需要登录」/「Fresh cookies needed」？</b></summary>

<br/>

抖音的接口需要登录态。第一次抓账号前要做一次「**抽 cookie**」操作：

1. 切到「📥 抓整个号」
2. 点「**① 打开登录窗口**」→ 会弹出一个抖音的网页窗口
3. 用手机抖音 App **扫码登录**
4. ⚠️ **不要关弹窗** → 先回主窗口
5. 点「**④ 我登录好了 · 抽 cookie**」→ 看到「✓ 抽取 N 个 cookie」
6. 这时再关 WebView 弹窗

> Cookie 会存到本地，下次开 App 还在。如果哪天又失败，重新走一遍 6 步即可。

</details>

<details>
<summary><b>⑤ 学员怎么入群？非学员能用吗？</b></summary>

<br/>

- **学员**：进半堂好课 2.0 的同学，加许公子微信或问班主任要专属内部群
- **非学员**：App 本体公开放在 GitHub 上，任何人都可以下载使用。**遇到问题请先看 [使用指南](./dmg-extra/使用指南.html)**，里面 90% 的坑都写了。如果还是搞不定，去 [Issues](https://github.com/xupengcheng708-ux/xugongzi-app/issues) 提一个

</details>

<br/>

---

## 🛠 出品方

<table>
<tr>
<td width="120" valign="top">

🦄

</td>
<td valign="top">

**俗人金鳞 · Monk**

抖音 [@MONKKKK](https://www.douyin.com/user/MONKKKK) · 半堂好课 2.0 出品人

「我做这个 App 就一个原因：我自己每天要刷上百条视频找选题、做对标。
我不想每条都点开看 60 秒再判断。我想要的是——粘一个链接，5 秒之后告诉我它讲了什么。
所以我做了这个工具。先给自己用，再给学员用。」

</td>
</tr>
</table>

<br/>

### 相关链接

- 📘 [完整使用指南](./dmg-extra/使用指南.html)（HTML 版，跟随 .dmg 一起分发）
- 🆘 [macOS 首次打开问题](./docs/macos-first-open.html)（独立单页，可分享）
- 🎓 [学员快速入门](./docs/student-quick-start.html)（750px 长图风格）
- 🐛 [反馈问题 / Issues](https://github.com/xupengcheng708-ux/xugongzi-app/issues)
- 📦 [所有历史版本](https://github.com/xupengcheng708-ux/xugongzi-app/releases)

<br/>

---

<div align="center">

<sub>本 App 仅供个人学习研究使用。请勿用于商业搬运、二次分发、批量盗用他人内容。</sub>

<sub>© 2026 俗人金鳞 · Built with ❤️ for content creators</sub>

</div>
