# T工具箱 · TToolbox

一个 Windows 桌面小工具，顺手把「下视频、搜梗图、识别歌词、追热榜」放进一个界面里。
另有一个安卓端（B 站热榜 + 梗图入口），40 KB。

当前版本：**v1.0（2026 年版）**，对外只发这一个号。

## 下载

| 平台 | 文件 | 大小 |
| --- | --- | --- |
| Windows 10/11 x64 | `TToolbox-1.0-win64.zip` | 169 MB（解压 230 MB） |
| Android 7.0+ | `TToolbox-1.0.apk` | 29 KB |

Windows 版免安装：解压到非系统盘，双击 `T工具箱.exe`；卸载双击 `卸载 T工具箱.exe`。

校验（SHA256）：

```
d470abd20348373d112ea38d7b15cc3fad1e76f43369f452e8a046dfa1a2f539  TToolbox-1.0-win64.zip
c3608faa5d27fa7b0db3d38e4b39b184ed990261f4ddd11e842453e239424126  TToolbox-1.0.apk
```

## 功能

- **视频下载**：B站 / 抖音链接，1080P / 720P / 480P / 最佳，也可只取音频，走 yt-dlp + ffmpeg
- **梗图搜索**：必应图片搜索只收透明底 PNG
- **歌词识别**：本地 whisper.cpp，把歌里的人声听写成带时间戳的 `.lrc`，全程离线
- **文档速查**：扫本机 Word / Excel / PPT / WPS，点一行在资源管理器定位
- **热榜**：B站排行、B站热搜、抖音热榜
- **毛玻璃外观**：抓屏缩小放大 + 玻璃着色，背景放视频也跟着动
- **安卓端**：B站全站排行 50 条、梗图热词入口、官网跳转

## 技术

- Windows 端：C++20 + Win32 + GDI+ 自绘，单文件 exe 1.6 MB，不依赖 Python / 运行时
- 安卓端：Java 单 Activity，手工 aapt2 + javac + d8 + apksigner 构建，不用 Gradle
- 歌词：whisper.cpp + ggml-base 模型（141 MB，随包分发）

## 构建

Windows（msys64 mingw64）：

```
windres.exe -I src -i src\app.rc -o build\app_res.o
g++.exe -std=c++20 -O2 -municode -mwindows src\main.cpp build\app_res.o -o build\native.exe ^
  -lgdiplus -ldwmapi -lwinhttp -lshell32 -lole32 -loleaut32 -luuid -lcomctl32 ^
  -lgdi32 -luser32 -lcomdlg32 -lmsimg32 -ladvapi32 -static -s
```

安卓（需 Android SDK build-tools 34 + JDK 21）：

```
powershell -File android\build.ps1
```

注意：build-tools 自带的 d8 8.2.2 处理 javac 21 生成的 `MethodParameters` 会 NPE，
需要换成 r8 8.3.37 的 jar 跑 `com.android.tools.r8.D8`（脚本里已处理）。

## 说明

仅供个人学习与备份使用，请遵守各平台的服务条款与著作权规定。
