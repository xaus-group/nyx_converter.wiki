# Nyx Converter Wiki

Welcome to the official documentation for **Nyx Converter**.

Nyx Converter is a Flutter package that provides a simple API for converting
audio and video files using FFmpeg.

This wiki contains detailed explanations about supported media formats,
conversion options, and package features.

---

# Getting Started

Before using Nyx Converter, install the package:

```yaml
dependencies:
  nyx_converter: ^latest-version
```

Import:

```dart
import 'package:nyx_converter/nyx_converter.dart';
```

Basic conversion:

```dart
await NyxConverter.convertTo(
  'input.mp4',
  '/output/path',
);
```

---

# Documentation Sections

## Media Containers

Containers define how audio, video, subtitles, and metadata are stored.

Examples:

- MP4
- MKV
- MOV
- AVI
- WebM

Learn more:

- [Container](Container)

---

## Video Codecs

Video codecs define how video data is compressed.

Examples:

- H.264
- H.265
- VP8
- VP9
- AV1

Learn more:

- [Video Codec](Video-codec)

---

## Audio Codecs

Audio codecs define how audio streams are compressed.

Examples:

- AAC
- MP3
- FLAC
- ALAC

Learn more:

- [Audio Codec](Audio-codec)

---

## Bitrate

Bitrate controls the amount of data used during encoding.

It affects:

- Quality
- File size
- Encoding speed

Learn more:

- [Bitrate](Bitrate)

---

# Conversion Lifecycle

Nyx Converter follows this process:

```
convertTo()

     |
     v

Build output path

     |
     v

Validate input/output

     |
     v

Generate FFmpeg command

     |
     v

Execute conversion

     |
     v

Send execution callbacks

     |
     v

Completed / Failed / Cancelled
```

---

# Execution Callback

Nyx Converter provides optional real-time updates.

Callbacks include:

- Conversion status
- Progress percentage
- FPS
- Conversion speed
- Error messages


Example:

```dart
execution: (
  status, {
  progress,
  fps,
  speed,
  errorMessage,
}) {

}
```

---

# Validation

Before conversion starts, Nyx Converter checks:

- Input file exists
- Media is readable
- Media contains valid streams
- Output directory exists
- Output file does not already exist

---

# Troubleshooting

Common issues:

## Conversion fails immediately

Check:

- Input path is correct
- Output directory exists
- Output file does not already exist


## Unsupported output

Make sure:

- Container supports the selected codec
- Device supports playback of the selected format


---

# More Information

GitHub:

https://github.com/xaus-group/nyx_converter

Package:

https://pub.dev/packages/nyx_converter