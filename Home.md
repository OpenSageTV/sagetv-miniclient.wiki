## What is the Android MiniClient?

The Android MiniClient is an Android App that does it's best to emulate an HD300.  In terms of the UI experience it should look and feel like the HD300 extender.

The Android MiniClient has 2 built-in video players, each with pros and cons.  The default player is IJKPlayer and it is capable of playing back almost any video format, since it is based on ffmpeg.  The MiniClient also supports ExoPlayer which is decent player, fast and lightweight, but it struggles on certain file formats.

## Android MiniClient vs HD300 vs Full Client

Feature | Android | HD300<sup>1</sup> | Full Client<sup>2</sup>
--------| :---: | :---: | :---:
DVD Playback            | N | Y | Y
BluRay Playback         | N | Y | Y
Comskip                 | Y | Y | Y
Placeshifting           | Y | Y | Y 
Native Output Switching | N<sup>3</sup> | Y | N
SRT Subtitles           | Y | Y | Y 
CC (Embedded captions)  | N | Y | N 
H.264                   | Y<sup>4</sup> | Y | Y<sup>8</sup>
H.265                   | Y<sup>4</sup> | N | Y<sup>8</sup>
H.262 (MPEG2)           | Y<sup>4</sup> | Y | Y<sup>8</sup>
MPEG2TS                 | Y | Y | Y
MPEG2PS                 | Y | Y | Y
IR Remote Support       | N<sup>5</sup> | Y | Y<sup>6</sup>
Audio Pass-through      | Y<sup>7</sup> | Y | Y

**Notes**
* <sup>1</sup> Includes HD300 and other Extenders
* <sup>2</sup> Full Client is only available on Windows
* <sup>3</sup> Native output switching not likely to happen on Android, ever.
* <sup>4</sup> Performance dependent on whether your device has hardware decoder support
* <sup>5</sup> Android TV boxes use their own remote, but you can hook up a FLIRC to support other IR based remotes
* <sup>6</sup> Requires additional hardware for IR support
* <sup>7</sup> Audio Pass-Through available when using ExoPlayer player.  IJKPlayer does not support it.
* <sup>8</sup> Requires Windows Codecs.  Performance based on hardware/software codec support.

## Configuring Subtitles with OpenDCT/HDHomeRunPrime

To enable subtitles do this in OPENDCT properties make sure to shutdown opendct first.

`consumer.ffmpeg.ccextractor_all_streams=true`

Once you enable cc to true you need to set the settings below and save.

`consumer.ffmpeg.upload_id_enabled=false`
`consumer.raw.upload_id_enabled=false`



