# 一色彩羽 · Irodori-TTS v5-Small LoRA

面向日语语音合成的非官方同人 LoRA，使用 Irodori-TTS v5-Small 作为底模。此版本为经过多阶段试听后选出的 5500 步权重，侧重日常对话、俏皮调侃、轻声、嫌弃和自然停顿。

## 下载

在 [Releases](../../releases/latest) 下载 `Iroha-v5-Small-LoRA-5500.zip` 并解压。约 125 MiB，仅包含适配器、配置和使用说明，不含底模、参考音频、训练素材或训练状态。

## 使用

- 项目：[Aratako/Irodori-TTS](https://github.com/Aratako/Irodori-TTS)
- 必需底模：[Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small)
- 另需官方 tokenizer、DACVAE codec 及相应推理环境；不兼容 v4.1 或 GPT-SoVITS。
- 在 WebUI 加载 v5-Small 底模，LoRA adapter 填写解压后的适配器目录（不是单个权重文件）。参考音频请使用自己有权使用的、发音完整的音频。
- CLI 示例（在 Irodori-TTS 项目目录运行，并替换相应路径）：

```shell
python infer.py --checkpoint "<BASE>/model.safetensors" --codec-repo "<CODEC>/weights.pth" --lora-adapter "<ADAPTER_DIR>" --ref-wav "<REF>.wav" --text "えっ、もう帰るんですか？" --style-caption "明るく、少しからかうように" --duration-scale 1.00 --cfg-scale-text 3 --num-steps 40 --trim-tail --model-precision fp16 --codec-precision fp16 --output-wav output.wav
```

推荐从 Duration Scale 1.00、Text CFG 3、40 步开始，保留默认尾音裁切。根据听感调整；较长或多语气的句子可适当分句，避免标签叠加过密。

## 技术信息

- 5500 步，LoRA rank 16、alpha 32。
- 微调 diffusion attention，并保存 Duration Predictor。
- 权重采用 Safetensors 格式，约 124.5 MiB。
- 详细语气标签、句式与停顿参考见 [演绎指南](GUIDE_zh.md)。指南为灵活参考，不是固定规则，示例使用原创台词。
- 权重完整性可用随包 SHA256SUMS.txt 校验。

## 说明

本模型为非官方同人技术实验，与原作官方、声优及 Irodori-TTS 官方无关联。仅供个人学习与同人技术交流；请勿用于商业用途、欺骗、冒充真实人物或误导他人。使用时请遵守相关权利与底模许可。
