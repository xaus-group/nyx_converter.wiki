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

This converts the video to **1280x720 (720p HD)** resolution.

---

## Supported Video Sizes

| Size | Resolution | Description |
|---|---|---|
| 360p | 640x360 | Lower resolution for previews, small screens, and bandwidth‑limited situations. |
| 480p | 640x480 | Standard‑definition 4:3 resolution, commonly found in older or legacy video. |
| 480p SD | 854x480 | Widescreen standard‑definition resolution for online video with a 16:9 aspect ratio. |
| 720p HD | 1280x720 | HD resolution suitable for general online video and streaming. |
| 1080p Full HD | 1920x1080 | Full HD resolution widely used for high‑quality video, streaming, and modern devices. |
| 1440p | 2560x1440 | Quad HD resolution, offering a balance between Full HD and 4K. |
| 4K UHD | 3840x2160 | Ultra HD resolution suitable for high‑detail content and large displays. |
| 1080 × 608 | 1080x608 | Cinematic widescreen resolution, often used for film‑style content. |
| 1080 × 1350 | 1080x1350 | Vertical resolution for social media stories and portrait‑oriented posts. |
| 1080 × 1080 | 1080x1080 | Square resolution commonly used for social media feed posts. |
| 1080 × 1920 | 1080x1920 | Vertical Full HD resolution for mobile‑first content and short‑form video. |

> **Note:** The `title` extension in code returns concise labels such as `360p`, `480p SD`, `720p HD`, `1080p Full HD`, `1440p`, `4K UHD`, and the custom `1080 × *` formats. The `name` extension provides the longer descriptive names listed in the table above.