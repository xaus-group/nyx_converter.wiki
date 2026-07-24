A **video codec** compresses and decompresses video frames.

Different codecs provide different trade-offs between quality, compression efficiency, encoding speed, and device compatibility.

---

## Example

```dart
await NyxConverter.convertTo(
  inputPath,
  outputDirectory,
  videoCodec: NyxVideoCodec.h264,
);
```

---

## Supported Codecs

| Codec | Description |
|--------|-------------|
| H.264 | Best balance of quality, speed and compatibility. Recommended. |
| H.265 | Better compression than H.264 but slower encoding. |
| VP8 | Open-source codec designed for web video. |
| VP9 | Successor to VP8 with better compression. |
| AV1 | Modern royalty-free codec with excellent compression. |
| MPEG-4 | Older codec supported by many legacy devices. |
| MPEG-2 | Mainly used for DVDs and broadcasting. |
| Xvid | MPEG-4 implementation often used by older players. |

---

## Recommendations

| Goal | Codec |
|------|-------|
| Best compatibility | H.264 |
| Smallest files | H.265 |
| Web | VP9 |
| Future-proof | AV1 |
| Legacy devices | MPEG-4 |

---

## Notes

Changing codecs usually requires re-encoding the entire video.

Some older devices may not support AV1 or H.265.