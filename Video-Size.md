# Video Size

A **video size** defines the width and height of a video frame in pixels.

For example:

```text
1920x1080
```

means:

- Width: **1920 pixels**
- Height: **1080 pixels**
- Resolution: **1080p / Full HD**

Higher resolutions generally provide more visible detail, but they can also require larger files, higher bitrates, and more processing power.

---

## Example

```dart
await NyxConverter.convertTo(
  filePath,
  outputPath,
  size: NyxSize.w1280h720,
);
```

This converts the video to **1280x720 (720p)** resolution.

---

## Supported Video Sizes

| Size | Resolution | Description |
|---|---|---|
| 360p | 640x360 | Lower resolution for previews, small screens, and bandwidth-limited situations. |
| 480p | 640x480 | Standard-definition resolution, commonly found in older or legacy video. |
| 720p | 1280x720 | HD resolution suitable for general online video and streaming. |
| 1080p | 1920x1080 | Full HD resolution widely used for high-quality video. |
| 4K | 3840x2160 | Ultra HD resolution suitable for high-detail content and large displays. |

