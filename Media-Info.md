<html><head></head><body><p>The <code>getMediaInfo</code> API reads detailed information from an audio or video file.</p><p>It can be used to determine:</p><ul><li><p>File name</p></li><li><p>Media format</p></li><li><p>Duration</p></li><li><p>File size</p></li><li><p>Whether the file contains video</p></li><li><p>Whether the file contains audio</p></li><li><p>Video codec</p></li><li><p>Video resolution</p></li><li><p>Frames per second</p></li><li><p>Video bitrate</p></li><li><p>Audio codec</p></li><li><p>Audio bitrate</p></li><li><p>Audio sample rate</p></li><li><p>Audio channel count</p></li></ul><hr><h2>Usage</h2><pre><code class="language-dart">final NyxMediaInfo info = await NyxConverter.getMediaInfo(
  '/path/to/media.mp4',
);
</code></pre><hr><h1>NyxMediaInfo</h1><p><code>getMediaInfo</code> returns a <code>NyxMediaInfo</code> object.</p><pre><code class="language-dart">class NyxMediaInfo {
  final String fileName;
  final String? format;
  final Duration? duration;
  final int? size;
  final bool hasVideo;
  final bool hasAudio;
  final NyxVideoInfo? video;
  final NyxAudioInfo? audio;

  const NyxMediaInfo({
    required this.fileName,
    this.format,
    this.duration,
    this.size,
    required this.hasVideo,
    required this.hasAudio,
    this.video,
    this.audio,
  });
}
</code></pre><h2>Properties</h2>
Property | Type | Description
-- | -- | --
fileName | String | Name of the media file
format | String? | Detected media/container format
duration | Duration? | Total media duration
size | int? | File size in bytes
hasVideo | bool | Whether the file contains a video stream
hasAudio | bool | Whether the file contains an audio stream
video | NyxVideoInfo? | Video stream information
audio | NyxAudioInfo? | Audio stream information

<h2>Example</h2><pre><code class="language-dart">final info = await NyxConverter.getMediaInfo(
  '/path/to/audio.mp3',
);

if (info.audio != null) {
  final audio = info.audio!;

  print('Audio codec: ${audio.codec}');
  print('Audio bitrate: ${audio.bitrate}');
  print('Sample rate: ${audio.sampleRate} Hz');
  print('Channels: ${audio.channels}');
}
</code></pre><hr><h1>Complete Example</h1><pre><code class="language-dart">final info = await NyxConverter.getMediaInfo(
  '/path/to/media.mp4',
);

print('========== MEDIA INFO ==========');

print('File name: ${info.fileName}');
print('Format: ${info.format}');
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
</code></pre><p>returns:</p><pre><code class="language-dart">false
</code></pre><p>and:</p><pre><code class="language-dart">info.video
</code></pre><p>will normally be:</p><pre><code class="language-dart">null
</code></pre><p>Audio information can be accessed through:</p><pre><code class="language-dart">info.audio
</code></pre><hr><h1>Video Files Without Audio</h1><p>For a video file without an audio stream:</p><pre><code class="language-dart">info.hasAudio
</code></pre><p>returns:</p><pre><code class="language-dart">false
</code></pre><p>and:</p><pre><code class="language-dart">info.audio
</code></pre><p>will normally be:</p><pre><code class="language-dart">null
</code></pre><hr><h1>Nullable Properties</h1><p>Some media formats may not provide all metadata.</p><p>For this reason, many properties are nullable:</p><pre><code class="language-dart">String?
int?
double?
Duration?
</code></pre><p>Always handle nullable values when displaying information:</p><pre><code class="language-dart">Text(info.format ?? 'Unknown');
</code></pre><pre><code class="language-dart">Text('${info.video?.width ?? 0}x${info.video?.height ?? 0}');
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