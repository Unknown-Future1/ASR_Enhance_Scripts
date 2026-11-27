# 🧩 ASR_Enhance_Scripts — AstrBot ASR 增强插件组件包

本仓库是 AstrBot 插件 **`astrbot_plugin_asr_enhance`**（语音增强识别）的**本地模型组件包**。

插件本体很小（约 0.7 MB），不包含大模型；所有模型文件都放在这个组件包里，
下载解压后把「模型包目录」指过来即可使用。

- 插件仓库：[`Unknown-Future1/astrbot_plugin_asr_enhance`](https://github.com/Unknown-Future1/astrbot_plugin_asr_enhance)
- 下载方式：见本仓库 **Releases** 中的 `ASR_Enhance_Scripts.zip`（约 371 MB）

> 本仓库的 Git 历史里**不包含**模型二进制（单文件超过 GitHub 100 MB 限制），
> 模型统一放在 Release 附件里。

---

## 📦 组件说明

| 目录 / 文件 | 体积 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `sensevoice/` | 228 MB | **SenseVoice-Small 语音识别模型**（int8 ONNX + `tokens.txt`），负责把语音转成文字，支持中/英/日/韩/粤 | ✅ 必需 |
| `yamnet/` | 15.4 MB | **YAMNet 声音事件模型**（`yamnet.onnx` + 类别表），识别笑声、掌声、咳嗽、警报等事件并给时间戳 | ✅ 必需（事件标注功能） |
| `uvr/` | 63.7 MB | **UVR-MDX 人声分离模型**（`UVR-MDX-NET-Voc_FT.onnx`），人声与 BGM 混合时先分离再识别 | ✅ 必需（分离功能） |
| `ffmpeg.exe` | 61.5 MB | **音频解码**，把 QQ 语音（amr/mp3/m4a…）转成 16k 单声道 wav | ✅ 必需 |
| `pymss/` | 1.8 MB | 可选的分离后端代码（BS-Roformer 等），**当前插件不使用**，需要 PyTorch/GPU 才能跑，留作后续扩展 | ⬜ 可选 |

### 插件怎么用这些组件

1. **VAD**（人声检测）：插件自带 `silero_vad.onnx`（随插件包，不在本仓库）
2. **解码**：`ffmpeg.exe` → 16k wav
3. **分析**：`yamnet/` 判断音乐/语音占比、提取事件时间线
4. **判型**：混合音频 → `uvr/` 分离人声
5. **识别**：`sensevoice/` 输出文字 + 质量分

---

## 🚀 安装

1. 到本仓库 **Releases** 下载 `ASR_Enhance_Scripts.zip`
2. 解压到任意目录，例如：

   ```
   D:\ASR_Enhance_Scripts\
   ├─ sensevoice\
   ├─ yamnet\
   ├─ uvr\
   ├─ ffmpeg.exe
   └─ pymss\        （可选，可以删）
   ```

3. 打开 AstrBot → 插件配置 → **ASR Enhance 语音增强识别** → 「本地模型包目录」填这个路径
4. 保存并重启 AstrBot

插件会自动在目录内寻找各组件，目录层级不需要完全一致（例如 `ffmpeg.exe`
放在根目录、`ffmpeg\` 或 `ffmpeg\bin\` 下都能识别）。

---

## ✅ 校验

| 检查项 | 期望 |
| --- | --- |
| `sensevoice\model.int8.onnx` | ≈ 228 MB，存在 |
| `sensevoice\tokens.txt` | ≈ 0.3 MB，存在 |
| `yamnet\yamnet.onnx` | ≈ 15.4 MB，存在 |
| `uvr\UVR-MDX-NET-Voc_FT.onnx` | ≈ 63.7 MB，存在 |
| `ffmpeg.exe` | ≈ 61.5 MB，`ffmpeg.exe -version` 能输出 |

启动日志出现下面这行就算成功：

```
[ASR+] STT provider 就绪 | SenseVoice=…\sensevoice | 分离=UVR | YAMNet=True | ffmpeg=…
```

---

## 📄 模型来源与许可

本仓库只是**打包分发**，模型版权归各自作者所有，使用前请阅读对应仓库的许可：

| 组件 | 来源 | 说明 |
| --- | --- | --- |
| SenseVoice | [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice) | 官方发布包 `sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17` |
| YAMNet | [tensorflow/models](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet) | AudioSet 预训练模型（Apache-2.0） |
| UVR-MDX | [Anjok07/ultimatevocalremovergui](https://github.com/Anjok07/ultimatevocalremovergui) | UVR-MDX-NET Voc_FT |
| ffmpeg | [FFmpeg](https://ffmpeg.org/) | LGPL/GPL，按构建方式而定 |
| pymss | [pymss 项目](https://github.com/pymss-project/pymss) 相关代码 | 仅供研究，未启用 |

> 商业使用请自行确认各模型许可；本仓库不提供任何授权担保。
