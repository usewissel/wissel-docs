---
title: 0023. The host ships its own minimal build of ffmpeg, under the LGPL
status: accepted
updated: 2026-12-30
---

# 0023. The host ships its own minimal build of ffmpeg, under the LGPL

## Context

The host puts the streams of a download together with ffmpeg: a video track and an audio track into one file, and the segments of an HLS stream ([ADR-0019](0019-hls-is-fetched-by-the-host-and-assembled-offline.md)). It writes into the result, too, the tags and the cover a plugin gives, into MP3 and MPEG-4 audio among others ([plugin-contract.md](../10-architecture/plugin-contract.md#tags-and-a-cover)). It copies the streams as they are and re-encodes nothing, so it needs no encoder. What ffmpeg reads comes from the sites of plugins, and so from whoever wrote a plugin, and it runs with the user's rights.

ffmpeg probes its inputs before it copies them, and wherever it has a decoder for a stream it decodes the first frames to learn what the container does not say. A decoder in the build thus parses site bytes even when nothing is re-encoded.

Every ready-made build for macOS is under the GPL and carries network protocols and hundreds of decoders: `ffmpeg-static` on npm, which had not been updated for a year, evermeet.cx, for Intel alone, and Martin Riedl's builds. BtbN's builds come under the LGPL too, but for Linux and Windows only. The developer's Mac had no ffmpeg, and Homebrew was not to be required.

## Decision

The host ships ffmpeg built by a script of its own, `apps/desktop/scripts/build-ffmpeg.sh` (`npm run build:ffmpeg`), from a release of ffmpeg.org pinned by its SHA-256, under the LGPL.

- **Nothing but remuxing local files.** The build starts from `--disable-everything` and enables only the demuxers, muxers, parsers and bitstream filters of the containers the host reads and writes: MP4, MPEG-4 audio, QuickTime, Matroska, WebM, MPEG-TS and MP3, and raw AAC, AC-3 and E-AC-3, which it reads alone, and the image files of covers, which `image2` reads whole, as one packet, with no parser. It has no encoder, no network code (`--disable-network`), no protocol but `file` and `pipe`, the latter for its progress alone, and nothing it would find on the system linked in (`--disable-autodetect`), on macOS not even the system's frameworks.
- **A decoder only where a container cannot be written correctly without it.** Some parameters of a stream ffmpeg learns only by decoding it. A decoder is built in when a container cannot be written correctly without what it tells, and left out when the host can do without it by how it downloads. Two are built in:
  - AAC: its parser does not trust the sample rate and channels of an ADTS header, since HE-AAC may misstate them, so AAC in MPEG-TS and raw ADTS cannot be written into any container without the decoder;
  - VP9: MP4 records its bit depth and chroma subsampling, which only the decoder gives, so VP9 into MP4, VP9 that came in MP4 included, comes out without them as a broken file, while ffmpeg exits with 0.

  JPEG and PNG need none, though every muxer the host uses but MPEG-TS's writes no picture whose size it is not told (`dimensions not set`): the host reads the size of a cover from its header, as it reads that of a thumbnail, hands it to ffmpeg (`-video_size`), and has the cover written as its bytes are. A picture that comes inside a downloaded file, such as the cover of an MP3 or an M4A, has no size ffmpeg knows without decoding it, so the host takes none of them.

  H.264 and HEVC need none: their parsers give what MP4 and Matroska record when ffmpeg reads a stream as a file, and only ffmpeg's HLS demuxer, which the host does without, needs their decoders. AV1 needs none: its configuration comes with the stream.

- **The script checks its build:** the SHA-256 of the release; that `-protocols` lists `file` and `pipe` alone; that `-L` tells the LGPL. It does not build again while `BUILD.txt`, which names the release and the flags, matches.
- **One place for it.** The build lives outside git in `apps/desktop/vendor/ffmpeg/<platform>-<arch>/`, with the LGPL's text and `BUILD.txt`. electron-builder copies it into the packaged app's resources, and `build:unpack` builds it first, so that a packaged app never lacks it unnoticed. The host runs it from there alone, never from `PATH`.

## Alternatives considered

- **A ready-made build.** Rejected: every one for macOS is under the GPL, tens of megabytes, with network protocols and hundreds of decoders that ffmpeg runs on site bytes while it probes them. The host's own build is 3.7 MB and takes about 30 seconds on an M1 Pro, with nothing but the system's compiler.
- **ffmpeg from `PATH`, installed by the user.** Rejected: the people Wissel is built for do not install command-line tools, and a run from source would quietly take a GPL build with network code from Homebrew.
- **No decoder at all.** Rejected: AAC in MPEG-TS, raw ADTS and VP9 into MP4 could not be written. This was tried on Apple's HLS samples, WebM files from Wikimedia Commons and FATE's AV1 test vectors, each result decoded in full by a complete build of ffmpeg.
- **The decoders of JPEG and PNG**, so that ffmpeg would size the pictures inside downloaded files and carry them into the result. Rejected: two more parsers of site bytes, PNG's with zlib, which the build links none of, only to keep a source's picture where a plugin gives tags alone; a plugin that wants a picture in its file gives a cover.
- **The decoders of H.264 and HEVC as well**, which ffmpeg's HLS demuxer needs to read MPEG-TS segments. Rejected together with that demuxer ([ADR-0019](0019-hls-is-fetched-by-the-host-and-assembled-offline.md)): they are the largest parsers of site bytes a build could carry.

## Consequences

- Of the bytes sites send, ffmpeg parses containers and streams with its demuxers and parsers, and runs two decoders on the first frames while it probes. Having no network code keeps ffmpeg from being told to fetch anything, not code that exploits a bug in it from opening a connection: only the system's sandbox would stop that, and one is to come before the first public release.
- A file put together carries none of the pictures its streams come with; its only picture is the cover a plugin gives.
- A container or codec outside the build is refused by ffmpeg, and the item fails; taking one in is a change to the script and to this record.
- The build is made per platform and architecture, so far for macOS on Apple silicon alone. Builds for Intel, Linux and Windows, their build in CI with a cache, and what the LGPL asks — its text, and the source of the release with the flags it was built with, shipped with the app or its release, and a line in its "About" — come with packaging, as does checking the release's signature: the SHA-256 the script pins was taken from a download over HTTPS.
- A run from source needs `npm run build:ffmpeg` once; until then, an item that needs ffmpeg fails, telling where ffmpeg was looked for.
