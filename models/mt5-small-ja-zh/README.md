# mt5-small-ja-zh（浏览器用）

台词截帧用来把日语台词翻成简体中文的模型，由 transformers.js 在浏览器里（WASM）运行。

- 来源：[iryneko571/mt5-small-translation-ja_zh](https://huggingface.co/iryneko571/mt5-small-translation-ja_zh)（MIT 许可），在 mT5-small 上用 CCMatrix 日中句对训练的日 → 中翻译模型。
- 改动：
  1. 词表从 250,100 个词元裁到 43,038 个：保留全部汉字 / 假名 / 全角标点词元、最常用的 8,000 个 ASCII 词元和控制词元（mT5 大部分权重是词嵌入，裁掉其他语言的词元后体积小了约 4 倍，译文基本不变）。
  2. 用 Optimum 导出 ONNX（编码器 + 带 KV 缓存的合并解码器），再做 int8 动态量化。
- 用法：输入前面要加 `<-ja2zh-> `，生成时 `repetition_penalty: 1.4`。

MIT License — Copyright (c) iryneko571. 原模型基于 google/mt5-small（Apache-2.0）。
