<html><head></head><body><h1>Media Information</h1><p>The <code>getMediaInfo</code> API reads detailed information from an audio or video file using FFprobe.</p><p>It can be used to inspect:</p><ul><li><p>File name</p></li><li><p>File extension</p></li><li><p>Media format</p></li><li><p>Media type</p></li><li><p>MIME type</p></li><li><p>Duration</p></li><li><p>File size</p></li><li><p>Whether the file contains video</p></li><li><p>Whether the file contains audio</p></li><li><p>Video codec</p></li><li><p>Video resolution</p></li><li><p>Frames per second</p></li><li><p>Video bitrate</p></li><li><p>Audio codec</p></li><li><p>Audio bitrate</p></li><li><p>Audio sample rate</p></li><li><p>Audio channel count</p></li></ul><hr><h1>Usage</h1><pre><code class="language-dart">final NyxMediaInfo info = await NyxConverter.getMediaInfo(
  '/path/to/media.mp4',
);
</code></pre><p>The returned <code>NyxMediaInfo</code> object contains information detected from the file.</p><hr><h1>NyxMediaInfo</h1><p><code>getMediaInfo</code> returns a <code>NyxMediaInfo</code> object.</p><pre><code class="language-dart">class NyxMediaInfo {
  final String fileName;
  final String? extension;
  final String? format;
  final NyxMediaType? mediaType;
  final String? mimeType;
  final Duration? duration;
  final int? size;
  final bool hasVideo;
  final bool hasAudio;
  final NyxVideoInfo? video;
  final NyxAudioInfo? audio;

  const NyxMediaInfo({
    required this.fileName,
    this.extension,
    this.format,
    this.mediaType,
    this.mimeType,
    this.duration,
    this.size,
    required this.hasVideo,
    required this.hasAudio,
    this.video,
    this.audio,
  });
}
</code></pre><hr><h1>Properties</h1>
Property | Type | Description
-- | -- | --
fileName | String | Name of the media file
extension | String? | File extension without the leading .
format | String? | Container/format detected by FFprobe
mediaType | NyxMediaType? | Media type determined from the detected streams
mimeType | String? | MIME type generated from the container and media type
duration | Duration? | Total media duration
size | int? | File size in bytes
hasVideo | bool | Whether the file contains a video stream
hasAudio | bool | Whether the file contains an audio stream
video | NyxVideoInfo? | Information about the first video stream
audio | NyxAudioInfo? | Information about the first audio stream

<hr><h1>Complete Example</h1><pre><code class="language-dart">final info = await NyxConverter.getMediaInfo(
  '/path/to/media.mp4',
);

print('========== MEDIA INFO ==========');

print('File name: ${info.fileName}');
print('Extension: ${info.extension}');
print('Format: ${info.format}');
print('Media type: ${info.mediaType}');
print('MIME type: ${info.mimeType}');
print('Duration: ${info.duration}');
print('Size: ${info.size} bytes');

print('Has video: ${info.hasVideo}');
print('Has audio: ${info.hasAudio}');

if (info.video != null) {
  final video = info.video!;

  print('---------- VIDEO ----------');
  print('Codec: ${video.codec}');
  print('Resolution: ${video.width}x${video.height}');
  print('FPS: ${video.fps}');
  print('Bitrate: ${video.bitrate}');
}

