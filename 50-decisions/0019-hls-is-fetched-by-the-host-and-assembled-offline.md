---
title: 0019. HLS is fetched by the host and assembled offline by ffmpeg
status: accepted
updated: 2026-12-18
---

# 0019. HLS is fetched by the host and assembled offline by ffmpeg

## Context

Many sources serve video as HLS: a playlist of short segments, sometimes encrypted with AES-128, sometimes in fMP4 with an initialisation segment. The host handles such streams itself, so that plugins only point at them ([plugin-contract.md](../10-architecture/plugin-contract.md#downloads-ctxdownloads)).

Every download goes through the plugin's session and its filter, so that a download is no way around the plugin's permissions ([system-overview.md](../10-architecture/system-overview.md#rules-every-part-keeps)). ffmpeg can download HLS on its own, given a link. DASH describes its streams in XML, and the main process has no XML parser.

## Decision

- **The host reads a playlist only to find what to fetch**: every segment, key and initialisation segment. It fetches all of them through the plugin's session and its filter.
- **ffmpeg assembles the result offline**, from a copy of the playlist rewritten to point at the local files, with network access turned off. Decryption, fMP4 and joining the segments are ffmpeg's work.
- **The plugin chooses the variant.** A download request points at a media playlist; choosing among the variants of a master playlist is up to the plugin, which can read it through `ctx.http`.
- **Only recorded streams.** Live streams are not supported.
- **DASH is not supported yet.** Its parser is chosen when it is needed.

## Alternatives considered

- **Handing ffmpeg the playlist's link.** Rejected: ffmpeg's requests would go around the plugin's session and its filter. They would carry none of the session's cookies, and could reach sites the plugin did not declare.
- **Decrypting and joining segments in the host.** Rejected: ffmpeg already does it, for every variant of the format.
- **DASH from the start.** Deferred: it needs an XML parser in the main process, and no plugin of the first stage needs it.

## Consequences

- Segments are on disk before they are assembled, so a download briefly needs about twice its size in free space.
- Progress is the share of segments fetched, then the assembly.
- The host's playlist reading stays small: it only has to find addresses.
