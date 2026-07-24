# Container

A **container** (also called a file format) determines how audio, video, subtitles, and metadata are stored inside a media file.

A container **does not affect media quality**. The quality is determined by the video and audio codecs stored inside it.

For example:

```
movie.mp4
```

- Container → MP4
- Video codec → H.264
- Audio codec → AAC

---

## Example

```dart
await NyxConverter.convertTo(
  inputPath,
  outputDirectory,
  container: NyxContainer.mp4,
);
```

---

## Supported Containers

### Video

| Container | Description |
|-----------|-------------|
| MP4 | Best overall compatibility. Recommended for most users. |
| MKV | Flexible container supporting subtitles, chapters and multiple audio tracks. |
| AVI | Older Microsoft format with broad compatibility. |
| MOV | Apple QuickTime format. |
| WebM | Optimized for web streaming. |

### Audio

| Container | Description |
|-----------|-------------|
| MP3 | Most compatible audio format. |
| AAC | Better compression than MP3. |
| WAV | Uncompressed audio. Large files. |
| FLAC | Lossless compressed audio. |
| OGG | Open-source container commonly used with Vorbis. |

---

## Recommendations

| Goal | Recommended Container |
|------|-----------------------|
| Maximum compatibility | MP4 |
| Apple ecosystem | MOV |
| Web | WebM |
| Lossless audio | FLAC |
| Small audio files | AAC |
| Universal audio | MP3 |

---

## Notes

Changing the container alone does **not** improve quality.

The chosen container should support the selected codecs.