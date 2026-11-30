# Rake

See where the space went. Then clean.
一眼看清空间去哪了，再动手清理。

Built for people who work with AI agents.
为和 AI agent 一起干活的人而做。

[![GitHub Downloads](https://img.shields.io/github/downloads/JonasJoe233/rake-mac/total)](https://github.com/JonasJoe233/rake-mac/releases) [![GitHub Release](https://img.shields.io/github/v/release/JonasJoe233/rake-mac)](https://github.com/JonasJoe233/rake-mac/releases) [![GitHub Stars](https://img.shields.io/github/stars/JonasJoe233/rake-mac)](https://github.com/JonasJoe233/rake-mac/stargazers) [![License](https://img.shields.io/github/license/JonasJoe233/rake-mac)](https://github.com/JonasJoe233/rake-mac/blob/main/LICENSE) [![macOS](https://img.shields.io/badge/macOS-13%2B-blue)](https://github.com/JonasJoe233/rake-mac#download)

![Disk map building](docs/rake-demo-map.gif)

![The 283 GB question](docs/rake-demo-hook.gif)

[Watch the full 34-second video](https://jonasjoe233.github.io/rake-mac/#video)

上面是两段 8 秒动图，完整 34 秒视频在官网（自动播放）。

<sub>Music: "Werq" Kevin MacLeod (incompetech.com) · [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)</sub>

## Is this you? / 是不是你？

- Your Mac says the disk is almost full, and you didn't download anything big.
  你的 Mac 说磁盘快满了，可你明明没下什么大东西。
- You found a 200 GB folder. Three AI chats gave you three different answers about deleting it.
  你找到一个 200 GB 的文件夹，问了三个 AI，得到三个不同的删除建议。
- You asked your AI agent to clean up. It can't touch files outside its sandbox.
  你让 AI 助手帮忙清理，它碰不了沙盒外的文件。

Rake draws your whole disk as one map, so you see what is taking the space.
It marks what is safe, shows the exact list, and moves nothing until you confirm.
iCloud Drive, Photos, Keychains and backups are never touched.

Rake 把整块磁盘画成一张图，空间被谁占了一目了然。
它会标出哪些可以安全清理，给你一份精确的清理清单，没经过你确认，什么都不会动。
iCloud 云盘、照片、钥匙串和备份，永远不会碰。

Rake draws your disk as one map, tells you which parts are safe to clean, and shows the exact list before anything is touched.
Rake 把磁盘画成一张图，告诉你哪些可以安全清理，动手之前先给你看精确清单。

## Download / 下载

[Rake.dmg](https://github.com/JonasJoe233/rake-mac/releases/latest/download/Rake.dmg) · macOS 13+ · Apple silicon and Intel
[Rake.dmg](https://github.com/JonasJoe233/rake-mac/releases/latest/download/Rake.dmg) · macOS 13+ · Apple 芯片与 Intel 通用

Or install from Terminal:
或从终端安装：

```sh
curl -fsSL https://raw.githubusercontent.com/JonasJoe233/rake-mac/main/install.sh | bash
```

## How it works / 工作原理

- **See it. / 先看清。** Rake draws your whole disk as one map.
  Rake 把整块磁盘画成一张图。
- **Tick what's safe. / 勾选能清的。** You tick what to clean. Caches are safe; old downloads are "check first".
  由你勾选要清理的内容。缓存是安全的；旧下载文件是"先看一眼"。
- **Check it. / 再核对。** The exact list. Nothing else is touched.
  精确的清单。除此之外什么都不会碰。

Caches go. Everything else waits in the Trash.
缓存清掉，其余的先留在废纸篓里。

## Opening Rake the first time / 首次打开 Rake

Rake isn't signed with a paid Apple developer certificate, so macOS asks before opening it the first time.
Rake 没有使用付费 Apple 开发者证书签名，所以 macOS 首次打开时会弹出提示。

- On macOS 15 and later: open Rake once, close the warning, then go to System Settings → Privacy & Security and click Open Anyway.
  macOS 15 及更新：打开一次 Rake，关闭警告，然后去"系统设置 → 隐私与安全性"，点"仍要打开"。
- On macOS 13 and 14: right-click Rake in Applications and choose Open.
  macOS 13 和 14：在"应用程序"里右键点 Rake，选"打开"。

The Terminal command downloads Rake.dmg from GitHub Releases, copies Rake into /Applications and ejects the disk image. Files downloaded by curl don't carry the quarantine flag, so macOS doesn't show the warning. It never asks for your password.
终端命令会从 GitHub Releases 下载 Rake.dmg，复制到 /Applications，然后推出磁盘映像。用 curl 下载的文件没有隔离标记，所以 macOS 不会弹警告。全程不会要你的密码。

When Rake first reads Desktop, Documents or Downloads, macOS asks for access. If you say no, those folders are skipped and counted as unclassified.
Rake 首次读取"桌面"、"文稿"或"下载"时，macOS 会请求访问权限。如果拒绝，这些文件夹会被跳过，计为"未分类"。

## Build from source / 从源码构建

Needs macOS 13+ and the Swift toolchain from Xcode or the Command Line Tools.
需要 macOS 13+，以及 Xcode 或命令行工具里的 Swift 工具链。

```sh
scripts/build.sh   # builds build/Rake.app (arm64 + x86_64)
scripts/test.sh    # runs the tests
```

## Credits / 致谢

MIT License. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
MIT 许可证，见 [LICENSE](LICENSE) 和 [NOTICE](NOTICE)。

Music in the video:
视频音乐：

"Werq" Kevin MacLeod (incompetech.com)  
Licensed under Creative Commons: By Attribution 4.0 License  
http://creativecommons.org/licenses/by/4.0/
