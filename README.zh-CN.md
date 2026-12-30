# 16 Mic Array · 声学相机

[English](README.md) · 简体中文

V0.4 运行在 **reCamera Pro** 上。在浏览器中选择频段，即可定位最强声源、读取热点主频和电平，并将热力图叠加到实时视频上。没有视频时，也可以单独查看**声场分布**。

![模拟 8 kHz 声源的声场分布](docs/preview-zh-CN.png)

*上图使用模拟的 8 kHz 声源。界面首次打开默认显示英文，点击顶部的 **中文** 或 **EN** 即可切换，浏览器会记住选择。*

## 运行条件

- **相机** — reCamera Pro，运行 Linux，支持 USB Host、ALSA `arecord`、Git 和 root SSH 登录，`/userdata` 可写。程序依赖 Python 3.11+、NumPy 和 aiohttp，版本见 [requirements.txt](requirements.txt)。
- **阵列** — Seeed Studio 16 Mic Array（XU316），需另行烧录 96 kHz 版 XMOS v0.0.3 固件，数字通带为 0–40 kHz。通过 USB 2.0 High Speed 连接一块阵列并保证供电稳定。此版本不支持 48 kHz 固件。
- **视频（可选）** — 主码流需要 go2rtc 和支持 HEVC 的浏览器，最高支持 3840 × 2160。640 × 360 兼容预览使用 FFmpeg 和相机的 RTSP 子码流。

## 快速开始

> [!IMPORTANT]
> 首次使用前，请将 reCamera Pro 的 USB OTG 端口设为 **Host 模式**，让相机能够识别 16 Mic Array。请参考[固件指南（英文）](firmware/README.md)检查 USB 音频支持，必要时按指南烧录内核。

**仅在可信局域网内使用。** 网页无需登录，传输未加密。任何能访问 8093 端口的人都能观看实时画面并修改共享设置，请勿将该端口暴露到公网。

### 1. 查看 USB 声卡

通过 SSH 登录 reCamera Pro，确认声卡列表中有 `16 Mic Array(96K)`。

```sh
cat /proc/asound/cards
```

### 2. 将仓库克隆到 `/userdata/acoustic-camera`

```sh
git clone https://github.com/respeaker/16micarray_acoustic_camera.git /userdata/acoustic-camera
```

### 3. 在相机上启动服务

```sh
cd /userdata/acoustic-camera
python3 -c "import numpy, aiohttp"
command -v arecord
python3 app/main.py --host 0.0.0.0 --port 8093
```

若导入失败，请先补齐依赖再启动。相机有 pip 且能获取兼容安装包时，可运行 `python3 -m pip install -r requirements.txt`。保持 SSH 会话开启，在同一局域网的浏览器中访问 `http://<相机IP>:8093/`，将占位符替换为实际地址。在终端按 Ctrl+C 停止服务。

## 定位声源

- **声场分布** — 保留默认的 4–12 kHz，在阵列正前方约 1.5 m 处揉动纸张并左右移动，白圈标记最强声源方向。拖动滑块可在 0.5–40 kHz 内调整频段。排查超声噪声时，可对比设备启停前后的 [36–40 kHz 频谱](docs/band40-zh-CN.png)。
- **成像设置** — 将**触发阈值**调到略高于背景电平的位置。**对比度门限**可过滤仅略高于声场中位值的弱峰。开启**背景降噪**或在开启后切换频段时，让目标声源安静约 2 秒。
- **声像融合** — 镜头尽量靠近阵列中心，两者朝向一致。在**画面对齐**中调整方位角和仰角偏移，让画面中心的已知声源与热点重合，再检查两侧。若左右相反，开启**水平镜像声场**。

## 成像原理

程序将每 100 ms 的音频分为 5 个 20 ms 的窗口，分别做快速傅里叶变换（FFT）。宽带 MUSIC 算法根据[阵列坐标](app/mic16/geometry.py)和假定的 1.5 m 声源距离，预测各方向的麦克风相位差，与 16 路实测信号匹配。浏览器将生成的方向热力图投影到视频画面上。

热力图显示相对响应。程序沿最强热点方向做延时求和波束形成，估算主频和频段电平。**dBFS** 表示相对于数字满量程的电平。测量实际声压和超声灵敏度需要校准，环境反射也可能让热点偏移。

## 常见问题

- **采集中断** — 关闭其他录音程序。用 `dmesg` 查看 USB 掉线记录，检查 Hub 上行线和供电。
- **有频谱但没有热点** — 在**声场分布**中检查频段和两项门限，等待背景学习结束。
- **没有视频** — 选择**画面对齐 → 视频源 → 兼容预览**。检查相机上 go2rtc 的 1984 端口和 `main` 码流，并确认 FFmpeg 能读取 `rtsp://127.0.0.1:5554/live/1`。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
