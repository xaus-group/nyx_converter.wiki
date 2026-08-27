# Nyx Converter Wiki

Welcome to the official documentation for **Nyx Converter**.

Nyx Converter is a Flutter package that provides a simple API for converting, inspecting, and working with audio and video files using FFmpeg.

This wiki contains detailed documentation about supported media formats, conversion options, media information, thumbnail generation, and package features.

---

# Getting Started

Before using Nyx Converter, install the package:

```yaml
dependencies:
  nyx_converter: ^latest-version
```

Import the package:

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

* MP4
* MKV
* MOV
* AVI
* WebM

Learn more:

* [Container](Container)

---

## Video Codecs

Video codecs define how video data is compressed.

Examples:

* H.264
* H.265
* VP8
* VP9
* AV1

Learn more:

* [Video Codec](Video-codec)

---

## Audio Codecs

Audio codecs define how audio streams are compressed.

Examples:

* AAC
* MP3
* FLAC
* ALAC

Learn more:

* [Audio Codec](Audio-codec)

---

## Bitrate

Bitrate controls the amount of data used during encoding.

It can affect:

* Quality
* File size
* Encoding speed

Learn more:

* [Bitrate](Bitrate)

---

## Media Information

Nyx Converter can inspect a media file and return useful information without converting it.

Available information includes:

* File name
* Media format
* File size
* Duration
* Whether the file contains video
* Whether the file contains audio
* Video codec
* Resolution
* FPS
* Video bitrate
* Audio codec
* Audio bitrate
* Sample rate
* Audio channels

Example:

```dart
final mediaInfo = await NyxConverter.getMediaInfo(
  'input.mp4',
);

print(mediaInfo.fileName);
print(mediaInfo.format);
print(mediaInfo.duration);
```

Learn more:

* [Media Information](Media-Information)

---

## Thumbnail Generation

Nyx Converter can generate a thumbnail from a video file.

The thumbnail is returned as `Uint8List`, making it easy to display directly in Flutter.

Example:

```dart
final Uint8List thumbnail = await NyxConverter.getThumbnail(
  'input.mp4',
);
```

Display it in Flutter:

```dart
Image.memory(thumbnail);
```

You can also select the position in the video where the thumbnail is generated:

```dart
final Uint8List thumbnail = await NyxConverter.getThumbnail(
  'input.mp4',
  duration: const Duration(seconds: 5),
);
```

Learn more:

* [Thumbnail Generation](Thumbnail)

---

# Conversion Lifecycle

Nyx Converter follows this process when converting media:

```text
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

Nyx Converter provides optional real-time conversion updates.

Callbacks can include:

* Conversion status
* Progress percentage
* FPS
* Conversion speed
* Error messages

Example:

```dart
execution: (
  status, {
  progress,
  fps,
  speed,
  errorMessage,
}) {
  switch (status) {
    case NyxStatus.running:
      print('Progress: $progress%');
      break;

    case NyxStatus.completed:
      print('Conversion completed');
      break;

    case NyxStatus.failed:
      print('Conversion failed: $errorMessage');
      break;

    case NyxStatus.cancel:
      print('Conversion cancelled');
      break;
  }
}
```

---

# Validation

Before conversion starts, Nyx Converter checks:

* Input file exists
* Media file is readable
* Media contains valid streams
* Output directory exists
* Output file does not already exist

If validation fails, the conversion will not start.

---

# Cancel Conversion

You can cancel active conversions at any time:

```dart
NyxConverter.kill();
```

---

# Troubleshooting

## Conversion fails immediately

Check:

* The input path is correct
* The input file exists
* The media file is valid
* The output directory exists
* The output file does not already exist

---

## Unsupported output

Make sure:

* The selected container supports the selected codec
* The selected audio and video codecs are compatible with the output container
* The target device supports playback of the generated media

---

## Media information is missing

Some media files may not contain both audio and video streams.

Always check the stream availability before accessing stream-specific information:

```dart
final mediaInfo = await NyxConverter.getMediaInfo(
  'input.mp4',
);

if (mediaInfo.hasVideo) {
  print(mediaInfo.video?.codec);
}

if (mediaInfo.hasAudio) {
  print(mediaInfo.audio?.codec);
}
```

---

## Thumbnail generation fails

Check:

* The input path is correct
* The file contains a video stream
* The selected thumbnail duration is within the media duration
* The media file is readable

For audio-only files, thumbnail generation may not be supported because there are no video frames to extract.

---

# More Information

## GitHub

[[Nyx Converter on GitHub](https://github.com/xaus-group/nyx_converter)](https://github.com/xaus-group/nyx_converter)

## Package

[[Nyx Converter on pub.dev](https://pub.dev/packages/nyx_converter)](https://pub.dev/packages/nyx_converter)

## Documentation

Detailed documentation is available in the following wiki pages:

* [Container](Container)
* [Video Codec](Video-codec)
* [Audio Codec](Audio-codec)
* [Bitrate](Bitrate)
* [Media Information](Media-Information)
* [Thumbnail Generation](Thumbnail)