# 日文 ASMR 转中文贴耳配音

把日文催眠/ASMR 音频转成中文版：分离效果音与人声、逐句转录翻译、中文声线分段配音、贴耳双耳处理、与效果音整合。2026-12-25 实测跑通第三轨 17:08。

## 流程（每步自查，不合格不冒充）

1. **分离**：Demucs htdemucs_ft `--two-stems vocals`。本地装不上大依赖时去 Kaggle GPU 跑，下载 vocals.wav / no_vocals.wav。检查：两轨时长一致、效果音保留、记录人声泄漏位置。
2. **转录**：faster-whisper large-v3，language=ja，词级时间戳，**vad_filter=False**（VAD 会丢轻声耳语，实测只剩 41 秒）。删除静音幻听段，标记可疑段（no_speech_prob>0.6 或 avg_logprob<-1）。
3. **翻译改写**：逐句翻译，琢磨语气；听不清/可疑处按上下文理解改写，不逐字硬译。省略号/喘息段不配人声，喘息保留在效果音轨。
4. **分段配音**：Fish Audio 甜妹声线 `[soft] [gentle]`，脚本 `~/workspace/fish-tts/say.py`，不要喘息声。合并相邻短句成段（139 段合并 46 段实测）。
5. **对齐**：每段放原时间戳起点 +0.3s，语速放慢约 0.85 倍贴原节奏；全部落在原窗口内、无溢出，段后留呼吸空隙（最小 0.2s）。日中字数不同，靠语速和空隙调整，保证自然。
6. **贴耳**：auto-asmr `asmr_binaural.py`（github.com/nasuiyile/auto-asmr，KU100 双耳），整轨人声处理。
7. **整合**：效果音轨音量约 0.55（保留效果、压人声泄漏），限幅 + loudnorm -16 LUFS，峰值约 -1.6dB。

## 自查清单

- 混音后抽段转录核对人声起点与原时间戳吻合（曾发现 amix 裁掉开头静默导致整体提前 20 秒，要加静默底轨锁定时间轴）。
- 成品时长与原轨一致（±0.1s）。
- 效果音未损坏、泄漏如实说明。
- 台本只作内部工作文件，不整份外发。

## 依赖

faster-whisper、Demucs（或 Kaggle GPU）、Fish Audio API、auto-asmr、ffmpeg。
