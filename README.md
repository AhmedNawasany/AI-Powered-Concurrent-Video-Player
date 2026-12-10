# AI-Powered Concurrent Video Player

**Java · JavaFX · Spring Boot · Concurrent programming · AI integration**

An undergraduate software engineering project exploring how a desktop media player can generate and display AI-powered captions while keeping playback responsive. The system combines a concurrent video-processing pipeline with a separate speech-to-text REST service.

## Architecture

![System architecture showing independent playback and subtitle processing paths](figures/system_architecture.png)

The playback path and subtitle request path operate independently: video playback does not wait for a transcription response.

## Technical highlights

| Component | Implementation |
| --- | --- |
| Media decoding | Dedicated, serial FFmpeg decoder thread for native decoding and seek operations |
| Frame processing | Five effect workers; ordered effects within each frame; `CompletableFuture` results |
| Backpressure | Maximum eight unfinished frames per active playback generation; bounded worker queue |
| Presentation | Ordered frame buffer, generation checks after seeking, JavaFX rendering and timestamp-based scheduling |
| Subtitle processing | Background virtual thread, asynchronous HTTP requests, timestamped caption formatting |
| Backend | Spring Boot REST service integrating OpenAI Whisper (`whisper-1`) |
| Cache | SHA-256 content fingerprint, 32-entry in-memory LRU cache, shared in-flight requests for identical uploads |
| Reliability | Bounded retries for recoverable failures, media-loss detection, frame/resource ownership and cleanup |

## How the system works

1. A dedicated decoder obtains frames from the media. Independent frames enter a bounded processing pipeline, where worker-local effect processors apply the requested effects in order.
2. Results are buffered in sequence before presentation. Generation identifiers prevent stale frames from an earlier seek or playback session appearing in the current one.
3. When captions are enabled, a separate task prepares the media. Files larger than 24 MB are converted to 16 kHz mono FLAC; the prepared upload must still fit the client size limit.
4. The client sends the media to the local Spring Boot subtitle endpoint. On a cache miss, the server requests word and segment timestamps from Whisper; on a cache hit, it reuses the existing transcript.
5. The player converts the timed response into caption cues and overlays them in the frame-effects pipeline. Captions can be toggled during playback, and seeking does not require a new transcription for the current media.

## Engineering decisions

- **Parallelism with bounded work:** a fixed worker pool improves throughput without allowing an unbounded number of native image buffers to accumulate.
- **Ordering and ownership:** generation checks, a sequence buffer and explicit frame ownership help prevent stale presentation and resource leaks.
- **Content-based caching:** hashing uploaded bytes rather than filenames enables reuse across renamed files and different storage locations. Simultaneous identical requests share one transcription operation.
- **Graceful degradation:** playback continues while subtitles load or recoverable network failures occur. The client retries with bounded backoff, and a local server profile enables deterministic testing without cloud calls.

## Verification and observed results

These are documented development results, not newly executed benchmarks.

| Check | Documented result |
| --- | --- |
| Player tests (Assignment 3 TITAN V2 checkpoint) | 126/126 JUnit tests passed |
| Subtitle server tests (21 November 2026) | 32/32 JUnit tests passed |
| External Assignment 3 feature checks (TITAN V2) | 14/16 verified |
| Large-file audio preparation | 151 MB MP4 converted to approximately 3.56 MB FLAC in a documented local example |
| Network interruption | Cached captions reused with local server running; an uncached recording obtained captions after reconnection |
| Media removal | USB removal triggered a handled decoder error rather than a fatal application crash |

The previous Assignment 2 implementation also documented a **5.25× processing-only speedup** in a synthetic 24-frame effects comparison, with all 24 pixel checksums matching. This historical benchmark excludes decoding, GUI rendering and audio; it is not a whole-player or final Assignment 3 speedup.

A subsequent scheduling refinement was included in the final player source, but the supplied documentation does not establish a new complete benchmark or test count for that revision.

## Limitations and trade-offs

- Initial transcription needs connectivity to the cloud service and can take time.
- Cached transcripts are process-local and do not survive server restart.
- Exact-content hashes do not reliably match trimmed or shifted excerpts.
- Oversized extracted audio is rejected rather than split into time-based chunks.
- Demanding effects can still cause missed frames; smooth real-time playback is not guaranteed on all hardware.
- The documented external test checkpoint left final-frame timing and excerpt caching unresolved.

## Technologies

Java 25 (player), JavaFX, JavaCV/FFmpeg, Java 21+ (server), Spring Boot, Maven, JUnit, Jackson, HTTP/JSON and OpenAI Whisper.

## Project context and attribution

Developed as part of undergraduate Cloud and Concurrent Programming coursework. The original university starter code and its authors are acknowledged in the submitted project. ChatGPT (OpenAI) provided substantial assistance with implementation, testing, debugging, design discussion and documentation. My work included running builds, reviewing and iterating on the implementation, and conducting local playback, network recovery, cache and USB-removal verification.

This repository is a **project showcase**, not a runnable source-code release. Coursework source, credentials, test media and original submission archives are not included. 
