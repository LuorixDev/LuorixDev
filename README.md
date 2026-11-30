# 你好，我是洛元 👋

2017 年，我开始折腾 Minecraft 服务器。后来为了让家里的服务跑得更稳，我把二十多个服务迁进了 Proxmox，也一路学起了 Linux、容器和家庭网络。现在我还喜欢给自己常用的设备写软件，小到 ESP32 上的一页中文漫画，大到 Linux 桌面上的视频播放和音频管理。

我把这些项目的实现过程和踩过的坑写在[洛元（砂纸）的小屋](https://blog.dimeta.top/)。

## 可以从这几个项目逛起

| 项目 | 我用它解决什么问题 |
| --- | --- |
| [NovelComicReader](https://github.com/LuorixDev/NovelComicReader) | 在 ESP32 的 2.8 英寸触摸屏上看小说和漫画。我给中文字库做了索引，配合 SD 卡缓存，让常用字的渲染速度达到约 200 字/秒。 |
| [kde-electron-audio-renamer](https://github.com/LuorixDev/kde-electron-audio-renamer) | 在 KDE 音量面板里分清哪个 Electron 应用正在发声，用 PipeWire 规则修正 Chromium 音频流的名称。 |
| [WebChatroom](https://github.com/LuorixDev/WebChatroom) | 给博客加一个可以拖动的聊天室。访客能翻看历史消息、按楼层回复，新消息还能通过邮件提醒我。 |
| [AMLL-YesPlayMusic-Sync](https://github.com/LuorixDev/AMLL-YesPlayMusic-Sync) | 把 YesPlayMusic 的播放进度同步给 AMLL 逐字歌词。切歌、暂停和连接中断后恢复，都要让歌词跟得上音乐。 |

## 一次难忘的黑客松

在 **AdventureX 2026**，我们四个人用三天做出了 **哔哩学堂**。我们想解决的是用视频自学时常遇到的两个问题：该看哪一期，点开之前又该先学什么？这个项目拿到了 Bilibili 赛道一等奖和度小满赛道二等奖。

## 博客选读

- [把 SVP 接回 bilibili-linux：共享内存补帧与切换恢复](https://blog.dimeta.top/archives/bilibili-linux-svp-frame-interpolation)
- [在 KDE 里区分多个 Electron 应用的音频流](https://blog.dimeta.top/archives/kde-xia-qu-fen-duo-ge-electron-yin-pin-liu-yong-pipewire-gui-ze-xiu-zheng-chromium-yuan-shu-ju)
- [在 Arch Linux 上用 Sunshine 串流登录界面，处理多屏触控](https://blog.dimeta.top/archives/arch-linux-sunshine-sddm-x11-multidisplay-touch)
