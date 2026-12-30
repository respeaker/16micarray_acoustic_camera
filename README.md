# 16 Mic Array · Acoustic Camera

English · [简体中文](README.zh-CN.md)

V0.4 runs on **reCamera Pro**. Select a frequency band in your browser to locate the strongest sound source, read its frequency and level, and overlay the heatmap on live video. **Sound map** works without video.

![Sound map of a simulated 8 kHz source](docs/preview.png)

*Simulated 8 kHz source. The interface opens in English and remembers your choice of **EN** or **中文**.*

## Requirements

- **Camera** — reCamera Pro with Linux, USB host mode, ALSA `arecord`, Git, root SSH access and a writable `/userdata`. The service uses Python 3.11+, NumPy and aiohttp. See [requirements.txt](requirements.txt).
- **Array** — Seeed Studio 16 Mic Array (XU316) with separately installed XMOS v0.0.3 firmware, 96 kHz sampling and a 0–40 kHz digital passband. Connect one array via USB 2.0 High Speed with stable power. The 48 kHz firmware is incompatible.
- **Optional video** — The main stream uses go2rtc and a browser with HEVC support for up to 3840 × 2160. The 640 × 360 preview uses FFmpeg and the camera’s RTSP substream.

## Quick start

> [!IMPORTANT]
> Before first use, set the reCamera Pro USB OTG port to **Host mode** so the camera can detect the 16 Mic Array. See the [firmware guide](firmware/README.md) to check USB audio support and flash the kernel if needed.

**Use a trusted LAN only.** Anyone who can reach port 8093 can view live video and change shared settings. There is no login or transport encryption. Keep this port off the public internet.

### 1. Check the USB sound card

Log in to reCamera Pro via SSH and check that the sound card list includes `16 Mic Array(96K)`.

```sh
cat /proc/asound/cards
```

### 2. Clone the repository to `/userdata/acoustic-camera`

```sh
git clone https://github.com/respeaker/16micarray_acoustic_camera.git /userdata/acoustic-camera
```

### 3. Start the service on the camera

```sh
cd /userdata/acoustic-camera
python3 -c "import numpy, aiohttp"
command -v arecord
python3 app/main.py --host 0.0.0.0 --port 8093
```

If the import fails, install the missing packages before starting. Use `python3 -m pip install -r requirements.txt` if pip and compatible packages are available. Keep the SSH session open. Visit `http://<camera-ip>:8093/` on the same LAN, substituting the camera’s address. Press Ctrl+C in the terminal to stop.

## Locate a source

- **Sound map** — Start with 4–12 kHz. Rustle paper about 1.5 m in front of the array and move it sideways. The white circle marks the strongest direction. Drag the band limits within 0.5–40 kHz. For ultrasound, compare the [36–40 kHz spectrum](docs/band40.png) with the equipment on and off.
- **Imaging settings** — Set **Trigger threshold** just above the background level. **Contrast threshold** rejects peaks that barely exceed the map median. When enabling **Background suppression** or changing bands with it enabled, keep the target quiet for two seconds.
- **Overlay** — Mount the lens near the array center, facing the same way. Under **Alignment**, center a known source using the azimuth and elevation offsets. Check the edges and enable **Mirror sound map** if left and right are reversed.

## How it works

Each 100 ms block contains five 20 ms FFT windows. Wideband MUSIC compares the measured phase relationships across 16 microphones with predictions from the [array geometry](app/mic16/geometry.py) at an assumed distance of 1.5 m. The browser projects the resulting direction map onto the video.

The heatmap shows relative response. Delay-and-sum beamforming estimates the dominant frequency and band level at the peak. **dBFS** measures level relative to digital full scale. Sound pressure and ultrasonic sensitivity require calibration. Reflections can shift the peak.

## Troubleshooting

- **Capture stops** — Close other recording tools. Check `dmesg` for USB disconnects, then check the hub’s upstream cable and power.
- **Spectrum but no hotspot** — Check the band and both thresholds in **Sound map**. Wait for background learning to finish.
- **No video** — Select **Alignment → Video source → Preview**. Check the go2rtc `main` stream on port 1984 and FFmpeg access to `rtsp://127.0.0.1:5554/live/1` on the camera.

## License

This repository is licensed under the [MIT License](LICENSE).
