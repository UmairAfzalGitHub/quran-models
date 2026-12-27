# quran-models

Small speech-recognition models that let a Quran app follow your recitation on the device. No audio leaves the phone.

| File | Size | Notes |
|---|---|---|
| `ggml-quran-tiny-q5_1.bin` | 32.2 MB | whisper.cpp format, 5-bit, Arabic Quran recitation (standard) |
| `ggml-quran-base-q5_1.bin` | 59.7 MB | same, from the base model (accurate, better on long verses) |

`manifest.json` lists the current models with their SHA-256 checksums. Apps should download the file named there and verify the checksum.

Licence: Apache-2.0 for the model weights (derived from `tarteel-ai/whisper-tiny-ar-quran`, itself a fine-tune of OpenAI Whisper, MIT). See `NOTICE`.
