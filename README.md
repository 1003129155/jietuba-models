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

## PP-OCR

One release per model, tagged with the model's id in jietuba's catalog. Each release holds the detection and recognition files of that model and the license.

- Base models: the PP-OCRv6 and PP-OCRv5 text detection and recognition models of [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- ONNX conversions, copied unchanged from [RapidAI/RapidOCR](https://www.modelscope.cn/models/RapidAI/RapidOCR/files) on ModelScope at revision `v3.10.0` (`onnx/PP-OCRv6` and `onnx/PP-OCRv5`)
- License: Apache-2.0, see the `LICENSE` file of each release (11376 bytes, SHA-256 `3840c5c0c61c294264d2dd77b8777be6ddd90121ef4e0e64abcd22edea581d6e`)

| Release tag | File | Size (bytes) | SHA-256 |
|---|---|---|---|
| `ppocr-v6-tiny` | `PP-OCRv6_det_tiny.onnx` | 1829618 | `f42c0fbd294d95eac1a550e131b277dac97462c8025fa4b6c3cec1b7894bd3d5` |
| `ppocr-v6-tiny` | `PP-OCRv6_rec_tiny.onnx` | 4489813 | `e16e242de5937ad92609223f19bc2aff3727ee40b095f996907c24749bad251b` |
| `ppocr-v6-small` | `PP-OCRv6_det_small.onnx` | 9929594 | `090f04abcd9d9a7498bc4ebf677e4cb9bdce1fe4197ddb7e529f1ef44e1ff94f` |
| `ppocr-v6-small` | `PP-OCRv6_rec_small.onnx` | 21234383 | `6f327246b50388f3c176ae304bd95767ea6dc0c9ae92153ef8cbe210b3c14884` |
| `ppocr-v6-medium` | `PP-OCRv6_det_medium.onnx` | 62119454 | `92078b7355007ccfffcd4c8cd441a3afd4538904d06881b29a155e1e679907c2` |
| `ppocr-v6-medium` | `PP-OCRv6_rec_medium.onnx` | 76629984 | `eef444829dbbe18d7fea59a3f6eb75647518d2b3a9568d27c92e42940204894b` |
| `ppocr-v5-mobile` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-mobile` | `ch_PP-OCRv5_rec_mobile.onnx` | 16631306 | `5825fc7ebf84ae7a412be049820b4d86d77620f204a041697b0494669b1742c5` |
| `ppocr-v5-server` | `ch_PP-OCRv5_det_server.onnx` | 88118768 | `0f8846b1d4bba223a2a2f9d9b44022fbc22cc019051a602b41a7fda9667e4cad` |
| `ppocr-v5-server` | `ch_PP-OCRv5_rec_server.onnx` | 84577022 | `e09385400eaaaef34ceff54aeb7c4f0f1fe014c27fa8b9905d4709b65746562a` |
| `ppocr-v5-korean` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-korean` | `korean_PP-OCRv5_rec_mobile.onnx` | 13488748 | `cd6e2ea50f6943ca7271eb8c56a877a5a90720b7047fe9c41a2e541a25773c9b` |
| `ppocr-v5-latin` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-latin` | `latin_PP-OCRv5_rec_mobile.onnx` | 7904513 | `b20bd37c168a570f583afbc8cd7925603890efbcdc000a59e22c269d160b5f5a` |
| `ppocr-v5-eslav` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-eslav` | `eslav_PP-OCRv5_rec_mobile.onnx` | 7911802 | `08705d6721849b1347d26187f15a5e362c431963a2a62bfff4feac578c489aab` |
| `ppocr-v5-thai` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-thai` | `th_PP-OCRv5_rec_mobile.onnx` | 7915294 | `de541dd83161c241ff426f7ecfd602a0ba77d686cf3ab9a6c255ea82fd08006e` |
| `ppocr-v5-greek` | `ch_PP-OCRv5_det_mobile.onnx` | 4819576 | `4d97c44a20d30a81aad087d6a396b08f786c4635742afc391f6621f5c6ae78ae` |
| `ppocr-v5-greek` | `el_PP-OCRv5_rec_mobile.onnx` | 7832350 | `b4368bccd557123c702b7549fee6cd1e94b581337d1c9b65310f109131542b7f` |
