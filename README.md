# NTL LoRA – Qwen2.5-0.5B Adapter + Classification

## Overview

This project presents a fine-tuned LoRA adapter and classification head built on top of Qwen2.5-0.5B.

The model was developed for the Name That LLM competition on Kaggle, with the objective of identifying which large language model generated a given text.

## Model Details

- Base model: Qwen2.5-0.5B
- Fine-tuning method: LoRA
- LoRA rank: 16
- LoRA dropout: 0.05
- Target modules: q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj
- Classification head: PyTorch

## Files

- `adapter_config.json`: LoRA configuration.
- `adapter_model.safetensors`: Fine-tuned adapter weights.
- `head.pt`: Classification head weights.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- PEFT
- Qwen2.5

## License

Apache License 2.0.

## Author

BENADLA CHAIMAA
