# asmr-zh-dub

日文 ASMR / 催眠音频转中文贴耳配音的完整流程 skill。

## 做什么

把日文音频转成中文版：分离效果音与人声 → 逐句转录翻译 → 中文声线分段配音 → 对齐原时间戳 → 贴耳双耳处理 → 与效果音整合，成品时长与原轨一致。

## 流程概览

1. 获取源音频，核验时长/采样率
2. 20 秒试听样本确认效果
3. Demucs 分离人声/效果音（本地或 Kaggle GPU）
4. faster-whisper large-v3 逐句转录（vad_filter=False）
5. 翻译改写，琢磨语气，听不清按理解改
6. Fish Audio 声线（用户自选）分段配音，无喘息声
7. 对齐时间戳，留呼吸空隙
8. auto-asmr KU100 贴耳处理
9. 与效果音混音整合，自查交付

详细步骤与自查清单见 [SKILL.md](SKILL.md)。

## 依赖

faster-whisper、Demucs、Fish Audio API、auto-asmr、ffmpeg。本地装不上大模型时用 Kaggle 免费 GPU。

## 准备工作

Fish Audio 注册与 API Key、Kaggle/Colab/魔搭免费算力申请、本地工具安装，详见 SKILL.md「准备工作」一节。


## 2026-12-26 更新
- v3 触发音提取+区间替换版用户确认可接受：人声正常进出、日文残留均匀压低、空白预算 1.5 秒、逐句锚定，详见 SKILL.md。
- 合成素材特化分离进展：素材池+600 条合成混音+冒烟脚本，赢 v3 基线才放大，未验收。
