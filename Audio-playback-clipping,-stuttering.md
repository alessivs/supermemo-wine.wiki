## Problem description

- On some configurations, short MP3 files (typically under a second in length) do not play fully when loaded in the Sound registry or a Sound component.
- On some configurations, playback of MP3 files presents stuttering. 

## Solution

The following two approaches have been known to alleviate the issue (separately, or together).

### Install a 32-bit `gstreamer` library to handle MP3.

Do not alter the Wine prefix in any way.

In **Arch Linux**, install the package [`lib32-gst-plugins-good`](https://www.archlinux.org/packages/multilib/x86_64/lib32-gst-plugins-good/). This provides `/usr/lib32/gstreamer-1.0/libgstmpg123.so` which takes charge of decoding the MP3.

### Install native DLLs provided by the Winetricks verb `quartz`.

This approach overrides _builtin_ DLLs (i.e. shipped with Wine) routing audio with _native_ DLLs (i.e. provided by Windows components or applications). Run the following command in the same Wine prefix for SuperMemo:

`env WINEPREFIX=[path to wine prefix] winetricks quartz`

**Hypothesis**. Even with the proper GST library, the MCI drivers provided by Wine have trouble with sub-second MP3 playback, particularly when seeking. The problem may lie [around here](https://source.winehq.org/git/wine.git/blob/master:/dlls/mciqtz32/mciqtz.c).