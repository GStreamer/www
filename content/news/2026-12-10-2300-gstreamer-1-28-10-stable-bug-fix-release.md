---
title: "GStreamer 1.28.10 stable bug fix release"
date: 2026-12-10T23:00:00Z
version: "1.28.10"
tags: [release]
---

The GStreamer team is pleased to announce another bug fix release
in the new stable 1.28 release series of your favourite cross-platform
multimedia framework!

This release only contains bug fixes as well as a number of
[security fixes](/security/). It should be safe to update
from 1.28.x, and we recommend you do so at your earliest convenience.

**Highlighted bugfixes:**

 - Various [security fixes](/security/) and playback fixes
 - Fix gapless loop with matroskademux and other QoS enabled demuxers
 - audioconvert: Fix positioned to unpositioned conversion with matching channel count
 - glcolorconvert: fix incorrect alpha with 10-bit WebM/VP9 files
 - matroskademux: Repair empty FLAC metadata blocks at the end of CodecPrivate (fixing regression)
 - qt6/qml6 crash fix and other stability improvements
 - videoflip: Fix passthrough not working by default
 - applemedia fixes for macOS 27.3+
 - av1enc: respect libaom 64 threads limit
 - cuda: fix race conditions in cuda memory handling, plus various cudaconvert fixes and improvements
 - dtlsenc regression fix
 - faac: support build against faac >= 3.0
 - spandsp: support build against spandsp 3
 - Fragmented MP4 muxer fixes
 - rtp: Add H.263+ RTP payloader/depayloader in Rust
 - rtpsmpte291depay: Preserve PTS on all ANC packets from the same RTP packet
 - speechmatics: expose replacements property and fix disconnection issues in transcriber
 - webrtcsink: fix race when a new session is created while shutting down
 - webrtcsink: add support for x265enc and improve H.265 level/tier negotiation
 - Python bindings improvements and a regression fix
 - Various bug fixes, build fixes, memory leak fixes, and other stability and reliability improvements

See the [GStreamer 1.28.10 release notes](/releases/1.28/#1.28.10)
for more details.

Binaries for Android, iOS, Mac OS X and Windows will be available shortly and
will be published on the [Downloads page](/download/).
