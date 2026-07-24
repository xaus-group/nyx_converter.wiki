Bitrate determines how much data is used every second to encode audio or video.

Higher bitrates generally produce better quality but also create larger files.

---

## Example

```dart
await NyxConverter.convertTo(
  inputPath,
  outputDirectory,
  audioBitrate: 192,
  videoBitrate: 5,
);
```

---

## Audio Bitrate

Measured in **kbps**.

| Bitrate | Quality |
|----------|----------|
| 96 kbps | Low |
| 128 kbps | Good |
| 192 kbps | Very Good |
| 256 kbps | Excellent |
| 320 kbps | Maximum MP3 quality |

---

## Video Bitrate

Measured in **Mbps**.

| Resolution | Recommended |
|------------|-------------|
| 480p | 1 Mbps |
| 720p | 2–4 Mbps |
| 1080p | 5–10 Mbps |
| 4K | 20–50 Mbps |

---

## Recommendations

### H.264

| Resolution | Bitrate |
|------------|----------|
| SD | 1–3 Mbps |
| HD | 5–10 Mbps |
| 4K | 20–50 Mbps |

### H.265

| Resolution | Bitrate |
|------------|----------|
| SD | 0.5–2 Mbps |
| HD | 3–5 Mbps |
| 4K | 10–30 Mbps |

---

## Notes

- Higher bitrate increases file size.
- Lower bitrate reduces storage requirements but may reduce visual or audio quality.
- The ideal bitrate depends on the selected codec and intended playback device.