# T工具箱 · TToolbox

一个 Windows 桌面小工具，顺手把「下视频、搜梗图、识别歌词、追热榜」放进一个界面里。
另有一个安卓端（B 站热榜 + 梗图入口），40 KB。

当前版本：**v1.5（2026 稳定版）**，这版加了编码转换页：文字 / 文件在 UTF-8、GBK、GB18030 之间按字节互转，乱码能救，解不开的字节原样保留、个别字编码不下兜底留着不再变问号、也不整段清空；随机抓取不再老重复；更新检查拆成 GitHub / Gitee 双渠道各查各的；安卓端仍为 v1.0。

## 下载

| 平台 | 文件 | 大小 |
| --- | --- | --- |
| Windows 10/11 x64 完整版 | `TToolbox-1.5-setup.exe` | 161.6 MB（含 141 MB 歌词模型，安装后约 230 MB） |
| Windows 10/11 x64 轻量版 | `TToolbox-1.5-lite-setup.exe` | 38.8 MB（不含歌词模型） |
| Android 7.0+ | `TToolbox-1.0.apk` | 29 KB |

Windows 版：双击 `TToolbox-1.5-setup.exe` 装好，桌面/开始菜单自动建快捷方式；安装时可自选目录，默认挑第一个非系统盘（如 D 盘），不想装 C 盘就在目录页改到别处；卸载走「设置 → 应用」里的卸载项。

校验（SHA256）：

```
2B955CABE009D73A3608587427DC44763825DD322B8F94C700CD468E1799BE8B  TToolbox-1.5-setup.exe
C8A8A8A58A8757747764EAF66DC8D1295E8C3D5DBBEE9845F22D0F418062C28F  TToolbox-1.5-lite-setup.exe
7da6c46bddf857ed5170e8cf103d38d6cbecffecd940598e7b16f0dca9922f9b  TToolbox-1.0.apk
```

## 功能

- **视频 / 音频下载**：B站 / 抖音链接，1080P / 720P / 480P / 最佳，可勾「仅音频」只取 mp3，走 yt-dlp + ffmpeg；转出音频的作者 / 歌手署名可在设置里自定义（留空用本机用户名）；任务行 × 是移除（正在下的当轮撤掉，下完的连文件一起删），清空只清日志不动任务
- **编码转换**：文字 / 文件在 UTF-8 / GBK / GB18030 之间按真实字节互转，乱码可救，单字也能转，结果左对齐自动换行；解不开的字节原样保留，个别字编码不下兜底留着、不再整段清空，也不替换成问号，缺字另存到 ANSI 时会拦下提示改存 UTF-8
- **在线更新**：设置页「关于」里 GitHub、Gitee 两行各带独立按钮，点哪行查哪个渠道；启动 6 秒后静默查一次 GitHub，发现新版自动下载，下好点「立即更新」覆盖安装
- **搜索页（v1.1 重做）**：左半边关键词搜 B站 / 抖音，可按时长和排除词再筛；右半边从热门分区随机抓取 N 条，两边都能一键加入下载队列
- **歌词识别**：本地 whisper.cpp，把歌里的人声听写成带时间戳的 `.lrc`，全程离线
- **文档速查**：扫本机 Word / Excel / PPT / WPS，点一行在资源管理器定位
- **热榜**：B站排行、B站热搜、抖音热榜
- **毛玻璃外观**：抓屏缩小放大 + 玻璃着色，背景放视频也跟着动
- **安卓端**：B站全站排行 50 条、梗图热词入口、官网跳转

## 技术

- Windows 端：C++20 + Win32 + GDI+ 自绘，单文件 exe 1.8 MB，不依赖 Python / 运行时
- 安卓端：Java 单 Activity，手工 aapt2 + javac + d8 + apksigner 构建，不用 Gradle
- 歌词：whisper.cpp + ggml-base 模型（141 MB，完整版随包分发；轻量版用时再下）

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