if (info.audio != null) {
  final audio = info.audio!;

  print('---------- AUDIO ----------');
  print('Codec: ${audio.codec}');
  print('Bitrate: ${audio.bitrate}');
  print('Sample rate: ${audio.sampleRate} Hz');
  print('Channels: ${audio.channels}');
}
</code></pre><hr><h1>Audio-Only Files</h1><p>For an audio-only file, such as MP3 or WAV:</p><pre><code class="language-dart">info.hasVideo
</code></pre><p>returns:</p><pre><code class="language-text">false
</code></pre><p>and:</p><pre><code class="language-dart">info.video
</code></pre><p>will normally be:</p><pre><code class="language-text">null
</code></pre><p>The media type is:</p><pre><code class="language-dart">info.mediaType == NyxMediaType.audio
</code></pre><p>Audio information can be accessed through:</p><pre><code class="language-dart">info.audio
</code></pre><hr><h1>Video Files Without Audio</h1><p>For a video file without an audio stream:</p><pre><code class="language-dart">info.hasVideo
</code></pre><p>returns:</p><pre><code class="language-text">true
</code></pre><p>while:</p><pre><code class="language-dart">info.hasAudio
</code></pre><p>returns:</p><pre><code class="language-text">false
</code></pre><p>The media type is:</p><pre><code class="language-dart">info.mediaType == NyxMediaType.video
</code></pre><p>and:</p><pre><code class="language-dart">info.audio
</code></pre><p>will normally be:</p><pre><code class="language-text">null
</code></pre><hr><h1>Video + Audio Files</h1><p>A file containing both video and audio streams is considered a video media type.</p><p>For example:</p><pre><code class="language-dart">if (info.hasVideo &amp;&amp; info.hasAudio) {
  print('Video with audio');
}
</code></pre><p>The media type is still:</p><pre><code class="language-dart">info.mediaType == NyxMediaType.video
</code></pre><p>This makes the media type suitable for deciding whether a file belongs in a video or audio media collection.</p><hr><h1>Nullable Properties</h1><p>Some media files may not provide all metadata.</p><p>For this reason, many properties are nullable:</p><pre><code class="language-dart">String?
int?
double?
Duration?
NyxMediaType?
NyxVideoInfo?
NyxAudioInfo?
</code></pre><p>Always handle nullable values when displaying information:</p><pre><code class="language-dart">Text(info.format ?? 'Unknown');
</code></pre><pre><code class="language-dart">Text(info.extension ?? 'Unknown');
</code></pre><pre><code class="language-dart">Text(info.mimeType ?? 'Unknown');
</code></pre><p>For media type:</p><pre><code class="language-dart">if (info.mediaType != null) {
  print(info.mediaType);
}
</code></pre><p>For video:</p><pre><code class="language-dart">Text(
  '${info.video?.width ?? 0}x${info.video?.height ?? 0}',
);
</code></pre><hr><h1>Formatting Duration</h1><p><code>duration</code> is a <code>Duration?</code>.</p><p>Example:</p><pre><code class="language-dart">final duration = info.duration;

if (duration != null) {
  print(duration.inSeconds);
}
</code></pre><p>A simple formatter:</p><pre><code class="language-dart">String formatDuration(Duration duration) {
  String twoDigits(int value) =&gt;
      value.toString().padLeft(2, '0');

  final hours = twoDigits(duration.inHours);

  final minutes = twoDigits(
    duration.inMinutes.remainder(60),
  );

  final seconds = twoDigits(
    duration.inSeconds.remainder(60),
  );

  return '$hours:$minutes:$seconds';
}
</code></pre><p>Usage:</p><pre><code class="language-dart">final duration = info.duration;

if (duration != null) {
  print(formatDuration(duration));
}
</code></pre><p>Example output:</p><pre><code class="language-text">01:24:37
</code></pre><hr><h1>File Size</h1><p>The <code>size</code> property contains the file size in bytes.</p><pre><code class="language-dart">final size = info.size;

if (size != null) {
  print('$size bytes');
}
</code></pre><p>A simple formatter:</p><pre><code class="language-dart">String formatFileSize(int bytes) {
  if (bytes &lt; 1024) {
    return '$bytes B';
  }

  if (bytes &lt; 1024 * 1024) {
    return '${(bytes / 1024).toStringAsFixed(2)} KB';
  }

  if (bytes &lt; 1024 * 1024 * 1024) {
    return '${(bytes / (1024 * 1024)).toStringAsFixed(2)} MB';
  }

  return '${(bytes / (1024 * 1024 * 1024)).toStringAsFixed(2)} GB';
}
</code></pre><hr><h1>How Media Information Is Determined</h1><p>Nyx Converter uses FFprobe to inspect the media file.</p><p>The general process is:</p><pre><code class="language-text">Media file
    │
    ▼
   FFprobe
    │
    ├── Container / format
    │
    ├── Video streams
    │      ├── Codec
    │      ├── Width
    │      ├── Height
    │      ├── FPS
    │      └── Bitrate
    │
    └── Audio streams
           ├── Codec
           ├── Bitrate
           ├── Sample rate
           └── Channels
                │
                ▼
          NyxMediaInfo
                │
                ├── extension
                ├── mediaType
                └── mimeType
</code></pre><p>The media type is determined from the streams rather than being permanently associated with the container.</p><p>This allows containers that support multiple kinds of media to be handled correctly.</p><p>For example:</p><pre><code class="language-text">                    OGG
                     │
             ┌───────┴───────┐
             │               │
          Audio             Video
             │               │
             ▼               ▼
      NyxMediaType.audio  NyxMediaType.video
             │               │
             ▼               ▼
        audio/ogg         video/ogg
</code></pre></body></html>