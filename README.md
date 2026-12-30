# Vestis models

Model assets used by Vestis. The files are published as assets on the [`models` release](https://github.com/ollygup/vestis-models/releases/tag/models), not stored in git.

## Assets

| File | Purpose |
|---|---|
| `model.onnx` | U-2-Netp garment cut-out |
| `vision_model_int8.onnx` | FashionSigLIP garment recognition |
| `vision_encoder_fp16.onnx` | EdgeTAM tap cut-out encoder |
| `vision_encoder_fp16.onnx_data` | EdgeTAM encoder weights |
| `prompt_encoder_mask_decoder_fp16.onnx` | EdgeTAM tap cut-out decoder |
| `prompt_encoder_mask_decoder_fp16.onnx_data` | EdgeTAM decoder weights |
| `manifest.json` | Filenames, sizes, SHA-256 hashes and an Ed25519 signature |

The Vestis app contains the fixed manifest URL and public key. It verifies the signature and every file hash before installing models. Models are downloaded only after the user asks for them, and the app sends no user data anywhere.

## Sources and licence

The models are redistributed under the Apache License 2.0. See [LICENSE](LICENSE) and [MODELS.md](MODELS.md) for the pinned upstream repositories and commits.
