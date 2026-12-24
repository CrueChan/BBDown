[![img](https://img.shields.io/github/stars/CrueChan/BBDown?label=Stars)](https://github.com/CrueChan/BBDown)  [![img](https://img.shields.io/github/last-commit/CrueChan/BBDown?label=Last%20Commit)](https://github.com/CrueChan/BBDown)  [![img](https://img.shields.io/github/release/CrueChan/BBDown?label=Latest%20Release)](https://github.com/CrueChan/BBDown/releases)  [![img](https://img.shields.io/github/license/CrueChan/BBDown?label=License)](https://github.com/CrueChan/BBDown)  [![Build Latest](https://github.com/CrueChan/BBDown/actions/workflows/build_latest.yml/badge.svg)](https://github.com/CrueChan/BBDown/actions/workflows/build_latest.yml)

> This project is for personal learning, research, and non-commercial use only. Users are responsible for complying with applicable laws and regulations, especially copyright laws. The developers assume no liability for any copyright disputes or legal responsibilities arising from the use of this tool.

# BBDown
A command-line Bilibili downloader.

# Requirements
External tools are required for muxing:

* Standard videos: [ffmpeg](https://www.gyan.dev/ffmpeg/builds/) or [mp4box](https://gpac.wp.imt.fr/downloads/)
* Dolby Vision: ffmpeg 5.0+ or a recent version of mp4box

# Quick Start
This software is available as a [.NET Tool](https://www.nuget.org/packages/BBDown/).

If you have the .NET SDK installed locally, install it with:
```bash
dotnet tool install --global BBDown
```

To update BBDown:
```bash
dotnet tool update --global BBDown
```

# Downloads
Releases: https://github.com/CrueChan/BBDown/releases

Automated CI builds: https://github.com/CrueChan/BBDown/actions

# Usage
Supported command-line options:
```text
Description:
  BBDown is a free, convenient, and efficient Bilibili downloader/parser.

Usage:
  BBDown <url> [command] [options]

Arguments:
  <url>  Video URL or av|bv|BV|ep|ss

Options:
  -tv, --use-tv-api                              Use TV API parsing mode
  -app, --use-app-api                            Use APP API parsing mode
  -intl, --use-intl-api                          Use international (Southeast Asia) API parsing mode
  --use-mp4box                                   Use MP4Box for muxing
  -e, --encoding-priority <encoding-priority>    Video codec priority, comma-separated (e.g. "hevc,av1,avc")
  -q, --dfn-priority <dfn-priority>              Quality priority, comma-separated (e.g. "8K 超高清, 1080P 高码率, HDR 真彩, 杜比视界")
  -info, --only-show-info                        Parse and display info only without downloading
  --show-all                                     Show all episode/part titles
  -aria2, --use-aria2c                           Use aria2c to download (requires aria2c binary)
  -ia, --interactive                             Interactively select quality
  -hs, --hide-streams                            Hide list of available video/audio streams
  -mt, --multi-thread                            Use multi-threaded downloading (enabled by default)
  --video-only                                   Download video only
  --audio-only                                   Download audio only
  --danmaku-only                                 Download danmaku only
  --sub-only                                     Download subtitles only
  --cover-only                                   Download cover image only
  --debug                                        Enable debug logging
  --skip-mux                                     Skip muxing step
  --skip-subtitle                                Skip subtitle download
  --skip-cover                                   Skip cover download
  --force-http                                   Force HTTP instead of HTTPS for media streams (enabled by default)
  -dd, --download-danmaku                        Download danmaku
  --skip-ai                                      Skip AI-generated subtitles (enabled by default)
  --video-ascending                              Sort video streams ascending (smallest size first)
  --audio-ascending                              Sort audio streams ascending (smallest size first)
  --allow-pcdn                                   Do not replace PCDN domains (use only as a last resort)
  -F, --file-pattern <file-pattern>              Custom filename pattern for single-part videos:

                                                 <videoTitle>: Main video title
                                                 <pageNumber>: Part number
                                                 <pageNumberWithZero>: Zero-padded part number
                                                 <pageTitle>: Part title
                                                 <bvid>: Video BV ID
                                                 <aid>: Video aid
                                                 <cid>: Video cid
                                                 <dfn>: Video quality label
                                                 <res>: Video resolution
                                                 <fps>: Video frame rate
                                                 <videoCodecs>: Video codec
                                                 <videoBandwidth>: Video bitrate
                                                 <audioCodecs>: Audio codec
                                                 <audioBandwidth>: Audio bitrate
                                                 <ownerName>: Uploader name
                                                 <ownerMid>: Uploader mid
                                                 <publishDate>: Favorite/bangumi/collection publish date
                                                 <videoDate>: Video publish date
                                                 <apiType>: API type (TV/APP/INTL/WEB)

                                                 Default: <videoTitle>
  -M, --multi-file-pattern <multi-file-pattern>  Custom filename pattern for multi-part videos:

                                                 Default: <videoTitle>/[P<pageNumberWithZero>]<pageTitle>
  -p, --select-page <select-page>                Select part(s) or range (e.g. -p 8, -p 1,2, -p 3-5, -p ALL, -p LAST, -p 3,5,LATEST)
  --language <language>                          Audio language code for muxing (e.g. chi, jpn)
  -ua, --user-agent <user-agent>                 Custom User-Agent (defaults to a random User-Agent)
  -c, --cookie <cookie>                          Cookie string for Web API member content
  -token, --access-token <access-token>          access_token for TV/APP API member content
  --aria2c-args <aria2c-args>                    Extra args for aria2c (default includes "-x16 -s16 -j16 -k 5M")
  --work-dir <work-dir>                          Working directory for downloads
  --ffmpeg-path <ffmpeg-path>                    Path to ffmpeg executable
  --mp4box-path <mp4box-path>                    Path to mp4box executable
  --aria2c-path <aria2c-path>                    Path to aria2c executable
  --upos-host <upos-host>                        Custom UPOS CDN host
  --force-replace-host                           Force replace download server host (enabled by default)
  --save-archives-to-file                        Record downloaded videos locally to skip duplicates later
  --delay-per-page <delay-per-page>              Delay in seconds between parts in a collection (default: 0)
  --host <host>                                  BiliPlus host (requires access_token; no cookie needed)
  --ep-host <ep-host>                            BiliPlus EP host (for proxying api.bilibili.com/pgc/view/web/season)
  --tv-host <tv-host>                            Custom TV API host (for proxying api.snm0516.aisee.tv)
  --area <area>                                  (hk|tw|th) Required when using BiliPlus
  --config-file <config-file>                    Path to config file (default: BBDown.config)
  --version                                      Show version information
  -?, -h, --help                                 Show help and usage information


Commands:
  login    Scan QR code with the Bilibili app to log in to your Web account
  logintv  Scan QR code with the Bilibili app to log in to your TV account
  serve    Run in API server mode
```

# Features
- [x] Bangumi downloads (Web | TV | App)
- [x] Course downloads (Web)
- [x] Regular video downloads (Web | TV | App)
- [x] Collection / series / favorites / user space parsing
- [x] Automatic multi-part downloads
- [x] Select specific part(s) to download
- [x] Select specific quality to download
- [x] Download external subtitles and convert to SRT
- [x] Auto-mux video + audio + subtitles + **chapters** `(via ffmpeg or mp4box)`
- [x] Download video / audio / subtitles separately
- [x] QR code login
- [x] Multi-threaded downloads
- [x] aria2c integration
- [x] AVC / HEVC / AV1 codecs
- [x] **8K / HDR / Dolby Vision / Dolby Atmos support**
- [x] Custom output filename patterns

# TODO
- [ ] Auto-refresh cookies
- [ ] More customization options

# Guides

<details>
<summary>Configuration File</summary>

---

Starting from `1.4.9`, BBDown supports reading a local configuration file to simplify command-line usage.

If `--config-file` is not specified, BBDown reads `BBDown.config` from the same directory as the executable.

Example config file:
```config
# BBDown configuration file
# Lines starting with # are ignored
# Remaining non-empty lines are read sequentially; option values should appear on the next line

# Custom output filename pattern
--file-pattern
<videoTitle>[<dfn>]

--multi-file-pattern
<videoTitle>/[P<pageNumberWithZero>]<pageTitle>[<dfn>]

# Wait 2 seconds between parts when downloading multi-part videos
--delay-per-page
2

# Enable danmaku download
--download-danmaku
```

</details>

<details>
<summary>Custom Output Filename Pattern</summary>

---

Starting from `1.4.9`, BBDown supports customizing output filenames during muxing.

| Placeholder | Description |
| ---- | ---- |
| `<videoTitle>` | Main video title |
| `<pageNumber>` | Part number |
| `<pageNumberWithZero>` | Zero-padded part number |
| `<pageTitle>` | Part title |
| `<bvid>` | Video BV ID |
| `<aid>` | Video aid |
| `<cid>` | Video cid |
| `<dfn>` | Video quality label |
| `<res>` | Video resolution |
| `<fps>` | Video frame rate |
| `<videoCodecs>` | Video codec |
| `<videoBandwidth>` | Video bitrate |
| `<audioCodecs>` | Audio codec |
| `<audioBandwidth>` | Audio bitrate |
| `<ownerName>` | Uploader name (empty for bangumi) |
| `<ownerMid>` | Uploader mid (empty for bangumi) |
| `<publishDate>` | Publish date (`yyyy-MM-dd_HH-mm-ss`) |
| `<apiType>` | API type (`TV`/`APP`/`INTL`/`WEB`) |

</details>

<details>
<summary>Web / TV Authentication</summary>

---

Scan a QR code to log in to your Web account:
```bash
BBDown login
```

Scan a QR code to log in to your TV account:
```bash
BBDown logintv
```

Manually pass a Web cookie:
```bash
BBDown -c "SESSDATA=******" "https://www.bilibili.com/video/BV1qt4y1X7TW"
```

Manually pass a TV access token:
```bash
BBDown -tv -token "******" "https://www.bilibili.com/video/BV1qt4y1X7TW"
```

</details>

<details>
<summary>APP Authentication</summary>

---

You can reuse the `access_token` obtained from TV login for the APP API by copying `BBDownTV.data` to `BBDownApp.data`.

Alternatively, extract the `authorization` header value (`identify_v1 <token>`) from a packet capture and pass it via `-token` or save it to `BBDownApp.data`:

```bash
BBDown -app -token "******" "https://www.bilibili.com/video/BV1qt4y1X7TW"
```

</details>

<details>
<summary>Common Commands</summary>

---

Download a regular video:
```bash
BBDown "https://www.bilibili.com/video/BV1qt4y1X7TW"
```

Download using the TV API (usually watermark-free for popular creators):
```bash
BBDown -tv "https://www.bilibili.com/video/BV1qt4y1X7TW"
```

Show all part titles when there are many parts:
```bash
BBDown --show-all "https://www.bilibili.com/video/BV1At41167aj"
```

Select specific parts:
* Single part: `10`
```bash
BBDown "https://www.bilibili.com/video/BV1At41167aj?p=10"
BBDown -p 10 "https://www.bilibili.com/video/BV1At41167aj"
```
* Multiple parts: `1,2,10`
```bash
BBDown -p 1,2,10 "https://www.bilibili.com/video/BV1At41167aj"
```
* Part range: `1-10`
```bash
BBDown -p 1-10 "https://www.bilibili.com/video/BV1At41167aj"
```

Download an entire bangumi series:
```bash
BBDown -p ALL "https://www.bilibili.com/bangumi/play/ss33073"
```

</details>

<details>
<summary>API Server</summary>

Start the server with a custom listen address and port:

```shell
BBDown serve -l http://0.0.0.0:12450
```

HTTPS is not built in; use a reverse proxy such as nginx if needed.

For API details, see [json-api-doc.md](./json-api-doc.md).
</details>

# Demo
![1](https://user-images.githubusercontent.com/20772925/88686407-a2001480-d129-11ea-8aac-97a0c71af115.gif)

Output MP4 file after download completes:

![2](https://user-images.githubusercontent.com/20772925/88478901-5e1cdc00-cf7e-11ea-97c1-154b9226564e.png)

# Acknowledgements

* https://github.com/codebude/QRCoder
* https://github.com/icsharpcode/SharpZipLib
* https://github.com/protocolbuffers/protobuf
* https://github.com/grpc/grpc
* https://github.com/dotnet/command-line-api
* https://github.com/SocialSisterYi/bilibili-API-collect
* https://github.com/SeeFlowerX/bilibili-grpc-api
* https://github.com/FFmpeg/FFmpeg
* https://github.com/gpac/gpac
* https://github.com/aria2/aria2
