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

## 完整生成音频流程（从下载到成品）

1. **获取源音频**：asmr.one 等站点下载 mp3，核验时长/采样率/声道。先问用户用哪轨、从哪开始。
2. **试听样本**：先截 60 秒转录验证，再出 20 秒中文贴耳试听给用户确认效果，再做全长。
3. **工具准备**：faster-whisper（venv，av==12.3.0 兼容）、auto-asmr 克隆、Fish Audio 脚本。本地大模型装不上就上 Kaggle GPU。
4. **分离→转录→翻译→配音→对齐→贴耳→整合**：见上文流程，每步自查。
5. **交付**：成品 MP3 时长与原轨一致，说明泄漏/改写等如实情况。
6. **留档**：skill 更新后同步 GitHub 仓库 cafff157/asmr-zh-dub。

## 准备工作：工具与算力申请

### Fish Audio 语音（中文配音）
- 注册：fish.audio，邮箱注册，不绑卡、不充值、不订阅。
- API Key：在控制台创建 Scoped Key（含 TTS 权限），只存本地密钥文件 `~/.secrets/fish-audio-api-key`（权限 600），绝不进聊天/文件/仓库。
- 模型：`s3-pro-free`，零余额可调用，不要凭零余额判不可用。请求头带 `model: s3-pro-free`（不放请求体），POST `https://api.fish.audio/v1/tts`。
- 声线：选中文女声，记下 reference_id；脚本 `say.py "文本" 输出.mp3`，校验状态码/大小/时长，失败串行重试一次。

### 免费算力（分离/转录大模型）
- **Kaggle**（首选）：谷歌账号注册，手机+身份验证后解锁，每周 GPU 30 小时双 T4。笔记本内跑 Demucs/Whisper large-v3，输出下载传回，不开隧道。
- **Colab**：谷歌账号，免费 T4 约 15GB，单次最长 12 小时。
- **魔搭 ModelScope**：绑已实名阿里云账号，免费 GPU 36 小时（A10 24GB，单次最长 4 小时），Notebook 内运行、不远程调用；另有官方推理 API（Access Token 只存密钥文件）。
- 规矩：不绑卡；注册/实名/验证码本人完成；额度用完及时停实例。

### 本地工具
- faster-whisper：建 venv 安装，av==12.3.0 兼容版；small 模型本地验证，大模型上 GPU。
- auto-asmr：克隆 github.com/nasuiyile/auto-asmr，Python 版 `asmr_binaural.py`，依赖 numpy/scipy/h5py。
- ffmpeg/ffprobe：截段、混音、响度、核验时长。
- GitHub：登录存保险库，skill 留档仓库，更新后同步 SKILL.md + README.md。

## 贴耳处理区分（不是所有音频都要）

- **需要贴耳**：原作是双耳/耳边轻语场景（催眠引导、耳边低语、掏耳、近距离陪伴），或用户明确要贴耳效果。判断依据：原音频左右声道差异大、人声近场气声多、标题/场景写明 binaural/耳元。
- **不需要贴耳**：普通口播、远距离对话、剧情广播剧、音乐为主、原作本身是单声道或声场已定型。强行贴耳会让声音飘、定位怪。
- **不确定时**：先出 20 秒贴耳与不贴耳两版试听，让用户选，再做全长。
- 贴耳时风格：人声/轻语用「贴耳加强」，触发音用「掏耳」，音乐用「听歌」。
