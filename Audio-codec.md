An **audio codec** compresses digital audio to reduce file size.

Some codecs are **lossy**, meaning they remove audio information to save space, while others are **lossless**, preserving the original audio quality.

---

## Example

```dart
await NyxConverter.convertTo(
  inputPath,
  outputDirectory,
  audioCodec: NyxAudioCodec.aac,
);
```

---

## Supported Codecs

| Codec | Description |
|--------|-------------|
| AAC | Modern codec offering excellent quality and compatibility. Recommended. |
| MP3 | Universal audio codec supported almost everywhere. |
| MP2 | Older MPEG audio codec. |
| WMA | Microsoft audio codec. |
| OGG | Open-source audio codec. |
| FLAC | Lossless compression. |
| ALAC | Apple's lossless codec. |
| DSD | High-resolution audio format. |

---

## Recommendations

| Goal | Codec |
|------|-------|
| Best compatibility | MP3 |
| Better quality | AAC |
| Lossless | FLAC |
| Apple ecosystem | ALAC |

---

## Notes

Lossless codecs create significantly larger files than lossy codecs.