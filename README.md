# jietuba-models

Model files that [jietuba](https://github.com/1003129155/jietuba) downloads on demand. They are published as release assets, and the app checks each file's size and SHA-256 before use.

截图吧按需下载的模型文件，以 Release 附件发布；程序使用前会校验每个文件的大小和 SHA-256。

## Pix2Text-MFR INT8 + KV

Release tag: `pix2text-mfr-int8-kv`

- Base model: [breezedeus/pix2text-mfr](https://huggingface.co/breezedeus/pix2text-mfr)
- INT8-quantized ONNX conversion with a KV-cache decoder, copied unchanged from [allahurodrigues/pix2text-mfr-int8-kv](https://huggingface.co/allahurodrigues/pix2text-mfr-int8-kv/tree/5898078734e94d1a83047245e43fe9c8d66ae202) at revision `5898078734e94d1a83047245e43fe9c8d66ae202`
- License: MIT, see [LICENSE](LICENSE)

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `encoder_model_quantized.onnx` | 23895824 | `7a1a0b2152f4b2fc0ab86ca1de47224724e4198ba237f3d75650175427184d12` |
| `decoder_model_quantized.onnx` | 9294554 | `e13b85a47701d8a45754a92109eea0e064d167808f34b64e3ee4a58d672d106d` |
| `decoder_with_past_model_quantized.onnx` | 8021211 | `8c872acc11d0d8dbb7a07f1da49942456c5cdd5c2fda90fdea2b56c7a35af8e1` |
| `tokenizer.json` | 39161 | `3e2ab757277d22639bec28c9d7972e352d3d1dba223051fa674002dc5ab64df3` |
| `LICENSE` | 1150 | `c00d38dadc10ef81cb2f7ec5d836b4c599e42db352a8c0fbbf137df0a3b1ab5e` |
