# Windows recording prototype

## Tested scope

The test used a synthetic page with button-driven visual state changes, a scrollable panel, and generated 440 Hz and 880 Hz tones. The verified combination was a connected Chrome extension for page interaction and a separate local Windows recorder for video and system sound. The extension exposed the page URL, title, accessibility state, and screenshots, and supported clicking and scrolling. A follow-up edit demonstrated timed captions on the verified recording.

The subsequent [pilot and packaged skill trials](pilot-validation.md) exercised silent MP4s assembled from live browser frames and continuous Chrome tab capture with audio through navigation. This document covers the earlier continuous Windows window-capture fixture with system-output sound.

## What happened

| Attempt | Observation | Consequence |
| --- | --- | --- |
| Native browser window control | The tool could not reliably resolve the current URL. | The Chrome extension provided a verified browser-control route. The native URL-detection issue remained unresolved. |
| Initial speaker loopback | Windows detected a loopback endpoint and the page reported playing tones, but the output WAV contained zero samples. | A successful endpoint lookup and page playback indicator are insufficient evidence of native audio capture. |
| Controlled audio diagnosis | Known local playback was captured from the matched loopback endpoint. The browser tab was inactive and extension-muted. | The tool could inspect but could not change those properties. The user selected and unmuted the intended tab, and a fresh query confirmed its state. |
| GDI window capture with audio | The combined MP4 decoded and contained both tones. The picture was black apart from cursor movement. | Reject this result as browser video evidence. Validate visible content and meaningful changes independently of audio and decoding. |
| Windows Graphics Capture window-only smoke test | A three-second clip showed the intended page in an inspected frame. | The same window-only capture method was used for the combined run. |
| Windows Graphics Capture with loopback | The combined MP4 showed the expected button and scroll changes, contained both tones, and decoded successfully. | Window-scoped video with simultaneous system-output audio works in this tested configuration. |
| Timed acceptance captions | The edited MP4 showed ten timed captions across five checks and preserved the original audio. | Caption rendering and review were demonstrated on this fixture. |

A full-display attempt was blocked before capture because it could include unrelated private windows. The successful route targets a single window and has no monitor fallback.

## Capture method

1. Use the browser connection to confirm the target page and the state of the intended tab. For an audio check, verify the tab is active and unmuted. If a tool cannot change either property, use an authorized manual activation or unmute when needed and recheck the state.
2. Resolve the exact visible window title to a unique Windows window handle. Capture that window through Windows Graphics Capture. The prototype fails on a missing or ambiguous target and stops if the window closes, changes title, or changes capture dimensions. Check an initial frame for visible browser content before recording the full interaction sequence.
3. For audio, pair the current WASAPI output with its speaker loopback endpoint. Start a silent render stream to keep loopback callbacks active during otherwise silent intervals. Confirm the recorder receives actual audio samples. Loopback records the endpoint mix, including other audio sent to that endpoint. The prototype used no microphone. Isolate or silence unrelated audio before recording.
4. Start the recorder before interactions. The prototype encodes window frames at a fixed cadence, duplicating the latest frame during static periods. It records audio first, tracks both start times with a monotonic clock, and trims the leading audio to align it with the video. FFmpeg muxes H.264 video and AAC audio to MP4. The prototype stops on its stop marker or a 120-second safety cap.
5. Wait for finalization before verification. The successful synthetic run stopped its temporary page server after testing.

The local fixture included a page, a window-capture module, a combined recorder, endpoint and audio diagnostics, and a verifier. The tested dependency list recorded `imageio-ffmpeg 0.8.1`, `PyAudioWPatch 0.2.12.9`, `windows-capture 2.0.1`, `opencv-python 5.0.0.93`, and `numpy 2.3.5`. The verifier also imports Pillow, which was absent from the recorded dependency list. The original tool installation encountered restricted network and read access. A clean setup and complete dependency manifest remain to be validated.

## Source recording verification and observed results

- **Streams and decoding.** The successful file was 43.87 seconds, 1366 × 720 at 15 fps, with H.264 video and 48 kHz stereo AAC. The recorder wrote 658 frames and received 435 changing frames. Both streams decoded fully without error.
- **Visible content and changes.** All 44 one-second samples showed visible content. Broad changes around 27 and 32 seconds affected about 17% of pixels. The verifier sampled downscaled grayscale frames and checked sustained nonblack content and spatially broad changes to reduce false positives from cursor movement. Its synthetic settings treated a frame as visible if at least 1% of its pixels exceeded intensity 12 and required that in at least 80% of samples. It treated a transition as substantive when at least 1.5% of pixels changed by more than 16 intensity levels and the mean absolute difference reached 0.5. These thresholds describe the prototype fixture and need calibration for other UIs.
- **Audio.** The verifier decoded the audio, checked for signal, and ran a frequency check on half-second windows. It detected 440 Hz around 11.5–16.5 seconds and 880 Hz around 16.5–22 seconds. This frequency test applies to the synthetic fixture. For application QA, assess sound against the criterion and the intended recording configuration.
- **Manual visual review.** Extracted frames around 18 and 28 seconds showed the expected visual stage and the scrolled page. Automated nonblack and motion checks support this review. Inspect the actual content to verify it represents the intended actions and states.

## Timed caption prototype

1. Review source frames and the audio verification results to establish caption timing. Introduce each check shortly before or at its action and show the result after the supporting evidence. Identify checks performed after recording, such as full decoding, as playback checks.
2. Write timed, styled subtitles in an Advanced SubStation Alpha (ASS) file. The fixture had two captions for each of five checks covering window capture, system sound, button response, scrolling, and MP4 playback. All five results were Passed. The system-sound check started before the button check, and its result appeared later because the tones were still playing.
3. Export a separate captioned MP4. The tested FFmpeg edit added a 124 px dark band below the 1366 × 720 browser image, yielding a 1366 × 844 frame with the full source image visible. The ASS filter rendered short, high-contrast text with a labeled result, and the export re-encoded the video while copying the encoded audio stream.
4. Inspect a rendered frame from each of the ten caption intervals for timing, placement, readability, and visible evidence. The edited MP4 completed full video and audio decoding with zero errors. SHA-256 hashes of the encoded audio streams matched between the source and edited files.

## Validation still needed

- Keep capture attached to the intended window during routine navigation that changes its title or dimensions. Confirm handling of popups, separate windows, and browser tab switches.
- Run continuous recording across several features with unique evidence paths, bounded resource use, reliable stopping and cleanup, and explicit behavior for recording failures or longer tests. The local prototype used fixed artifact names, buffered audio in memory, and applied a fixed duration cap.
- Verify video-only and JPG-only runs, and integrate continuous capture into a live trial with a criterion that requires audible feedback. The live pilot verified JPEG encoding and silent sampled MP4s.
- Verify mixed-status captions on continuous recordings and check long or overlapping messages and readability at representative playback sizes. The sampled pilot videos already exercised Passed, Failed, and Incomplete captions.
- Validate the matched endpoint when the test environment uses other audio configurations, and verify the recording approach on each supported platform. Keep captured test artifacts and diagnostics in the authorized environment.
