# PP-OCRv5 mobile（浏览器用）

台词截帧「识别内嵌字幕」用来认字的模型，由 onnxruntime-web 在浏览器里（WASM）运行。

- `det.onnx`：[PaddlePaddle/PP-OCRv5_mobile_det_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx)，文字行检测。
- `rec.onnx`：[PaddlePaddle/PP-OCRv5_mobile_rec_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec_onnx)，文字行识别（简体、繁体、日文、英文一个模型）。
- `dict.txt`：识别模型的字表（从 `inference.yml` 的 `character_dict` 导出，一行一个字）。

文件原样复制，没有改动。Apache License 2.0 — Copyright (c) PaddlePaddle Authors。
