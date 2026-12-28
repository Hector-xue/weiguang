[![微光 Lumen](docs/brand/cover.webp)](https://wg.ivyea.com/)

简体中文 · [English](README_EN.md)　 [下载 Android APK](https://github.com/Hector-xue/weiguang/releases/download/v0.1.9/weiguang.apk) · [v0.1.9 发行说明](https://github.com/Hector-xue/weiguang/releases/tag/v0.1.9) · [官网](https://wg.ivyea.com/)

# 微光 Lumen

**下雨了，想从收藏里找几首慢一点的歌。** 微光是 Android 8.0 及以上的开源听歌伙伴。它能根据心情和听歌习惯选歌，交给常用的音乐应用播放，也可以直接播放你的自建曲库。基础选歌无需模型，代码采用 [MIT](LICENSE) 许可。

<p align="center">
  <img src="docs/demo/chat.webp" width="302" alt="此刻页输入下雨了，微光从示例曲库选出三首歌">
  <img src="docs/demo/library.webp" width="302" alt="曲库中的歌单、听过、星图和日记入口">
</p>

*正式版同源的 Android Compose 界面，用测试曲库在 Robolectric 中渲染。对话和播放状态为示例，未连接个人音乐账号。*

## 从一首正在播放的歌开始

1. 装好 APK，在你平常用的音乐应用里放一首歌。按需授予微光「通知使用权」，让它通过 Android 媒体会话读取曲名、队列和播放状态，尝试暂停、切歌等控制。这项系统权限范围较广，可以随时撤回。
2. 打开「曲库」同步歌单。某些手机不允许唤醒后台播放器，先打开原应用播放，再回到微光。即使读不到完整歌单，已听歌曲和播放器公开的队列也能成为选歌线索。
3. 在「此刻」选一个心情，或说「下雨了」。试试按顺序播放推荐，想一直听下去就开情绪电台。还可以在按明亮度与能量排列的星图上画一条路径。
4. 想找回上周常听的歌，翻翻听歌日记或[周月回顾](docs/demo/recap_month.webp)。回顾和「每晚一首」在手机里计算。后者默认关闭，开启后按需申请发通知权限。桌面小组件可显示正在播放的歌或听歌回顾。

## 谁在播放

**音乐应用播放。** 登录、订阅、可播曲目和音质由原应用决定。微光无需代登录这些应用。能读到正在播放的曲目，并不保证能同步歌单或点播指定歌曲。

- **网易云音乐**可按歌曲 ID 请求播放。项目真机记录里，车机接口只返回私密歌单前 12 首，公开歌单可尝试按 ID 补齐。**汽水音乐**在已测版本中不开放歌单目录，也不接受外部点歌。
- **洛雪**使用 `lxmusic://music/searchPlay`。**QQ 音乐、酷狗、酷我、MusicFree** 等尝试系统或播放器提供的通道。项目记录中的 QQ 音乐版本缺少歌单浏览接口。除了网易云和汽水，其余应用的点歌和歌单兼容性仍需更多实机验证。
- 点歌失败时，自动模式可改用已安装的网易云。指定汽水等无法直接点播的应用时，可能只会复制歌名并打开应用。到「设置 → 自检」核对实际可用的方式。

**微光直接播放。** 可以在「曲库」连接 Navidrome（Subsonic）、Jellyfin / Emby 或 WebDAV，使用内置 Media3 播放。请使用可信的 HTTPS 服务，连接分别涉及 token 与 salt、登录令牌或 Basic 认证。另有 Audius 公开曲目与网络电台，内容及可用性取决于服务方。

## 按需开启的功能

- **歌词和封面**会向网易云公开接口查询，跨应用匹配可能用到歌名、歌手和时长。可跟随滚动歌词、查看翻译，或分享歌词卡片。请留意内容授权。
- **AI 点歌、歌词讲解和伙伴风格**可使用自备的 OpenAI 兼容端点，如 DeepSeek、Kimi、硅基流动或 Ollama。对话记录存在设备，模型请求可能包含近期对话、候选歌曲、偏好、当前播放和歌词上下文。
- **识曲与创作**需要另配服务。哼唱识别会申请麦克风并把约 10 秒录音交给你的 ACRCloud 项目。作曲把描述发给 ElevenLabs 或 MiniMax，成品存到手机。外部服务可能收费或有额度限制。
- **其他权限**按功能授予。粒子随音乐跳动需要录音权限读取频谱，悬浮光球需要悬浮窗权限。「参考天气」默认关闭，开启后会向 Open-Meteo 提供粗略位置。

## 开发与反馈

[Kotlin 与 Compose 源码](android/app/src/main/java/com/ivyea/weiguang)按核心逻辑、服务和界面组织。[probe](probe) 用于核查播放器接口。[方案与网易云实测](docs/方案.md) · [版本记录](docs/releases) · [权限声明](android/app/src/main/AndroidManifest.xml) · [反馈兼容性](https://github.com/Hector-xue/weiguang/issues)

使用 JDK 17、Gradle 8.10.2 和 Android SDK 35。仓库不带 Gradle Wrapper，在根目录执行以下命令生成调试 APK。

```bash
cd android
gradle :app:assembleDebug --no-daemon
```

[应用工作流](.github/workflows/android.yml)在 main 的 Android 工程或对应工作流变化时更新开发版，版本标签用于正式构建。应用或探针构建可触发 [Pages 下载站](.github/workflows/pages.yml)更新。[界面截图测试](.github/workflows/shots.yml)使用示例数据。提交兼容性报告时请注明手机、Android 和播放器版本，隐藏账号与私人歌单。

[Ivyea 全系列](https://ivyea.com/)　[用 Note 写听歌日记](https://note.ivyea.com/) · [用 Translate 理解外语](https://translate.ivyea.com/) · [用日日说练听力](https://sayday.ivyea.com/)
