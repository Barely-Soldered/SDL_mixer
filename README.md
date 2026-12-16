> **Modified copy.** This is a modified copy of SDL_mixer 3.2.6, maintained by Barely Soldered at https://github.com/Barely-Soldered/SDL_mixer (tag release-3.2.6-bs.1) for its own projects: rebuilt for meson alone, with platforms and components it does not use removed and the tree restructured. It is not the original software, which is at https://github.com/libsdl-org/SDL_mixer. The licence is unchanged; see LICENSE.txt.


# SDL_mixer 3.0

This is an audio management library. It provides decoding of many popular audio
file formats, mixing, various DSP processing effects and positional audio.

Audio data can be preloaded, or streamed on-the-fly into the mixer.

SDL3_mixer supports multiple audio devices, and can even mix to a memory buffer
instead of feeding audio hardware in real time.

SDL3_mixer is a complete redesign, rewritten almost from scratch to address
deficiencies in SDL2_mixer. The API is completely different and, in our
opinion, a significant improvement in power and ease of use. Please refer to
docs/README-migration.md for details on how to migrate your program to the new
API.

This is designed as a convenience library for loading audio from trusted sources.
Crashes or other issues with invalid content should not be considered security issues.
If you want to load arbitrary audio you should use an audio loading library designed
with security in mind.

The latest version of this library is available from GitHub:
https://github.com/libsdl-org/SDL_mixer/releases

Installation instructions and a quick introduction is available in
[INSTALL.md](INSTALL.md)

This library is distributed under the terms of the zlib license,
available in [LICENSE.txt](LICENSE.txt).

Enjoy!

Sam Lantinga (slouken@libsdl.org)
