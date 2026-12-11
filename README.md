# cardmirror-models

Model files that [CardMirror](https://github.com/ant981228/cardmirror)
downloads on request. Nothing here is needed to use CardMirror; the
desktop app fetches a file only when you ask it to, and it verifies the
file's SHA-256 before using it.

The files are attached to this repository's
[releases](https://github.com/ant981228/cardmirror-models/releases), not
stored in the repository itself.

## text-models-1

| File | Size | SHA-256 |
|---|---|---|
| `qwen35-2b-q8_0.gguf` | 2,076,673,088 bytes | `829e2feabd9976c6da2b098dbe59ff84da29bbe927f44350098fc542ec96abf3` |
| `adapter-1.lora.gguf` | 12,799,040 bytes | `f8cbca7599e2363294077394aa280e2866844a8d1667ce92c86fbeea43ab5555` |

- **`qwen35-2b-q8_0.gguf`** is Qwen3.5-2B, converted to GGUF with 8-bit
  quantization from
  [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) at revision
  `15852e8c16360a2fea060d615a32b45270f8a8fc`. The weights are unmodified
  apart from that conversion. It is distributed under the Apache License
  2.0; see `LICENSE-Qwen3.5-2B.txt`.
- **`adapter-1.lora.gguf`** is a LoRA adapter for that base. It loads
  only on the base file above (llama.cpp, `--lora`).
