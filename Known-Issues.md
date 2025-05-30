Known issues in v1.5.1-beta6

- [Installation](#installation)
  - [File permissions on macOS](#file-permissions-on-macos)
- [UltraStar Songs](#ultrastar-songs)
  - [Encoding of non-English characters](#encoding-of-non-english-characters)
  - [Media file formats](#media-file-formats)
- [Song Editor](#song-editor)
  - [Companion App in Song Editor](#companion-app-in-song-editor)

## Installation

### File permissions on macOS
- There is a known issue (#249, #256) with file permissions on macOS. To fix it, see the [wiki](https://github.com/UltraStar-Deluxe/Play/wiki/Download-and-Install#installation---macos).

## UltraStar Songs

### Encoding of non-English characters 
- Songs files with non-English characters may have issues when not in a Unicode encoding.
    - To fix this, please save the `txt` files of your songs in UTF-8 encoding.

### Media file formats
- `mp4` files are not supported on Linux. However, you can use `webm` respectively `vp8` video files as alternative.
- `mp3` files with variable bit rate are out of sync after doing `skip to next lyrics`.
    - This is because of a Unity bug that is currently being worked on by the Unity team. 

## Song Editor

### Companion App in Song Editor
- Note recording in the song editor does not yet work together with the Companion App. Use a regular microphone instead.
