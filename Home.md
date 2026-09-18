# Nyx Converter

Welcome to the **Nyx Converter** documentation.

Nyx Converter is a Flutter package for **converting, inspecting, and previewing audio and video files with FFmpeg**.

It provides a simple Dart API for media conversion and inspection without requiring you to build FFmpeg commands manually.

---

## Getting Started

### Installation

Add Nyx Converter to your `pubspec.yaml`:

```yaml
dependencies:
  nyx_converter: ^latest_version
```

Then run:

```bash
flutter pub get
```

Import the package:

```dart
import 'package:nyx_converter/nyx_converter.dart';
```

### Basic Conversion

The simplest conversion only requires an input file and an output directory:

```dart
await NyxConverter.convertTo(
  'input.mp4',
  '/output/path',
);
```

You can configure the output container, codecs, bitrate, resolution, sample rate, and channel layout when needed:

```dart
await NyxConverter.convertTo(
  'input.mp4',
  '/output/path',
  container: NyxContainer.mp4,
  videoCodec: NyxVideoCodec.h264,
  audioCodec: NyxAudioCodec.aac,
  size: NyxSize.w1920h1080,
  sampleRate: NyxSampleRate.hz48000,
  channelLayout: NyxChannelLayout.stereo,
  videoBitrate: 5,
  audioBitrate: 192,
);
```

---

# Documentation

Choose a topic to learn more.

## Video

- [Video Codecs](https://github.com/xaus-group/nyx_converter/wiki/Video-Codecs)
- [Video Size](https://github.com/xaus-group/nyx_converter/wiki/Video-Size)
- [Media Containers](https://github.com/xaus-group/nyx_converter/wiki/Media-Containers)
- [Bitrate](https://github.com/xaus-group/nyx_converter/wiki/Bitrate)

## Audio

- [Audio Codecs](https://github.com/xaus-group/nyx_converter/wiki/Audio-codec)
- [Audio Sample Rate](https://github.com/xaus-group/nyx_converter/wiki/Audio-Sample-Rate)
- [Audio Channel Layout](https://github.com/xaus-group/nyx_converter/wiki/Audio-Channel-Layout)
- [Bitrate](https://github.com/xaus-group/nyx_converter/wiki/Bitrate)

## Media Information

Inspect media files without converting them:

```dart
final info = await NyxConverter.getMediaInfo(
  'input.mp4',
);

print(info.fileName);
print(info.format);
print(info.duration);
```

See:

- [Media Information](https://github.com/xaus-group/nyx_converter/wiki/Media-Info)

## Thumbnails

Generate a video thumbnail as `Uint8List`:

```dart
final thumbnail = await NyxConverter.getThumbnail(
  'input.mp4',
);
```

Display it directly in Flutter:

```dart
Image.memory(thumbnail);
```

See:

- [Thumbnail](https://github.com/xaus-group/nyx_converter/wiki/Thumbnail)

---

# API Overview

Nyx Converter provides three main operations:

### Convert

```dart
NyxConverter.convertTo(...)
```

Convert audio and video files using configurable codecs, containers, and encoding settings.

### Inspect

```dart
NyxConverter.getMediaInfo(...)
```

Retrieve media metadata and audio/video stream information.

### Thumbnail

```dart
NyxConverter.getThumbnail(...)
```

Generate a thumbnail from a video file.

### Cancel

```dart
NyxConverter.kill()
```

Cancel active FFmpeg conversions.

---

# Supported Options

Nyx Converter currently provides configuration for:

| Category     | Options                                       |
| ------------ | --------------------------------------------- |
| Containers   | MP4, MKV, MOV, AVI, WebM, MPEG, WMV, and more |
| Video codecs | H.264, H.265, VP8, VP9, AV1, MPEG-4, Xvid     |
| Audio codecs | AAC, MP3, Opus, Vorbis, FLAC, ALAC, and more  |
| Video        | Size, bitrate                                 |
| Audio        | Bitrate, sample rate, channel layout          |
| Media        | Metadata and stream information               |
| Thumbnails   | Frame extraction with optional position       |
| Execution    | Progress, FPS, speed, status, errors          |

See the individual documentation pages for the complete supported values and details.

---

# Resources

- 📦 [Nyx Converter on pub.dev](https://pub.dev/packages/nyx_converter)
- 💻 [Nyx Converter on GitHub](https://github.com/xaus-group/nyx_converter)
- 🐛 [Report an issue](https://github.com/xaus-group/nyx_converter/issues)

---

# Contributing

Contributions, bug reports, and feature requests are welcome.

Please see the project's [Contributing Guide](https://github.com/xaus-group/nyx_converter/blob/master/CONTRIBUTING.md) before contributing.