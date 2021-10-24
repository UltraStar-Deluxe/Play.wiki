# Adding songs

- Copy files manually to one of your configured song folders

or 

- Use the in-game download feature to let UltraStar Play download and unpack a `tar` archive

# Finding Songs

Archives that can be downloaded in-game (Settings > Game > Download):
- https://42.usplay.net/ultrastar-songs-cc.tar (Creative Commons licensed songs)

Other song repositories:
- UltraStar Database: https://usdb.eu/
- UltraStar-es (has also non-spanish songs): https://ultrastar-es.org/en/canciones
- Index of all UltraStar songs available in several databases (as of 2017): https://usdb.hehoe.de/
- Performous: http://performous.org/songs
- USDB (txt files only): http://usdb.animux.de/
- UltraStar Altervista (italian): http://ultrastar.altervista.org/

Performous comes with a tool that can be used for extracting your SingStar DVDs: [SingStar ripper](https://github.com/performous/performous/wiki/SingStar-ripper)

# Creating Songs
UltraStar Play has an [integrated song editor](https://github.com/UltraStar-Deluxe/Play/wiki/Song-Editor).

There are also various other tools, for example:
- [UltraStar Creator](https://sourceforge.net/projects/usc/)
- [Performous Composer](http://performous.org/composer)
- [Yass](https://yass-along.com/)
- [UltraTools](https://sourceforge.net/projects/ultratools/)

# Supported Song Formats
UltraStar Play at the moment supports songs in **UltraStar txt** format only. This is a simple song format and there are thousands of already created songs.

The UltraStar txt files should be encoded in **UTF-8**.

You can find details about the format [here](https://thebrickyblog.wordpress.com/2011/01/27/ultrastar-txt-files-in-more-depth/) and [here](https://github.com/performous/performous/wiki/Ultrastar-.txt-Tags).

## Supported Media Formats
Best results are achieved using **ogg** for audio and **mp4** (h264) for video.

For details and other supported formats that might work on your system see [here](https://github.com/UltraStar-Deluxe/Play/wiki/Converting-Song-Media-Files).

## Limitations

UltraStar Play at the moment does not support

- the P3 notation to specify lyrics for player 1 and player 2 at the same time. As a workaround, you can copy these parts of your song and use blocks for P1 and P2 respectively.
- the (rarely used) `#RELATIVE` tag. This tag changes the semantics of time notation in the file.

There are plans to remove the 2 player limitation of the UltraStar txt format. For details see [here](https://github.com/performous/performous/issues/235#issuecomment-572979796).
