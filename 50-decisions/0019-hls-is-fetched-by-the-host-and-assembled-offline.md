---
title: 0019. HLS is fetched by the host and assembled offline by ffmpeg
status: accepted
updated: 2026-12-26
---

# 0019. HLS is fetched by the host and assembled offline by ffmpeg

## Context

Many sources serve video as HLS: a playlist of short segments, sometimes encrypted with AES-128, sometimes in fMP4 with an initialisation segment. The host handles such streams itself, so that plugins only point at them ([plugin-contract.md](../10-architecture/plugin-contract.md#downloads-ctxdownloads)).

Every download goes through the plugin's session and its filter, so that a download is no way around the plugin's permissions ([system-overview.md](../10-architecture/system-overview.md#rules-every-part-keeps)). ffmpeg can download HLS on its own, given a link. DASH describes its streams in XML, and the main process has no XML parser.

The host runs a build of ffmpeg of its own, with only what remuxing needs ([ADR-0023](0023-the-host-ships-its-own-minimal-build-of-ffmpeg.md)). Tried on Apple's HLS samples, such a build showed that ffmpeg's HLS demuxer gives the streams it reads no parser: H.264 and HEVC in MPEG-TS segments come through it with no frame size unless their decoders are built in, while the same segments read as a file by the MPEG-TS demuxer get it from the parser. The HLS demuxer is also where a known class of attacks lives: a "segment" that is in fact a playlist has ffmpeg read local files into the result, which ffmpeg 7.1 began to guard against by checking the extensions of segments against what they hold.

## Decision

- **The host reads a playlist only to find what to fetch**: every segment, key and initialisation segment. It fetches all of them through the plugin's session and its filter.
- **The host joins the segments into one file per stream**, as they come: an initialisation segment first for fMP4, then the segments one after another, as MPEG-TS and packed audio are made to be joined. The ID3 tags at the start of each segment of packed audio are cut, since they would break the frames where two segments meet. The host decrypts AES-128 itself, an initialisation segment too when a key comes before its tag, as RFC 8216 has it.
- **ffmpeg assembles the result offline from the joined files**, as it puts the streams of any download together ([ADR-0023](0023-the-host-ships-its-own-minimal-build-of-ffmpeg.md)): it is never given a playlist, and the build has neither its HLS demuxer nor its `crypto` protocol.
- **The plugin chooses the variant.** A download request points at a media playlist; choosing among the variants of a master playlist is up to the plugin, which can read it through `ctx.http`.
- **Only recorded streams.** Live streams are not supported.
- **DASH is not supported yet.** Its parser is chosen when it is needed.

## Alternatives considered

- **Handing ffmpeg the playlist's link.** Rejected: ffmpeg's requests would go around the plugin's session and its filter. They would carry none of the session's cookies, and could reach sites the plugin did not declare.
- **ffmpeg assembling the result from a copy of the playlist rewritten to point at the local files**, decrypting and joining the segments itself. This was the decision until a build of ffmpeg without decoders was tried. Rejected: reading MPEG-TS through the HLS demuxer needs the decoders of H.264 and HEVC in the build, the largest parsers of site bytes it could carry, and keeps the HLS demuxer with its attacks through segments, which a copy of the playlist the host writes does not close, since the segments still come from the plugin's site. yt-dlp downloads HLS the way the host now does.
- **DASH from the start.** Deferred: it needs an XML parser in the main process, and no plugin of the first stage needs it.

## Consequences

- Segments are on disk before they are assembled, so a download briefly needs about twice its size in free space.
- Progress is the share of segments fetched, then the assembly.
- The host's playlist reading stays small: it only has to find addresses. Decrypting AES-128 and joining segments are the host's own code, a few dozen lines on top of the platform's cryptography.
- An audio playlist and a video playlist fetched apart stay in step only by starting together: ffmpeg starts each input at zero, where its HLS demuxer would have read the timestamps of packed audio from their ID3 tags. HLS makes the renditions of a stream start together, so what is lost is less than a frame.
- A playlist whose initialisation segment changes midway cannot be joined into one file, and is refused.
- A video whose frame size changes inside a stream, as an ad of another size between `EXT-X-DISCONTINUITY` tags does, is joined into one track with the change inside it: ffmpeg and the players built on it follow the change, while AVFoundation, and so QuickTime, stops at it. Joining keeps every segment, an ad's included.
