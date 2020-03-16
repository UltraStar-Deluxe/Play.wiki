## Supported Formats

UltraStar Play relies on the [Unity 2D framework](https://unity.com/solutions/2d) for reading and playing media files. The Unity framework targets various different classes of devices including windows, linux, macOS, iOS and Android for phones + tablets + TV, and also gaming consoles like Sony PlayStation and Microsoft Xbox. These various platforms offer different support for efficient and hardware accelerated media playback. Unfortunately, this results in a very limited amount of supported file formats, codecs and encodings for audio and video files if the game targets all those different devices.

Thus, we suggest using these formats and encodings for media files which are to be used by UltraStar Play:
* audio: **ogg vorbis** or wav or aac or mp3 (CBR)
* video: **h264 mp4** or webm or vp8

Depending on what media codec packs are installed on the system running UltraStar Play, more formats might be supported, but are not suitable for sharing or selling song packs with others. h265 encoded video is supported by the Unity framework, but nowadays many devices still don't support accelerated playback of this encoding, thus, use at your own risk.

Details about what formats are supported by the Unity framework runtime can be found [here](https://docs.unity3d.com/Manual/VideoSources-FileCompatibility.html#CompatibilityWithTargetPlatforms).

## Encoding Hints

In general, the limited media file formats support should not be a problem for various communities which are currently using UltraStar Deluxe, Vocaluxe or Performous. The general workflow for preparing songs before sharing them might change a bit: start with audio files with best available original audio quality and avoid converting the audio files. Every time you convert an audio file to some not lossless format, you reduce the audio file quality. If you have to convert them (for example because YASS does not support OGG or flac - %TODO: check this%), use a high target bits per second rate / quality, thus reducing loss of audio quality while converting. The best would be to only use some lossless audio file format while working/cutting on the song files, creating ultrastar txt files and so on; and then just once before publishing the song pack, convert all the audio files to (for example, whatever you desire) 192Kb/s cbr (coded bit rate) ogg vorbis.

## Tools for Conversion

An easy to use tool for converting media files is [FFmpegYAG](https://sourceforge.net/projects/ffmpegyag/). It is based on the free and open source ffmpeg library, which supports almost all common formats, supports cutting video and audio files, supports separation of video and audio streams from video files, and is quite fast.

An easy to use tool for converting audio files is [fre:ac](https://freac.org). It can convert all audio files in a folder structure to another format while retaining the folder structure. This makes it easy to convert MP3 files to Ogg files and vice versa.

## Changing the UltraStar Song txt File

After the media files have been converted, they must be referenced in the UltraStar song txt file. For example, you might need to change the `#MP3` tag to point to an Ogg file. Thus `#MP3:My-Cool-Song.mp3` becomes `#MP3:My-Cool-Song.ogg`. Note that the tag is still called `#MP3` even for non-mp3 files.