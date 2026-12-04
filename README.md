# min0ise · 零延迟实时人声降噪 VST3 · Zero-latency voice denoiser

[![Release](https://img.shields.io/github/v/release/Link2theWorld/min0ise)](https://github.com/Link2theWorld/min0ise/releases/latest)
[![Format](https://img.shields.io/badge/format-VST3-8a5cf6)](https://github.com/Link2theWorld/min0ise/releases/latest)
[![Latency](https://img.shields.io/badge/latency-0%20samples-b83a73)](#measurements--实测)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-2f6fb5)](#install--安装)

min0ise (written with a zero) is a free real-time AI voice denoiser VST3 for Windows x64 that adds **zero latency**: it reports 0 samples of delay to the host, so what you hear in your headphones and what your audience hears stay in sync. It runs fully on your own CPU, with no account, no network access and no telemetry. By Mint Ryu (Mintaria).

min0ise（名字里是数字 0）是一款免费的 Windows x64 实时 AI 人声降噪 VST3 插件，**零延迟**：向宿主上报的延迟是 0 个采样，耳返里听到的和观众听到的完全同步。全部在本机 CPU 上运行，不需要账号，不联网，不收集数据。作者 Mint Ryu（Mintaria）。

**[Download the latest release / 下载最新版](https://github.com/Link2theWorld/min0ise/releases/latest)**

![min0ise panel: input and output spectrum, per-band reduction, strength and maximum-reduction sliders](showcase/min0ise-panel.png)

## Key facts / 关键信息

| | |
|---|---|
| What it is / 是什么 | Real-time voice denoiser plug-in / 实时人声降噪插件 |
| Format / 格式 | VST3, Windows x64 |
| Latency / 延迟 | 0 samples reported to the host / 上报延迟 0 个采样 |
| Sample rates / 采样率 | 44.1 kHz and 48 kHz (other rates pass audio through untouched / 其他采样率原样直通) |
| Channels / 声道 | Mono and stereo / 单声道和立体声 |
| Controls / 控件 | Strength, Maximum reduction, host bypass / 强度、最多压低、宿主旁通 |
| Hosts tested / 已测宿主 | Melorb's VST3 host; other DAWs not yet tested / Melorb 的 VST3 宿主；其他宿主尚未测试 |
| CPU | About 5% of one core at 48 kHz on the development PC / 开发机上 48 kHz 约占一个核的 5% |
| Privacy / 隐私 | Local processing only, no network / 只在本机处理，不联网 |
| Price / 价格 | Free for non-commercial use, see [EULA](EULA.txt) / 非商业用途免费 |
| Sibling / 姊妹产品 | [minoise](https://github.com/Link2theWorld/minoise): stronger cleanup, about 38 ms latency / 压得更干净，约 38 ms 延迟 |

## Why zero latency matters / 为什么要零延迟

Most AI denoisers work on blocks of audio and delay the signal by 10 to 50 ms. That is fine for a recording, but when you monitor your own voice through the denoiser the delay is audible as an echo in your headphones, and singers and streamers end up monitoring the raw, noisy signal instead. min0ise filters the signal sample by sample with a filter that a small neural network steers, so the cleaned voice can go to your headphones and to the stream at the same time.

多数 AI 降噪按块处理，会让声音晚 10 到 50 ms。录音没关系，但耳返里听自己的声音时，这点延迟听起来就是回声，所以主播和唱歌的人往往只能听没降噪的原声。min0ise 逐个采样地过滤信号，滤波器由一个小神经网络控制，降噪后的声音可以同时送进耳返和直播。

## Measurements / 实测

Measured on the public VoiceBank+DEMAND test set (824 noisy utterances, 48 kHz), at the default strength. The comparison is against iZotope RX 10 Voice De-noise at its default settings, processed through the same harness; differences are paired per file, and every one listed has a 95% confidence interval that excludes zero. RX 11 was not tested.

在公开测试集 VoiceBank+DEMAND（824 条带噪语音，48 kHz）上、默认强度下测得。对比对象是 iZotope RX 10 Voice De-noise 的默认设置，用同一套评测流程处理；差值按文件配对，表中每一项的 95% 置信区间都不含 0。没有测 RX 11。

| Metric / 指标 | RX 10 Voice De-noise (default) | min0ise | Difference / 差值 |
|---|---|---|---|
| PESQ (wide band) | 2.349 | 2.380 | +0.031 |
| ESTOI (intelligibility / 可懂度) | 0.797 | 0.813 | +0.016 |
| DNSMOS OVRL (overall / 总体) | 2.831 | 2.932 | +0.102 |
| DNSMOS BAK (background / 背景) | 3.477 | 3.833 | +0.356 |
| DNSMOS SIG (speech quality / 语音保真度) | 3.345 | 3.289 | **−0.056 (min0ise is lower / min0ise 较低)** |
| SI-SDR improvement / 信噪比提升 | −0.87 dB | +3.46 dB | +4.34 dB |
| Noise-only attenuation / 纯噪声段衰减 | 3.0 dB | 15.1 dB | +12.1 dB |

Latency: reported latency 0 samples; an impulse through the plug-in peaks at the same sample. The filter is minimum-phase, so there is a small frequency-dependent phase shift: 95% of the time under 0.27 ms at 100 Hz.

延迟：上报延迟 0 个采样，脉冲通过插件后峰值落在同一个采样上。滤波器是最小相位的，所以有一点随频率变化的相移：100 Hz 处 95% 的时间小于 0.27 ms。

These are objective scores from one public data set. Nobody has run a formal listening test yet, and your microphone, room and noise will differ.

这些是一个公开数据集上的客观分数。还没有做过正式的听音测试，你的麦克风、房间和噪声都会不同。

## Install / 安装

Extract the whole ZIP, run `install.bat`, then rescan VST3 plug-ins in your host. To check a download without installing, run `install.bat --verify-only`.

先完整解压 ZIP，再运行 `install.bat`，然后在宿主里重新扫描 VST3 插件。运行 `install.bat --verify-only` 可以只校验下载内容、不安装。

ZIP 전체를 압축 해제하고 `install.bat`을 실행한 뒤 호스트에서 VST3 플러그인을 다시 스캔하세요.

The plug-in installs to `C:\Program Files\Common Files\VST3\min0ise.vst3`; `uninstall.bat` removes it. It needs no runtime installer. / 插件装到 `C:\Program Files\Common Files\VST3\min0ise.vst3`，`uninstall.bat` 可以卸载；不需要另装运行库。

## FAQ / 常见问题

**Does min0ise add latency? / min0ise 有延迟吗？**
No. It reports 0 samples to the host and adds none. / 没有。向宿主上报 0 个采样，实际也不增加延迟。

**How is it different from minoise? / 和 minoise 有什么区别？**
minoise removes more noise and needs about 38 ms; min0ise needs 0 ms and is meant for monitoring and live use. / minoise 压得更干净，需要约 38 ms；min0ise 是 0 ms，适合耳返和直播。

**Which sample rates work? / 支持哪些采样率？**
44.1 kHz and 48 kHz. At other rates the plug-in passes audio through and shows that it is not processing. / 44.1 kHz 和 48 kHz。其他采样率下插件原样直通，并在界面上标明没有在处理。

**Does it need a GPU or the internet? / 需要显卡或联网吗？**
No. It runs on the CPU (SSE2 minimum, AVX2 used when present) and never connects to the network. / 不需要。在 CPU 上运行（最低 SSE2，有 AVX2 时自动使用），从不联网。

**Is it better than iZotope RX? / 比 iZotope RX 好吗？**
On the test above it scores higher than RX 10 Voice De-noise (default) on PESQ, ESTOI, overall and background quality and removes more noise, and lower on the DNSMOS speech-quality score. RX 11 was not tested. / 在上面的测试里，它在 PESQ、可懂度、总体和背景分上高于 RX 10 Voice De-noise 默认档，压掉的噪声更多，但语音保真度一项较低。没有测 RX 11。

**Can I use it commercially? / 可以商用吗？**
Not under the free licence; see the EULA. Commercial licences need written permission. / 免费授权下不可以，见 EULA。商业授权需书面许可。

**Is the source available? / 开源吗？**
No. This repository hosts releases only. / 不开源。本仓库只放发布包。

## Also inside Melorb / 也内置在 Melorb 里

min0ise is the zero-latency noise-reduction engine of Melorb, the author's streaming mixer, where it runs on the microphone with the same 0 ms.

min0ise 也是作者的直播混音软件 Melorb 里的零延迟降噪引擎，同样是 0 ms。

## License / 许可

Free for personal, educational and academic research use. Commercial use is not permitted. See [EULA.txt](EULA.txt). "iZotope" and "RX" are trademarks of their owner and are used here only to describe the comparison.

个人、教学和学术研究等非商业用途免费，禁止商用，见 [EULA.txt](EULA.txt)。“iZotope”和“RX”是其所有者的商标，这里只用于说明对比对象。

This repository hosts releases only. · [Author / 作者 Mint Ryu](https://mintryu.com/)

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/min0ise/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/min0ise/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
