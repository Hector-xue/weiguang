[![Lumen](docs/brand/cover.webp)](https://wg.ivyea.com/?lang=en)

[简体中文](README.md) · English　 [Download Android APK](https://github.com/Hector-xue/weiguang/releases/download/v0.1.9/weiguang.apk) · [v0.1.9 release](https://github.com/Hector-xue/weiguang/releases/tag/v0.1.9) · [Website](https://wg.ivyea.com/?lang=en)

# Lumen 微光

**It’s raining. What in my library would suit a slower evening?** Lumen is an open-source listening companion for Android 8.0 and later. It selects tracks by mood and listening habits, then asks your usual music app to play them. It can also stream your own library directly. Basic selection works without an AI model. [MIT license](LICENSE).

<p align="center">
  <img src="docs/demo/chat.webp" width="39%" alt="The Moment tab suggests three tracks for a rainy day">
  <img src="docs/demo/library.webp" width="39%" alt="Library with playlists, history, a mood map and a journal">
</p>

*Android Compose screens rendered in Robolectric from the same app source as the release. The library, conversation and playback state use test fixtures. No personal music account was connected.*

## Start with a song

1. Install the APK and play a track in your usual music app. Grant notification access if you want Lumen to read track names, queues and playback state through Android media sessions and request controls such as pause or skip. This is a broad system permission. You can revoke it.
2. Open 曲库 (Library) to sync playlists. If Android prevents the player from waking up, start playback there first. Even if a playlist is unavailable, your listening history and the queue exposed by the player can help Lumen select songs.
3. Pick a mood in 此刻 (Moment) or type `下雨了` (“It’s raining”). Play the suggestions in order, start a continuous mood radio session or draw a path across the map of brightness and energy.
4. Revisit the journal or [weekly and monthly recaps](docs/demo/recap_month.webp). Recaps and the nightly pick are computed on your phone. Nightly picks are off by default and may need permission to post notifications. Home screen widgets show the current track or your recap.

## Where playback happens

**In another music app.** Sign in there and keep any required subscriptions. That app controls catalog access and audio quality. Lumen does not need to sign in on your behalf. A visible track title does not guarantee playlist access or direct playback requests.

- **NetEase Cloud Music** accepts requests by track ID. In device tests, the in-car browsing interface exposed only the first 12 tracks of private playlists. Public playlists may be completed by ID. The tested **Qishui Music** version exposed no playlist directory and rejected external track requests.
- **LX Music** uses `lxmusic://music/searchPlay`. For **QQ Music, KuGou, Kuwo and MusicFree**, Lumen tries available Android and player interfaces. The project notes report no playlist browsing interface for the documented QQ Music version. Beyond NetEase and Qishui, playlist and request behavior needs more device testing.
- If a request fails, automatic selection may switch to an installed NetEase player. With Qishui or another incompatible player explicitly selected, Lumen may only copy the title and open the app. Check 设置 → 自检 (Settings → Self-check) for your device.

**Inside Lumen.** Connect Navidrome (Subsonic), Jellyfin / Emby or WebDAV in Library for playback via Media3. Use trusted HTTPS endpoints. The respective authentication methods involve a token and salt, a login token or Basic authentication. Public Audius tracks and internet radio depend on provider availability.

## Optional features and permissions

- **Lyrics and artwork.** Lookups use NetEase public endpoints. Cross-app matches may include title, artist and duration. Follow synced lyrics, read translations or share a lyric card where permitted.
- **AI requests and lyric explanations.** Configure an OpenAI-compatible endpoint such as DeepSeek, Kimi, SiliconFlow or Ollama and choose a companion style. Chats are stored on your phone. Requests may include recent messages, candidate songs, preferences, the current track and lyric context.
- **Recognition and composition.** Humming recognition needs microphone access and sends about ten seconds of audio to your ACRCloud project. Composition sends a description to ElevenLabs or MiniMax and saves the result on the phone. These services require separate credentials and may charge fees or apply quotas.
- **Other permissions.** Audio-reactive particles use recording permission to read spectrum levels. The floating control needs overlay permission. Weather is off by default and shares approximate location with Open-Meteo when enabled.

## Develop and report issues

The [Kotlin and Compose source](android/app/src/main/java/com/ivyea/weiguang) separates core logic, services and UI. [probe](probe) tests player interfaces. [Design and device findings](docs/方案.md) · [Release notes](docs/releases) · [Android manifest](android/app/src/main/AndroidManifest.xml) · [Report compatibility](https://github.com/Hector-xue/weiguang/issues)

Use JDK 17, Gradle 8.10.2 and Android SDK 35. The repository does not include a Gradle wrapper. Build a debug APK from the repository root.

```bash
cd android
gradle :app:assembleDebug --no-daemon
```

The [app workflow](.github/workflows/android.yml) updates the development build when Android sources or that workflow change on main. Version tags build official releases. App and probe builds can trigger the [Pages download site](.github/workflows/pages.yml). [Screenshot tests](.github/workflows/shots.yml) use sample data. For compatibility reports, include your phone, Android and player versions and remove private playlists and account details.

[Ivyea](https://ivyea.com/?lang=en)　[Listening journals in Note](https://note.ivyea.com/?lang=en) · [Ivyea Translate](https://translate.ivyea.com/?lang=en) · [Listening practice with Sayday](https://sayday.ivyea.com/?lang=en)
