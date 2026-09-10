# Audio Codecs

An **audio codec** determines how audio is encoded during conversion.

Nyx Converter supports lossy codecs for smaller files and lossless codecs for preserving audio quality.

> Codec availability depends on the FFmpeg build used by your application.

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

| Codec | Type | Description |
|---|---|---|
| AAC | Lossy | Good balance between quality, size, and compatibility. |
| MP3 | Lossy | Very widely supported and compatible. |
| Opus | Lossy | Efficient modern codec for web, streaming, and voice. |
| Vorbis | Lossy | Open-source codec commonly used with Ogg containers. |
| MP2 | Lossy | Older MPEG codec used in some broadcast workflows. |
| WMA | Lossy | Microsoft's audio codec, mainly for legacy compatibility. |
| FLAC | Lossless | Preserves the original audio quality. |
| ALAC | Lossless | Apple's lossless audio codec. |
| AC-3 | Lossy | Commonly used for video, DVD, and home theater. |

---

## Codec Details

### AAC

**Advanced Audio Coding**

A popular lossy codec with a good balance between quality and file size.

```dart
audioCodec: NyxAudioCodec.aac,
```

**Recommended for:** general-purpose audio, MP4 video, and streaming.

---

### MP3

**MPEG Audio Layer III**

A highly compatible lossy codec supported by most devices and applications.

```dart
audioCodec: NyxAudioCodec.mp3,
```

**Recommended for:** maximum compatibility.

---

### Opus

A modern and efficient lossy codec.

```dart
audioCodec: NyxAudioCodec.opus,
```

**Recommended for:** web, streaming, voice, and low-bitrate audio.

---

### Vorbis

An open-source lossy codec commonly stored inside the Ogg container.

```dart
audioCodec: NyxAudioCodec.vorbis,
```

> Ogg is a container format, while Vorbis is the audio codec.

---

### MP2

**MPEG Audio Layer II**

An older MPEG audio codec.

```dart
audioCodec: NyxAudioCodec.mp2,
```

**Recommended for:** legacy and broadcast workflows.

---

### WMA

**Windows Media Audio**

Microsoft's audio codec.

```dart
audioCodec: NyxAudioCodec.wma,
```

**Recommended for:** Windows and legacy media compatibility.

---

### FLAC

**Free Lossless Audio Codec**

A lossless codec that preserves the original audio information.

```dart
audioCodec: NyxAudioCodec.flac,
```

**Recommended for:** archiving, high-quality audio, and editing workflows.

---

### ALAC

**Apple Lossless Audio Codec**

A lossless codec commonly used in Apple's ecosystem.

```dart
audioCodec: NyxAudioCodec.alac,
```

**Recommended for:** Apple devices and lossless music libraries.

---

### AC-3

**Dolby Digital**

A lossy codec commonly used with video and home-theater media.

```dart
audioCodec: NyxAudioCodec.ac3,
```

**Recommended for:** video, DVD, broadcast, and home theater.

---

## Lossy vs Lossless

### Lossy

Lossy codecs reduce file size by removing some audio information.

- AAC
- MP3
- Opus
- Vorbis
- MP2
- WMA
- AC-3

### Lossless

Lossless codecs preserve the original audio information.

- FLAC
- ALAC

> Lossless audio generally produces larger files than lossy audio.

---

## Recommendations

| Goal | Recommended Codec |
|---|---|
| General purpose | AAC |
| Maximum compatibility | MP3 |
| Web / streaming / voice | Opus |
| Lossless audio | FLAC |
| Apple lossless | ALAC |
| Video / home theater | AC-3 |
| Open-source applications | Vorbis |