# 台词截帧 · Subtitle Frame Picker

看番时不用停下来截图：看完以后把视频拖进来，每句台词自动取一帧，在网格里挑想留的，一键导出。

在线使用：<https://happywalkers.github.io/subtitle-frame-picker/>

全程在浏览器里处理，视频和字幕不会上传到任何地方。

## 怎么用

1. 把视频和字幕拖进页面，或者直接拖整个文件夹，会按集数（比如 `[14]`）自动给视频配字幕。
2. 时间轴有两种来源：
   - **字幕文件**：ASS / SSA / SRT / VTT。ASS 会按样式分组，默认只保留对白，把 OP / ED 的卡拉 OK 特效排除掉。
   - **语音识别**：没有字幕文件时（比如字幕直接压在画面里），用 Whisper 从音轨切出每句话的时间段。
3. 在网格里点选（或者用方向键加空格），按 Enter 可以逐帧微调某一句。
4. 导出成 PNG 或 JPG，打包成一个 zip。选中的帧会提前在后台准备好，所以导出基本是马上完成的。

## 快捷键

| 按键 | 作用 |
| --- | --- |
| ← → ↑ ↓ | 移动 |
| 空格 | 选中 / 取消 |
| Shift + 点击 | 连选 |
| Enter | 微调这一句 |
| `/` | 搜索 |
| E | 导出 |
| `,` `.` | 微调时逐帧 |
| `[` `]` | 微调时上一句 / 下一句 |

## 语音识别

- 模型用的是 [transformers.js](https://github.com/huggingface/transformers.js) 加载的 Whisper，第一次使用会从 Hugging Face 下载模型，之后缓存在浏览器里。
- 浏览器支持 WebGPU 时用显卡跑，可以选 `whisper-large-v3-turbo`；不支持时用 CPU（WASM），建议选 `whisper-base`。
- 音轨直接从 MP4 里读出来，不会把整个视频读进内存；其他格式会退回到整个文件解码。
- 一段超过 7.5 秒、或者带 ♪ 的片段会归到“音乐”组，默认不显示，通常是 OP / ED 的歌词。

## 支持的格式

- 视频：浏览器能播放的格式都行，比如 H.264 / VP9 / AV1 的 MP4、WebM。HEVC 10bit 能不能放取决于浏览器和显卡。
- 字幕：ASS / SSA / SRT / VTT。`.mks` 需要先用 mkvextract 提取成 `.ass`。

## 开发

整个工具就是一个 `index.html`，没有构建步骤。本地直接用任意静态服务器打开即可，比如：

```bash
python3 -m http.server 8000
```
