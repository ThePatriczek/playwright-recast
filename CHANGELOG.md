# Changelog

## 0.24.1 (2026-12-28)

### Fixes

- **ElevenLabs default voice** - `ElevenLabsProvider` without a `voice` now speaks as Finley (`fnYMz3F5gMEDGMWcH1ex`) instead of Daniel (`onwK4e9ZLuTAKqWW03F9`). Daniel is one of ElevenLabs' Default voices, which [expire on December 31, 2026](https://elevenlabs.io/docs/help-center/product/voices/my-voices/what-are-default-voices); Finley is the replacement ElevenLabs suggests. A `voice` you set yourself is unchanged, but if it is one of the Default voices, replace it too.

### Upgrade notes

- If you rely on the default voice, the narration will sound different, and lines cached with `cacheDir` are synthesized again.
- Finley is a Voice Library voice, which ElevenLabs offers over the API only on paid plans. On a free plan, set `voice` to one your account can use.

### Documentation

- The ElevenLabs examples and options table used `voiceId` and `modelId`, which the provider ignores, so a copied example spoke with the default voice. They now use `voice` and `model`, and `'daniel'`, which is not a voice ID, is replaced with a real one.

### Validation

- CI: **1116 passed | 11 skipped** across 127 test files. The new voice was not tested against the live ElevenLabs API.

### Acknowledgements

- Thanks to [@aivoicedb-dev](https://github.com/aivoicedb-dev) for the fix ([#67](https://github.com/ThePatriczek/playwright-recast/pull/67)).

## 0.24.0 (2026-12-06)

### Features

- **TTS runs beside the other stages** - the pipeline calls the new optional `TtsProvider.prewarm()` when it starts, and starts synthesis right after the last stage that writes the spoken texts (`subtitles*()`, `textProcessing()`), instead of inside `voiceover()`. `QwenTtsProvider` uses it to load its model while the trace is parsed and the pages are composited. `TtsOptions.signal` stops a synthesis when a later stage fails (all built-in providers honor it).

- **Mouse indicator** - `cursorOverlay({ mouseIndicator })` shows a small mouse icon beside the cursor for a pressed button (left, right, middle, from `mouse.down()` to `up()`, or a `locator.click()` / `page.mouse.click()` `button`) and a wheel turn's direction. Opt-in; `true` shows the right and middle button and the wheel. `inputs`, `size`, colors, `offset`, `minShowMs` configure it.
- **`.keyOverlay()`** - shows key presses as a keycap at the bottom center: shortcuts (`Ctrl + Z`), named keys (`Esc`, `Enter`) and modifiers held over a mouse action (`Alt + drag`, `Shift + click`) by default, never typed text. `inputs`, `labels`, `separator`, `minShowMs`, `position` and the keycap style configure it; above a URL bar on the same edge, at the top with burned-in subtitles.
- **`withMouseIndicator(inputs, body)` / `withKeyOverlay(inputs, body)`** helpers - choose for the interactions in `body` which inputs show (`true`, `false` or a list), over the stage's `inputs`.
- **`zoom(locator, level, { hold: true })`** - keeps a zoom through the silence after its narration, until the next narration starts: a pause stays on the target, and consecutive lines about one area no longer zoom out and back in between them.
- **`urlBar({ rewrite })`** - ordered `{ match, with }` replacements on the shown URL, applied after `stripQuery` and before `redact` (an empty string match is skipped), e.g. a local test server's origin to the production one. A string matches literally, every occurrence; a RegExp replaces like `String.replace()`.

### Fixes

- **Two ripples for a `click()` with `position`** - the marker and the hover used the element's center while the click landed at `position`, so the marker paired with nothing and rendered a second ripple. Both now use `position`; `markClick()` takes it too.
- **Cursor stuck at a drag's start** - a `mouse.move({ steps })` that took seconds (a drag the page redraws per step) counted as an auto-wait, so the cursor stayed at the start and appeared at the end only once the move was done. A pointer move (and a `mouse.click({ steps })`) now travels at its recorded pace, linearly; the cursor stays visible while a button is down, up to a hidden step that may have cut its release; a `mouse.wheel()` shows it at the pointer, also after a `click()` marker.
- **API calls of Playwright Test traces** - the runner's `test.trace` repeats each call under the library's callId; whichever file the zip listed last won, sometimes dropping a call's real method and params (`steps`). The library's event now wins and the runner's adds only its title.
- **Qwen: a line that misses its end of speech no longer stalls the voiceover** - generation was capped only by the model's default of 8192 frames (11 minutes of audio), so one babbling sample held its whole batch for minutes or ran out of GPU memory. The cap now grows with the text (2 s plus 1 s per 6 characters), and a line that reaches it is made again alone, up to three tries, before the sidecar fails naming it.
- **Qwen: the first lines are ready sooner** - texts are synthesized shortest first, so batches pad less, and the sidecar reports each WAV as it is written, so it converts to MP3 (and enters the cache) while the next batch generates.
- **Director: retiming no longer hangs on ffmpeg 8** - a segment with audio padded the sped-up sound with `apad`, which with `atempo` deadlocks ffmpeg 8 when the output limit ends the video. It now pads with a finite silence input.
- **Voice cut out for about a second when the click sounds ended** - the click track was padded with silence in a different format, which broke the file. The click track is now padded during the mix, so its format doesn't matter.

### Validation

- CI: **1116 passed | 11 skipped** across 127 test files. Includes new regression cases for the mouse indicator and key overlay, zoom hold, click-position markers, URL rewrites, the Qwen streaming cap and retry, and the click-track mix padding.

### Acknowledgements

- Thanks to [@Andy2003](https://github.com/Andy2003) for every feature and fix in this release: the input overlays, zoom hold, URL rewrites, the drag-cursor and click-position fixes, the Qwen and director timing fixes, and the click-track mix fix.

## 0.23.0 (2026-10-04)

### Features

- **`recastPageVideos` fixture** (`playwright-recast/helpers`, `base.extend(recastPageVideos)`) - records in the trace which page each of a Playwright Test's videos (`video.webm`, `video-N.webm`) belongs to, so tests recorded with `video: 'on'` get their pages composited. Uses Playwright's client-internal `page._guid`; warns when it is missing.
- **Multi-page recordings** - with the fixture above, or `page@<pageId>.webm` videos from the context option `recordVideo` (Playwright 1.59+), `.parse()` cuts the popups and tabs of the main page's browser context into one video. The page of the most recent action is on screen; a closing page hands back to its opener; pages without actions get no screen time. Each page's recorded size comes from the trace's screencast frames (Chromium; other browsers stay uncropped), so the output is the main page's content without padding. Clicks, cursor, `autoZoom()` and the `highlight()` / `zoom()` / `click()` markers follow the page; markers now record it. Without them the first page's video is used and a warning says why.
- **`.pages({ popup, tab, tabScale, backdrop })`** - popups (smaller than the frame) show over the darkened full-frame page that was on screen before them, and an overlaid tab on it (`'overlay'`, default) or on a plain background (`'replace'`); tabs (frame-filling) switch hard (`'replace'`, default) or shrink over the darkened page (`'overlay'`).
- **`.urlBar({ show, durationMs, stripQuery, redact, position, fontFile })`** - shows the URL of the page on screen as a pill: on host changes (default; hosts seen only in hidden steps do not count), always, or at `showUrl(page)` markers. Strips query strings, non-route fragments (`#access_token=...`) and credentials; `redact` masks parts. URLs come from the trace's DOM snapshots. Needs ffmpeg's `drawtext`; not with `direct()` yet.
- **`showUrl(page, { durationMs })`** helper - marks where the URL bar shows with `show: 'marked'`.

### Bug fixes

- **Effects from pages missing from the video** - actions and markers from pages with no video or only a discarded flicker are also removed when the pipeline uses the primary page's video directly, keeping their clicks, cursor movements, zooms and highlights out of the result.
- **Black background after a popup's opener closed** - a background page's last frame now stays behind an open popup or overlaid tab after its video ends, until the timeline switches away.
- **A zoom or highlight held over the next step's first narration** - a `zoom()` or `highlight({ duration: 'narration' })` could go to a narration of the neighbouring test step, so a narration hold at the start of a step showed the previous step's zoom. Inside a top-level `test.step()` that narrates, they now only go to that step's narrations; elsewhere nothing changes. A zoom left without a narration of its step is dropped with a log line.
- **Narration still drifted behind its subtitles** - follow-up to [#26](https://github.com/ThePatriczek/playwright-recast/pull/26): the track was joined by stream copy, which keeps every MP3's encoder padding, so speech started 80-130 ms later per silence segment, seconds late after a few dozen lines. Segments are now decoded to 16-bit PCM in one format and the track is written with silence as exact samples, for any codec and sample rate a provider returns. The voiceover track and its click-sound mix are WAV; the final mux encodes once. `normalizeLoudness()` writes PCM for a `.wav` output.
- **Screenshots left gray frames in the video** - a clip, element or `toHaveScreenshot()` screenshot makes Chromium re-render the page at the screenshot size, and the video showed that over gray padding. With `speedUp()`, frames the trace shows briefly at another size than the page's viewport are cut like hidden steps, unless a `setViewportSize()` explains them. Chromium only; `speedUp({ keepResizedFrames: true })` keeps them.
- **MCP `render_video` cut hidden steps and showed subtitles at the wrong time** - trace times were used as video times: late by the trace's start time, past the video's end in a long-lived browser. `record_session` steps landed early by the page load; they are now mapped through the trace's wall clock, and `analyze_trace` reports trace times for them too. A step the analyzer hides (a login) is cut even if the client omits it.
- **A test with two pages rendered the second page's video** - the video lookup took the first `.webm` by name, and Playwright Test's `video-1.webm` sorts before `video.webm`. It now prefers `video.webm`, then `video-N.webm` in order.
- **Playwright 1.63 traces had no frames and no action pages** - 1.63 stores screencast frames as `screencast/*.jpeg` files and drops `pageId` from actions. Frames are read from their file; an action's page comes from its snapshots.

### Packaging and documentation

- The build copies the Qwen Python sidecar, and `npm pack` builds before packaging it ([#55](https://github.com/ThePatriczek/playwright-recast/pull/55)).
- Added multi-page recording, `pages()`, `urlBar()` and `showUrl()` documentation, API references and LLM indexes. Updated macOS setup for the text-rendering filters and linked the re-uploaded Neo4j showcase.

### Validation

- CI: **1036 passed | 11 skipped** across 121 test files. Includes real Chromium recording and ffmpeg rendering, four new regression cases for invisible-page effects and closed-page backgrounds, and a deterministic final-frame check for recording dimensions.

### Acknowledgements

- Thanks to [@Andy2003](https://github.com/Andy2003) for the multi-page and URL-bar features and the timing, recording and packaging fixes in this release.

## 0.22.1 (2026-09-30)

### Bug fixes

- **Long screencasts with many zooms failed to render** ([#48](https://github.com/ThePatriczek/playwright-recast/pull/48)) - the zoom expression nested one `if()` per zoom segment, and per sample with `cubicBezier` or `fn` easing, past ffmpeg's limit of about 100 levels ("Missing ')' or too many args", no video). It now nests as a binary search: 15 levels for 400 keyframes, 21 with sampled easing. Output is unchanged. The cursor overlay's bisection from 0.21.0 now shares the same helper.

### Internal

- Test suite: **867 passed | 13 skipped** across 103 test files.

### Acknowledgements

- Thanks to [@Andy2003](https://github.com/Andy2003) for the fix.

## 0.22.0 (2026-09-29)

### Features

- **`.direct(JevDirector(), { goal })` - visual direction with Jev** ([#34](https://github.com/ThePatriczek/playwright-recast/pull/34)) - a director watches a neutral render of the recording (sampled pixel changes plus local OCR through the new `VideoObserver()`) and chooses camera moves (`focus`, `fit`, `follow`, `reveal`, `overview`), emphasis (`spotlight`, `pulse`) and pacing from bounded candidates. No `zoom()` or `highlight()` calls needed. Adaptive timing compresses unchanged intervals and holds results, retiming audio and subtitles with the video; a pipeline with `voiceover()` always keeps its timing. Every render writes a `<output>.director.json` report. Needs `TYPESAFE_API_KEY`, and Tesseract for OCR. New entry points: `playwright-recast/providers/jev`, `playwright-recast/observers/video`. Thanks to [@Empatixx](https://github.com/Empatixx).
- **`zoom(locator, level, { text, align })`** ([#43](https://github.com/ThePatriczek/playwright-recast/pull/43)) - zooms onto text inside the element (a substring, or `true` for all of it) instead of its box. `align: 'start'` keeps the start of a target wider than the frame in view.
- **`render({ zoom: { panStabilizationThreshold } })`** ([#41](https://github.com/ThePatriczek/playwright-recast/pull/41)) - keeps the camera still between nearby zoom targets at the same level, per axis. Off by default.
- **`highlight(locator, { duration: 'narration' })`** ([#39](https://github.com/ThePatriczek/playwright-recast/pull/39)) - the mark ends when its narration has been spoken: the one playing when it appears, else the next one. Falls back to the default duration without a voiceover.
- **`recastVideo({ viewport, scale })` in `playwright-recast/config`** ([#40](https://github.com/ThePatriczek/playwright-recast/pull/40)) - Playwright `use` options that record at viewport x scale device pixels, so zoomed text stays sharp. Sets the three options that each fail silently on their own. Chromium only.
- **The renderer warns when zoomed text gets upscaled** ([#40](https://github.com/ThePatriczek/playwright-recast/pull/40)) - past 1.25x at the tightest zoom, naming the recording size that would be sharp.
- **`setupRecast({ narrationSettleMs })`** ([#47](https://github.com/ThePatriczek/playwright-recast/pull/47)) - `waitForNarration()` lets the page settle before the narration hold, so the frozen frame shows the page after the last click or navigation, not before it. Off by default.

### Bug fixes

- **Zoom missed its target unless pinned to a frame edge** ([#37](https://github.com/ThePatriczek/playwright-recast/pull/37)) - the zoompan crop used zoomed instead of input coordinates, off by about the zoom factor. Most visible with a source larger than the output.
- **A `zoom()` set just before its `narrate()` was dropped, or zoomed at the wrong line** ([#42](https://github.com/ThePatriczek/playwright-recast/pull/42)) - a zoom now belongs to the narration whose audio is playing, else the next one, and starts with it.
- **`highlight({ text })` inside an iframe was off by the iframe's offset** ([#43](https://github.com/ThePatriczek/playwright-recast/pull/43)) - the text box is now moved into page space.
- **A highlight, click or cursor move right after `waitForNarration()` showed a whole narration early** ([#44](https://github.com/ThePatriczek/playwright-recast/pull/44)) - the hold moves up to the next frame, so an overlay set within those milliseconds counted as before it. Overlays now compare against where the hold was asked for.
- **Qwen ran out of GPU memory on screencasts with many new lines** ([#46](https://github.com/ThePatriczek/playwright-recast/pull/46)) - every uncached line went into one model call, and GPU memory grows with the batch. The sidecar now synthesizes `batchSize` lines at a time (default 8) and frees memory in between; the model and the voice sample still load once. With `cacheAudio`, the lines finished before a failure are cached.

### Docs

- **SHOWCASE:** the [Snowflake Cortex Neo4j Agent Integration](https://www.youtube.com/watch?v=QWc3SBc5sUE) video was re-cut with the new zoom and highlighting, and the README, website and LLM indexes now point to it.
- New website page [Visual Direction (Jev)](https://thepatriczek.github.io/playwright-recast/docs/pipeline/direct), plus `.direct()` in the pipeline overview, API reference and LLM indexes.
- Fixed the coordinate note in `buildZoomFilter()` ([#38](https://github.com/ThePatriczek/playwright-recast/pull/38)).

### Internal

- Integration tests wait for a painted frame before closing the recording ([#45](https://github.com/ThePatriczek/playwright-recast/pull/45)).
- Test suite: **861 passed | 13 skipped** across 102 test files.

### Acknowledgements

- Thanks to [@Andy2003](https://github.com/Andy2003) for eleven more pull requests in this release - the zoom, highlight and narration timing work behind the re-cut showcase video.
- Thanks to [@Empatixx](https://github.com/Empatixx) for Jev visual direction.

## 0.21.0 (2026-08-28)

### Features

- **`setupRecast({ hoverDwellMs })`** ([#25](https://github.com/ThePatriczek/playwright-recast/pull/25)) — `click()` now rests on its target before pressing it, so the app paints its own hover state (highlighted row, revealed button) into the recording. Off by default (`0`). The hover is best effort — an unhoverable target still goes through the normal `click()` actionability path — and the click marker is written after the dwell so `resolveClickMarkers()` still pairs it with the real click.

### Bug fixes

- **Captions drifted ahead of the narration, further with every cue** ([#26](https://github.com/ThePatriczek/playwright-recast/pull/26)) — gap silence and pads are MP3s that always come out longer than requested, and narration holds rounded to the nearest frame, while the caption timeline advanced by the requested values. On a 55-cue screencast: 71ms early at the first cue, 3.37s at the last. Now +1ms and +38ms, bounded.
- **Highlights were held for the length of a narration freeze, and could overlap** ([#28](https://github.com/ThePatriczek/playwright-recast/pull/28)) — the overlay was composited before voiceover freezes, so a mark caught by a narration hold stayed frozen there for the whole spoken line, and nothing kept two marks apart. Highlights now composite after the freezes, keep their configured duration, and end when the next mark appears.
- **An overlay still on screen at the end of the video was held through the audio padding** ([#28](https://github.com/ThePatriczek/playwright-recast/pull/28)) — when the audio outlasts the video the last frame is cloned, and the clone carried whatever was baked into it. Timed overlays now composite onto the padded timeline, so they end where they were told to.
- **Cursor overlays failed to render past ~96 keyframes** ([#30](https://github.com/ThePatriczek/playwright-recast/pull/30)) — the trajectory expression nested one `if()` per keyframe and ffmpeg's expression parser allows ~100 nesting levels (libavutil/eval.c), so a long screencast died in the cursor stage with a filter parse error. Per-keyframe branches are now combined by a balanced bisection on movement start time, so nesting is log2(keyframes); verified against ffmpeg's own evaluator at 200 keyframes.
- **A failing ffmpeg now reports ffmpeg's own diagnostics** ([#31](https://github.com/ThePatriczek/playwright-recast/pull/31)) — exit status plus the head and tail of its output, rather than `spawnSync ffmpeg ENOBUFS` whenever that output outgrew Node's 1MB default buffer. Every ffmpeg call in the pipeline runs through the same wrapper, apart from the loudness-normalisation pair, which reads ffmpeg's output by design and already buffers 10MB.
- **Filter graphs are passed as a script file once they outgrow a single argv entry** ([#32](https://github.com/ThePatriczek/playwright-recast/pull/32)) — Linux caps that at 128KB and the graphs grow with the screencast (~380 bytes per cursor keyframe), so anything past 60KB goes to a file with the matching `-filter_*_script` option. The file is kept, and named in the error message, when ffmpeg fails.

### Behavior changes

- **A narration hold can be up to one frame longer** ([#26](https://github.com/ThePatriczek/playwright-recast/pull/26)) — it rounds up instead of to the nearest frame, so it always covers its audio.

### Performance

- **Voiceover freeze slicing no longer re-decodes the video for every slice** ([#27](https://github.com/ThePatriczek/playwright-recast/pull/27)) — slices seek with `-ss` instead of `trim=start_frame`, which decoded from frame 0 each time (O(N²) for N slices). Cuts stay frame-exact. On a 160-slice screencast the stage dropped from 551s to 125s.
- **Highlights, cursor, click ripples, zoom and the final encode render in one ffmpeg pass** ([#29](https://github.com/ThePatriczek/playwright-recast/pull/29)) — they were five full-length re-encodes, 403s of a 764s screencast's 582s total, each one another generation of lossy encoding. All are frame-in/frame-out filters, so they now compose into a single `-filter_complex` graph: one 106s encode, end-to-end ~17.5min → ~5.5min. Output unchanged across the video proper — mean SSIM 0.99927 over all 19107 frames, bit-identical audio and subtitles.

### Docs

- Added a new **SHOWCASE** category to the README and website, starting with the [Snowflake Cortex Neo4j Agent Integration](https://www.youtube.com/watch?v=A20UqfxuKBA) video.
- Documented `hoverDwellMs` and the updated `click()` sequence across the README, website helper pages, and LLM indexes.

### Internal

- Test suite: **728 passed | 13 skipped** across 85 test files.

### Acknowledgements

- A huge thank you to [@Andy2003](https://github.com/Andy2003) for the outstanding, long-term contributions that have helped shape playwright-recast.

## 0.20.0 (2026-08-24)

### Features

- **Render an ordered Playwright Test suite as one result-aware video** ([#21](https://github.com/ThePatriczek/playwright-recast/issues/21)) — A whole test run becomes a single narrated video instead of one clip per trace. `playwright-recast/reporter` writes a versioned run manifest carrying declaration order, the final attempt, status, tags, trace path, video path, duration, and error details; `defineSuite({ clip })` lets each test reuse the existing fluent `Pipeline` API rather than introducing a second render DSL. `playwright-recast render-suite` renders an existing manifest, and `playwright-recast test -- ...` runs Playwright, renders the suite even when tests fail, and preserves Playwright's original exit code. Passed tests become ordered clips; failed, skipped, missing-trace, or unrenderable tests can become configurable cards, with an optional summary card closing the video. Retries use the final attempt, and one broken trace degrades to a card instead of aborting the run. The single-trace pipeline is unchanged — the orchestrator consumes its public API. Thanks to [@skyaara](https://github.com/skyaara).

- **`speedUp({ exactBoundaries: true })`** ([#22](https://github.com/ThePatriczek/playwright-recast/issues/22)) — Samples activity at exact narration and hidden-range boundaries in addition to the fixed 100 ms grid, so a narration scene shorter than the sample interval is no longer swallowed. Off by default: enabling it shifts segment boundaries for existing pipelines.
- **`autoZoom({ containInCue: true })`** ([#22](https://github.com/ThePatriczek/playwright-recast/issues/22)) — Keeps each cue's zoom-in and zoom-out inside the cue's own window instead of starting `transitionMs` before it and ending `transitionMs` after it, removing cross-cue transition leakage. Off by default: enabling it changes how existing demos look.

### Bug fixes

- **Voiceover freezes could hand the boundary frame to the wrong cue** ([#22](https://github.com/ThePatriczek/playwright-recast/issues/22)) — Freeze points were recorded in continuous milliseconds and the video was sliced with timestamp seeking, so each slice rounded independently and a cue could start one frame early or late. Freeze positions are now aligned to the output frame rate once, in the voiceover stage, so the audio silence, the subtitle shift, and the renderer's video hold all use identical numbers; slicing is by frame index. Both the start and the end of a freeze now land on frame boundaries, and the hold is a whole number of frames — that is what lets the video hold, the overlay shift, the audio silence, and the subtitle shift all advance by the identical amount.
- **Voiceover audio concatenation could keep incompatible sample formats** ([#22](https://github.com/ThePatriczek/playwright-recast/issues/22)) — Segments were concatenated with stream copy, so when independently synthesized segments disagreed on sample rate or channel layout the demuxer kept the first one's and played the rest wrong. Formats are now probed; matching segments still take the bit-identical stream-copy path, and only a genuine mismatch is normalised.
- **Subtitles, zoom, and voiceover ran ahead of the video when `speedUp()` was combined with blank lead-in** ([#20](https://github.com/ThePatriczek/playwright-recast/issues/20)) — `detectBlankLeadIn()` measures source-video time, but the pipeline subtracted that value from subtitle, zoom, click, cursor, and highlight timestamps that had already been remapped into the speed-mapped output clock. A low-entropy opening that read as three seconds of blank frames therefore shifted every cue back by a full three seconds. The renderer compounded it: it trimmed the blank prefix from its input and then had `renderWithSpeed()` seek that trimmed file with offsets computed against the untrimmed recording clock. When non-real-time speed segments are active, the speed map is now the single clock authority — no blank trimming, no blank compensation — because it already selects the retained source intervals. Pipelines without `speedUp()` are unaffected.
- **Speed segments accumulated frame drift across cut boundaries** ([#20](https://github.com/ThePatriczek/playwright-recast/issues/20)) — Each speed segment was encoded to its own MP4 and concatenated, and ffmpeg rounded every segment up independently: a 2 s segment at 2× on a 25 fps source came out 27 frames (1.08 s) instead of 25 (1.00 s). Subtitle remapping uses the ideal continuous durations, so four segments drifted about 0.32 s. Segment frame counts are now derived from a running cumulative output position, so the total always matches `round(totalOutputSec × fps)` and rounding never accumulates.

### Internal

- New `isSpeedClockAuthority()` predicate (`src/speed/clock-authority.ts`) replaces three slightly different inline "is speed active" checks in the renderer and executor.
- New `src/pipeline/blank-lead.ts` collects the blank-lead policy and the subtitle/overlay shift loops that were duplicated across four sites in `executor.ts`.
- `planSpeedSegments()` and `probeVideoFps()` extracted from `renderWithSpeed()` / `renderWithZoom()` as pure, independently testable units.
- Test suite: **674 passed | 11 skipped** (+53 from 621 — clock-authority boundaries, cumulative frame planning, ffmpeg frame-exactness, blank-lead policy under both clock modes, an end-to-end fixture asserting the decoded frame at a cue belongs to the post-transition scene, frame-aligned freeze slicing, audio-format probing/normalisation, `exactBoundaries` sampling, and `containInCue` zoom transitions).

## 0.19.2 (2026-07-15)

### Features

- **`typeText()` organic typing helper** ([#19](https://github.com/ThePatriczek/playwright-recast/pull/19)) — New step helper that replaces a field's value by typing it one Unicode code point at a time with a human-like cadence, so recordings show visible text entry instead of an instantaneous `fill()`. Each keystroke's delay varies ±35 % around a configurable average (`delayMs`, default 100 ms); the suite-wide default is set via `setupRecast(test, { typingDelayMs })`. Delays run inside Playwright's `pressSequentially()`, so speed processing keeps classifying the typing interval as user activity. Works with or without `setupRecast()`; invalid delays are rejected before the field is touched. Exports `TypeTextOptions` and `SetupRecastOptions`. Thanks to [@LukaHummel](https://github.com/LukaHummel).

### Docs

- New `typeText()` page, `setupRecast({ typingDelayMs })` option docs, helper-type API reference, and updated README/BDD-integration examples and LLM indexes.

### Internal

- Test suite: **496 passed** (+15 — `typeText` delay bounds, suite/per-call precedence, Unicode code-point iteration, validation-before-mutation, and failure-propagation coverage).

## 0.19.1 (2026-07-15)

### Features

- **Cursor overlay: continuous movement between pointer positions** ([#18](https://github.com/ThePatriczek/playwright-recast/pull/18)) — The cursor now travels from the previous pointer position to the next and reaches each target exactly at its trace timestamp, instead of appearing per-click from a fixed upper-left offset. New `moveDurationMs` option (default 250) caps the travel time; closely spaced actions use the shorter interval between their timestamps (50 ms safety floor for ffmpeg interpolation). The first position still arrives from a small upper-left offset, and the appear-at-target safeguard for long Playwright auto-waits is retained. Thanks to [@LukaHummel](https://github.com/LukaHummel).
- **`cursorOverlay({ easing })` and `hideAfterMs` are now honored** ([#18](https://github.com/ThePatriczek/playwright-recast/pull/18)) — Both options were documented but silently ignored by the expression builder (movement was always ease-out, post-click visibility was hardcoded to 200 ms). Rendered output changes accordingly with default config: easing is now `ease-in-out`, the cursor stays visible 500 ms after arriving (was 200 ms), and it appears `moveDurationMs` (250 ms) before each click instead of 500 ms.

### Bug fixes

- **Click/cursor overlays lagged the video when `speedUp` + voiceover were combined** ([#16](https://github.com/ThePatriczek/playwright-recast/pull/16)) — A leading intro-narration freeze was skipped by the renderer while overlays were still shifted by its full duration, landing them seconds late. Leading/coincident holds are now applied as a start-pad on the first frame, and `subtitlesFromTrace` + approach holds subtract the same `videoStartOutput` offset as the SRT/cursor/click stages.
- **Rapid clicks dropped their click sound** ([#17](https://github.com/ThePatriczek/playwright-recast/pull/17)) — The click sound track was built by sequential silence+sound concat, which dropped any click spaced closer than the sound's full duration (~1.5 s for the bundled sound). Each click sound is now placed at its exact time via `adelay` + `amix`, so overlapping clicks all play — matching the ripple overlays.
- **Website build: `tailwind-merge` was imported but never declared** — The docs site relied on it transitively; a dependency update dropped it and broke the GitHub Pages deploy. Now declared explicitly in `website/package.json`.

### Docs

- Updated README, website cursor-overlay/pipeline docs, API reference, and the recast-guide skill for `moveDurationMs` and the new movement model; documented the full `cursorOverlay` option table (including `approachMs`) and fixed the documented `size` default (30 → 24).

### Internal

- Test suite: **481 passed** (+19 — trajectory expression builder coverage: previous-position starts, duration clamping, easing variants, visibility windows, freeze-plan regression tests, and per-click sound placement).

## 0.19.0 (2026-05-27)

### Features

- **Explicit click markers** ([#15](https://github.com/ThePatriczek/playwright-recast/pull/15)) — Added `click()` and `markClick()` helpers. Marker-driven clicks suppress matching auto-detected clicks, render at the marked point, and can play a held cursor approach over the painted target via `cursorOverlay({ approachMs })`.
- **`waitForNarration()` narration boundaries** ([#15](https://github.com/ThePatriczek/playwright-recast/pull/15)) — Added a trace marker helper that closes the previous `narrate()` line's subtitle window. With `.voiceover()`, the renderer freezes at that boundary until the line's audio finishes, so tests can run at full speed without `autoWait`/`pace()` just to fit speech.
- **Audio-synced approach holds** ([#15](https://github.com/ThePatriczek/playwright-recast/pull/15)) — Click approach holds now extend audio and subtitles in lockstep with the video. Cursor/click overlays are rendered on the freeze-extended timeline so visuals, click sounds, narration, and subtitles stay aligned.

### Bug fixes

- **Fast-trace narrations are no longer dropped** — Tiny or zero-width `narrate() -> waitForNarration()` windows are kept through subtitle assembly so voiceover can size them from real audio. Degenerate subtitles that remain zero-duration without voiceover are filtered before burn/embed output.
- **Click marker reconciliation is deterministic** — Multiple markers competing for the same auto-detected click now choose the nearest eligible marker and drop competing duplicates, avoiding duplicate ripples/keyframes.
- **Setup/background click markers are ignored for approach holds** — Voiceover approach holds now use the same recording-context filter as click effects and cursor overlays, preventing setup/background markers from adding unintended freezes or silence.
- **Marker helpers degrade safely without `setupRecast()`** — `markClick()` no-ops before reading locator geometry, and `click()` falls back to plain `locator.click(options)` without settle/marker overhead.

### Docs

- Updated README, website helper/pipeline docs, API reference, playwright-bdd integration docs, and the recast-guide skill for `click()`, `markClick()`, `waitForNarration()`, `clickSettleMs`, `approachMs`, and voiceover-driven pacing.

### Internal

- Test suite: **462 passed** (+4 — no-setup click helper fallback, recording-context click marker parsing, nearest-marker reconciliation, and exact-boundary approach-hold sync).

## 0.18.1 (2026-05-25)

### Bug fixes

- **`hideSteps()` leaked hidden-step clicks, cursor, and content into the rendered video** ([#13](https://github.com/ThePatriczek/playwright-recast/pull/13)) — When a parent step (e.g. `test.step('login', …)`) was hidden, its child click actions survived filtering, so `clickEffect`, `cursorOverlay`, and the renderer still rendered them — clicks piled up at `videoTimeMs=0`, and cursor motion from inside the hidden step remained visible. `processSpeed`'s `minSegmentDuration` merge could also bridge across the hidden gap, pulling the cut content back into output segments. Fixed across four modules: `filterSteps` now drops child actions whose `startTime` falls inside a hidden range; the executor feeds filtered actions to click/cursor stages and re-runs `processSpeed` when `hideSteps` is called after `speedUp`; `processSpeed` only merges short segments when they are adjacent; `buildTimeRemap` snaps gap times forward to the next segment's `outputStart`.

### Docs

- **Qwen venv renamed to `playwright-recast`** ([#12](https://github.com/ThePatriczek/playwright-recast/pull/12)) — The recommended shared venv is now `~/.venvs/playwright-recast` (was `~/.venvs/qwen-tts`). Dropped uv/conda/per-project alternatives to keep setup instructions focused. Thanks to [@Andy2003](https://github.com/Andy2003).

### Internal

- Test suite: **413 passed** (+3 — step-filter child-action test, speed-processor gap-merge test, time-remap gap-snap test).

## 0.18.0 (2026-05-22)

### Features

- **Disk cache for `ElevenLabsProvider` / `OpenAIProvider` / `PollyProvider`** ([#11](https://github.com/ThePatriczek/playwright-recast/pull/11)) — Set `cacheDir` on any built-in provider and re-renders skip the API call for `(text, voice, model, language, settings)` tuples that have already been synthesized. Cache key is a SHA-256 over all audio-affecting inputs, so changing the voice / model / settings invalidates the entry. Saves API spend on iterative edits (re-render after subtitle tweaks → only the changed lines hit the API). Omit `cacheDir` to disable disk caching; intra-batch dedup (same narration reused twice in one render) still applies automatically.
- **`synthesizeWithCache()` helper + `planBatch` primitives** — Exposed from `src/voiceover/providers/util/audio-cache.ts` for custom-provider authors. Wrap your single-text synthesis function and get cache + dedup for free with one call.
- **`provider.isAvailable()` is now a meaningful pre-flight check** ([#10](https://github.com/ThePatriczek/playwright-recast/pull/10)) — `generateVoiceover` awaits `isAvailable()` before `synthesize()` and throws an actionable error when the provider is not configured. Per-provider checks: OpenAI / ElevenLabs verify the API key is set AND the peer dependency resolves; Polly verifies the AWS SDK peer dependency resolves; Qwen verifies the configured Python binary spawns AND the sidecar script exists. Misconfiguration now fails fast at the start of the render rather than mid-pipeline.

### Breaking changes

- **`TtsProvider.estimateDurationMs` removed** ([#10](https://github.com/ThePatriczek/playwright-recast/pull/10)) — The method was never called by the library. Custom provider implementations should drop the method; bundled providers (OpenAI / ElevenLabs / Polly / Qwen) have all been updated.

### Internal

- Refactored bundled providers (ElevenLabs / OpenAI / Polly) to share `synthesizeWithCache()` instead of hand-rolled `Promise.all` + buffer writes. Per-provider boilerplate dropped to a single `generateOne(text)` function. Thanks to [@Andy2003](https://github.com/Andy2003) for the original cache pattern in `QwenTtsProvider`.
- Test suite: **410 passed** (+15 — 11 audio-cache helper tests + 4 per-provider cache tests).

## 0.17.0 (2026-05-22)

### Features

- **`QwenTtsProvider`** — Local TTS via Alibaba's Qwen3-TTS family with clone and design modes. Spawns a Python sidecar; opt-in disk caching for both synthesized audio (MP3) and the design reference WAV. See README for setup.

### Breaking changes

- **`TtsProvider.synthesize` is now batch-first** — Signature changes from `synthesize(text: string, options?) => Promise<AudioSegment>` to `synthesize(texts: string[], options?) => Promise<AudioSegment[]>`. The provider receives the full subtitle text array and returns one segment per input, in order. Built-in providers (OpenAI, ElevenLabs, Polly) get free concurrency from internal `Promise.all` fan-out — no caller change required. Custom-provider authors must update their `synthesize` to accept an array.
- **`AudioSegment.data` is replaced by `AudioSegment.path`** — Synthesized audio is now written to a file on disk and the segment carries the path instead of an in-memory `Buffer`. The new `TtsOptions.workDir` field tells the provider where to write outputs (caller — the pipeline — owns cleanup). Custom-provider authors must write their audio to disk and return the path.

### Migration

If you have a custom `TtsProvider`, wrap your existing per-text logic:

```ts
synthesize(texts: string[], opts) {
  const dir = opts?.workDir ?? os.tmpdir()
  return Promise.all(texts.map(async (text) => {
    const buf = await mySingleTextSynthesis(text)
    const p = path.join(dir, `mine-${crypto.randomUUID()}.mp3`)
    await fs.promises.writeFile(p, buf)
    return { path: p, durationMs: 0, format: { sampleRate: 24000, channels: 1, codec: 'mp3' } }
  }))
}
```

## 0.16.0 (2026-05-22)

### Features

- **Self-contained `narrate()` / `highlight()` / `zoom()` helpers** ([#8](https://github.com/ThePatriczek/playwright-recast/pull/8)) — All three helpers now write marker-prefixed `test.step()` events directly into the Playwright trace zip. `subtitlesFromTrace()` recovers narration spans, highlight overlays, and per-subtitle zoom from the recorded marker steps — no `report.json` or extra pipeline calls (`.textHighlight()` / `.enrichZoomFromReport()`) required. The legacy pipeline stages remain available for non-Playwright highlight sources. Thanks to [@Andy2003](https://github.com/Andy2003).
- **Voiceover-driven freezes** — When a narration's TTS audio is longer than its visual window, the renderer now holds the current frame until the audio finishes. Overlays freeze with the frame and click sounds shift to match — audio-perfect sync without hand-tuning `pace()` calls.
- **`narrate({ autoWait })`** — Pads the test by an estimated speaking time using a character-based heuristic (`NARRATE_DEFAULT_CPS = 14`). Accepts `true`, an explicit millisecond count, or `{ charactersPerSecond, minMs, maxMs }`. Useful when running without TTS so the recorded video has natural visual time for each line.
- **`render({ embedSubtitles })`** — Muxes a soft (toggleable) subtitle track into the container: `mov_text` for mp4, `webvtt` for webm. Accepts `true` for defaults or `{ language, title, default }` to customize. Can be combined with `burnSubtitles`.

### Behavior changes

- **`narrate()` is now async** — Returns `Promise<void>` so the trace marker `test.step()` can be awaited. Existing call sites that don't `await` continue to work at runtime — annotations are pushed synchronously before the marker step is scheduled, so the legacy `report.json` flow is unaffected. Add `await` to gain ordering guarantees for `subtitlesFromTrace()`.
- **Zoom marker start time** — Zoom now starts at the `zoom()` call site (in-window) rather than at the parent narration's start, so the camera kicks in only once the target is visible. The same shifts that move `subtitle.startMs` (blank-trim, voiceover `timeShift`) now also move `zoom.startMs` / `zoom.endMs`.

### Bug fixes

- **`narrate()` preserves the flat annotation contract for empty text** — `narrate(undefined, { hidden: true })` and `narrate('')` calls now reliably push both `voiceover` and `voiceover-hidden` annotations onto `testInfo`, matching the pre-0.16 behavior. External reporters that map annotations to BDD steps by sequential index (the legacy `report.json` contract) continue to work without changes. Only the trace marker step is skipped for empty text, since an empty marker carries no useful payload.

### Continuous integration

- **PR test workflow** — Added `.github/workflows/ci.yml` running `tsc --noEmit` and `vitest run` on Node 22 for every pull request and push to `main`. ffmpeg is installed in the job so the render/voiceover suites execute end-to-end.

## 0.15.2 (2026-05-15)

### Bug fixes

- **Standalone trace.zip rendered with no source video** ([#6](https://github.com/ThePatriczek/playwright-recast/issues/6)) — Running `playwright-recast --input <trace>.zip` without a sibling `.webm` (e.g. a trace downloaded from the trace viewer, or a test run without `recordVideo`) failed deep in the renderer with the unhelpful message `Source video not found: undefined`. The renderer previously required a sibling `.webm` recorded by Playwright's `recordVideo` option and never consulted the screencast JPEG frames stored inside the trace zip itself. Pipeline now falls back to assembling a CFR 25fps `.mp4` from the trace's screencast frames (recording-page only, via ffmpeg's concat demuxer with per-frame durations) when no `.webm` is found, so `npx playwright-recast --input foo.trace.zip` works out of the box. If neither a `.webm` nor screencast frames are available, the executor fails fast with an actionable error pointing at the Playwright `video: 'on'` / `--trace=on` knobs. A sibling `.webm` is still preferred (higher native frame rate); the fallback exists so standalone traces aren't a dead end. Reported by [@odiszapc](https://github.com/odiszapc).

## 0.15.1 (2026-05-12)

### Bug fixes

- **Green color cast on output with ffmpeg 8.x** ([#4](https://github.com/ThePatriczek/playwright-recast/issues/4)) — Cursor, click-ripple, and text-highlight overlays used `overlay=...:format=auto`. With ffmpeg 8.x the overlay filter's `format=auto` heuristic selects `yuva444p` when the secondary input is RGBA, so the subsequent encode to `yuv420p` mixed the YUV planes and produced a green-tinted output (a sampled white pixel returned `RGB(127,252,126)` instead of `RGB(253,255,255)`). Pinned `format=yuv420` explicitly on all four overlay filter calls in `src/render/renderer.ts`. Output is clean white on ffmpeg 7.x and 8.x. Thanks to [@maciejdzierzek](https://github.com/maciejdzierzek) for the precise repro and root-cause analysis.

## 0.15.0 (2026-04-15)

### Breaking changes

- **ElevenLabs provider config fields renamed** — `ElevenLabsProviderConfig.voiceId` → `voice`, `modelId` → `model`. Migrate: `ElevenLabsProvider({ voiceId: 'abc', modelId: 'xyz' })` → `ElevenLabsProvider({ voice: 'abc', model: 'xyz' })`.

### Features

- **Unified TTS provider config** — All three providers (ElevenLabs, OpenAI, Polly) now share the same common field names (`voice`, `model`, `languageCode`) and consistently merge factory-config defaults with per-call `TtsOptions`. Provider-specific knobs (ElevenLabs `voiceSettings`, OpenAI `instructions`, Polly `engine`/`textType`) remain in the provider's own config.
- **ElevenLabs `voiceSettings`** — Optional `{ stability, similarityBoost, style, useSpeakerBoost }` can be passed in the factory config. Recommended for consistent loudness — raise `stability` to reduce per-segment volume drift on `eleven_multilingual_v2`.
- **Loudness normalization in `.voiceover(...)`** — New `VoiceoverOptions.normalize` runs each synthesized segment through a two-pass EBU R128 `loudnorm` pass (default `-16 LUFS` / `-1 dBFS TP` / `11 LU`, linear mode) before concat. Fixes large per-segment loudness drift common with ElevenLabs multilingual voices + non-English languages (e.g. czech).

  ```ts
  .voiceover(ElevenLabsProvider({ voice: 'abc' }), { normalize: true })
  .voiceover(provider, { normalize: { targetLufs: -18, truePeakDb: -1.5 } })
  ```

- **`normalizeLoudness(input, output, config?)`** exported from the public API for standalone use outside the pipeline.

## 0.14.0 (2026-04-15)

### Features

- **Amazon Polly TTS provider** ([#3](https://github.com/ThePatriczek/playwright-recast/issues/3)) — Added `PollyProvider` for Amazon Polly, alongside OpenAI and ElevenLabs. Supports `standard`, `neural`, `long-form`, and `generative` engines, all Polly voices, and SSML input. Credentials resolved via the AWS SDK default chain (env vars, shared config, IAM role on EC2/ECS/Lambda) — no explicit keys required when running on AWS infra. Wired through CLI (`--provider polly`), MCP (`ttsProvider: "polly"`), and auto-detected when `AWS_ACCESS_KEY_ID` or `AWS_PROFILE` is set. Requires `@aws-sdk/client-polly` as an optional peer dep. Docs: [`/docs/providers/polly`](https://playwright-recast.dev/docs/providers/polly).

## 0.13.2 (2026-04-10)

### Bug fixes

- **Recorder failed on hoisted/flat `node_modules` layouts** — `recorder.ts` hardcoded a lookup for `packageRoot/node_modules/playwright/index.mjs`, assuming a nested install. In flat layouts (npm, bun, pnpm, npx) `playwright` is hoisted as a sibling, so dynamic import failed with `Cannot find module '.../playwright-recast/node_modules/playwright/index.mjs'`. Replaced with a plain `await import('playwright')` that goes through Node's ESM module resolution and picks `index.mjs` via the package `exports.import` condition. Works on npm, bun, pnpm, npx, and nested installs — and cross-platform (Mac/Linux/Windows).
- **MCP plugin `.mcp.json` missing peer deps in npx install** — Plugin config ran `npx -y -p playwright-recast recast-mcp`, which only fetched `playwright-recast` into the ephemeral npx cache — `@playwright/test`, `playwright`, `openai`, and `@elevenlabs/elevenlabs-js` (optional peer deps) were not installed, so the recorder and voiceover providers crashed at runtime. Added `-p @playwright/test -p openai -p @elevenlabs/elevenlabs-js` to the npx args so a fresh plugin install resolves all peer deps into the same cache directory. The plugin now "just works" after installing the marketplace — no manual peer dep setup required.

## 0.13.1 (2026-04-09)

### Bug fixes

- **Windows ESM import error** — Dynamic `import()` of Playwright module failed on Windows because `path.join()` produces `C:\...` paths which are not valid ESM import specifiers. Fixed with `pathToFileURL()` conversion.
- **npx package resolution** — `npx recast-mcp` downloaded the wrong npm package (`recast-mcp@0.2.0`, a social media tool). All docs and configs updated to `npx -y -p playwright-recast recast-mcp`.

## 0.13.0 (2026-04-09)

### Features

- **MCP server: recording-first workflow** — Complete recording → analyze → render pipeline via MCP tools. Record a browser session with `record_session`, analyze with `analyze_trace`, write voiceover, and render with `render_video`.
- **DOM action tracking** — Recorder captures user interactions (click, fill, press, goto) via `page.exposeFunction()` during `page.pause()` sessions. Actions include click coordinates for visual effects. Saved to `_recorded-actions.json`.
- **Pipeline `injectActions()` stage** — New pipeline method to merge DOM-tracked synthetic actions into the parsed trace. Enables clickEffect, cursorOverlay, and autoZoom for recording-first workflows where trace doesn't contain user-facing actions.
- **Hidden step cutting** — Hidden steps are completely cut from the output video (not just sped up). Uses explicit speed segments with 9999x for hidden periods + merge of adjacent hidden ranges within 2s to eliminate gaps. Login flows with credentials are fully removed.
- **MCP env configuration** — All rendering defaults configurable via environment variables: `RECAST_RESOLUTION`, `RECAST_FPS`, `RECAST_INTRO_PATH`, `RECAST_OUTRO_PATH`, `RECAST_CLICK_SOUND`, `RECAST_BACKGROUND_MUSIC`, `RECAST_BACKGROUND_MUSIC_VOLUME`, `RECAST_TTS_VOICE`, `RECAST_TTS_MODEL`.
- **Background music support in MCP** — `render_video` now supports background music with auto-ducking during voiceover. Configurable via settings or env vars.
- **Intro/outro from config** — Default intro/outro video paths loaded from MCP env config, no need to pass in every render call.
- **Resolution-aware subtitle styling** — Subtitle font size, padding, margins scale automatically based on output resolution (4k/1440p/1080p/720p).

### Breaking Changes

- **Removed `get_step_thumbnail` MCP tool** — Thumbnails from trace screencast frames were unreliable with `page.pause()` recordings. Removed tool and thumbnail generation from analyzer.
- **Default resolution changed to 4k** — Was 1080p, now 4k with 120fps by default.
- **Default ElevenLabs voice changed** — Hardcoded fallback voice ID updated to `3HdFueVb2f3yUQzeEpyz`.

### Bug fixes

- **MCP recorder stdio corruption** — Changed from `spawnSync` with `stdio: 'inherit'` to async `spawn` with piped stdio. Prevents JSON-RPC protocol corruption when running from MCP server.
- **Module resolution in recorder** — Playwright binaries resolved from `packageRoot/node_modules/.bin/` with `NODE_PATH` set, fixing `Cannot find module '@playwright/test'` errors.
- **Hidden steps not applied** — Fixed timestamp alignment between DOM-tracked actions and trace monotonic time. Speed segments now use 0-based relative timestamps matching speed processor's baseline convention.
- **Renderer skipping speed processing** — Fixed: renderer's `hasSpeed` check requires at least one non-1x segment. Hidden ranges now use 9999x speed to trigger processing.
- **Login visible in output** — Fixed: adjacent hidden ranges merged (2s tolerance) to prevent tiny visible gaps between login steps. Synthetic actions from hidden periods filtered before injection.
- **Click sounds from hidden actions** — Fixed: only visible-period DOM actions are injected into pipeline, preventing click effects during intro/hidden periods.
- **Hook matcher names** — Plugin hooks updated from `mcp__recast__*` to `mcp__plugin_playwright-recast_recast__*` to match Claude Code's tool naming convention.
- **Analyze hook blocking agent** — PostToolUse hook prompt rewritten to never block continuation.

## 0.12.0 (2026-04-08)

### Breaking Changes

- **Recorder rewritten as single-phase** — The old two-phase approach (codegen → replay) is replaced by a single `page.pause()` session running inside Playwright Test. The browser opens once with the Inspector, the user interacts, clicks "Resume" when done, and trace + video are captured automatically. No more replay failures on auth redirects, `getBy*` locator issues, or ghost browser windows. The `recording.ts` codegen script is no longer generated.

### Features

- **Predictable output** — Recorder always produces `trace.zip` + `video.webm` in the output directory. Previous artifacts are cleaned up automatically before each recording.
- **Auth state via `--load-storage`** — Pre-load authentication state so recording starts from a logged-in session.

### Bug fixes

- **Recorder replay broken for getBy\* locators** — Eliminated entirely by removing the replay phase.
- **Recorder missed actions after redirects** — Eliminated by recording the live session directly.
- **Recorder "ghost browser"** — No second browser window; single session only.
- **Duplicate video files** — Hash-named `.webm` files are renamed to `video.webm`; old artifacts are cleaned before recording.

## 0.11.1 (2026-04-07)

### Bug fixes

- **Voiceover volume jump** — Fixed audible volume increase when click sound track ends during voiceover playback. Click sound track is now padded with silence to match voiceover length, and `amix` uses `normalize=0` to prevent automatic gain redistribution.

## 0.11.0 (2026-04-07)

### Features

- **Background music** — New `.backgroundMusic({ path, volume?, ducking?, duckLevel?, duckFadeMs?, fadeOutMs?, loop? })` pipeline stage. Add background music that auto-ducks during voiceover, loops if shorter than video, and fades out at the end. Music covers the full output including intro/outro segments. Ducking can be disabled for fixed-volume mode.

### Bug fixes

- **Click sound desync** — Fixed click sound timing not matching visual click effects. Click events and cursor keyframes now compensate for blank lead-in trim, matching the voiceover/subtitle compensation that was already in place. Previously, click sounds could be up to several seconds late depending on speed configuration.

### Architecture

- New `src/types/background-music.ts` — `BackgroundMusicConfig` interface
- New `src/background-music/defaults.ts` — Default config, `resolveBackgroundMusicConfig()`
- New `src/background-music/music-processor.ts` — Music track generation with loop/trim, ducking via ffmpeg volume expressions, fade-out
- Background music mixing runs as post-processing after intro/outro (covers full video duration)

## 0.10.0 (2026-04-07)

### Features

- **Intro/outro** — New `.intro({ path, fadeDuration? })` and `.outro({ path, fadeDuration? })` pipeline stages. Prepend/append video clips with smooth crossfade transitions (video `xfade` + audio `acrossfade`). Resolution and FPS are auto-normalized to match the main content. Original audio from intro/outro is preserved through the crossfade.
- **recast-studio CLI** — New `recast-studio` binary for recording browser sessions. Launches Playwright Codegen for interaction capture, then replays the generated script with tracing enabled to produce a deterministic `trace.zip`. Usage: `npx recast-studio <url>`.
- **studio-workflow skill** — Claude Code skill that analyzes a recorded trace, generates voiceover scripts, builds SRT subtitles, and runs the full recast pipeline. The AI analysis runs inside the agent — no API SDK dependency.

### Architecture

- New `src/types/intro-outro.ts` — `IntroConfig`, `OutroConfig` interfaces
- New `src/render/intro-outro.ts` — `applyIntroOutro()` with two-pass crossfade, resolution normalization, silent audio generation for videos without audio tracks
- New `src/studio/` — Recording CLI (`cli.ts`, `recorder.ts`, `types.ts`) using Playwright Codegen + replay with tracing
- New `.claude/playwright-recast/skills/studio-workflow/` — Claude Code skill for trace-to-video workflow
- Exported `probeResolution`, `getVideoDuration`, `ffmpeg` from `renderer.ts` for reuse

## 0.9.0 (2026-04-02)

### Features

- **Text highlight** — New `.textHighlight(config?)` pipeline stage renders animated marker overlays on text. Swipe-in animation reveals the highlight left-to-right, then disappears at subtitle boundary. Reads highlight data from `report.json` automatically.
- **`highlight()` helper** — New step helper captures element bounding box (or specific text substring via Range API) and stores it as an annotation. Supports `text` option for highlighting specific substrings inside elements, including input/textarea via mirror measurement.
- **Recording context filtering** — Click effects, cursor overlay, and auto-zoom now filter out actions from setup/background contexts. Only actions after the first recording frame are processed, preventing phantom clicks and incorrect zoom targets.

### Bug fixes

- **ffmpeg concat path doubling** — Fixed path doubling in concat.txt files for voiceover, click sound, and speed segment concatenation. All concat files now use `path.basename()` for relative paths.
- **Speed baseline** — Fixed speed segment baseline to use first recording frame timestamp instead of first recording action. Prevents timing drift when recording starts before user actions.
- **Auto-zoom fill detection** — Fixed auto-zoom not detecting `fill` actions due to 24s timing offset between setup and recording contexts. Auto-zoom now uses recording context baseline for video time calculation.
- **Auto-zoom input fallback** — When fill/type actions lack cursor coordinates (Playwright doesn't record point for programmatic fill), auto-zoom falls back to viewport center.
- **Highlight subtitle clamping** — Highlight end time is clamped to subtitle boundary so overlays don't overflow into the next step.
- **Speed fast-forward threshold** — Segments with TTS duration significantly shorter than original duration now trigger fast-forward, not just segments exceeding the absolute 30s threshold.

### Architecture

- New `src/types/text-highlight.ts` — `TextHighlightConfig`, `HighlightEvent` types
- New `src/text-highlight/defaults.ts` — Default config, `resolveTextHighlightConfig()`
- New `src/text-highlight/highlight-generator.ts` — ffmpeg lavfi marker clip generation with geq-based swipe animation
- Pipeline writes `recast-report.json` instead of overwriting `report.json`

## 0.8.0 (2026-04-01)

### Features

- **Frame interpolation** — New `.interpolate(config)` pipeline stage generates smooth intermediate frames using ffmpeg's `minterpolate` filter. Three modes: `dup` (duplicate), `blend` (crossfade), `mci` (motion-compensated). Configurable target FPS, quality presets, and multi-pass support for progressively smoother results.
- **Scene change detection** — Interpolation uses `scd=fdiff` with threshold 5 to detect scene transitions (e.g., navigation, page changes). At scene boundaries, frames are duplicated instead of blended, preventing ghosting artifacts.
- **Multi-pass interpolation** — `passes` option distributes FPS increase geometrically across multiple passes. Each pass interpolates already-smoothed frames for cleaner output (e.g., 25fps → 39fps → 60fps with `passes: 2`).
- **CLI flags** — `--interpolate`, `--interpolate-fps`, `--interpolate-mode`, `--interpolate-quality`, `--interpolate-passes`.

### Architecture

- New `src/types/interpolate.ts` — `InterpolateConfig`, `InterpolateMode`, `InterpolateQuality` types
- New `src/interpolate/interpolator.ts` — `interpolateVideo()`, `buildMinterpolateFilter()`, `computePassFps()`
- Interpolation runs as Phase 2.5 (after speed processing, before cursor/click/zoom overlays) to operate at source resolution

## 0.7.1 (2026-04-01)

### Features

- **ElevenLabs language code** — New `languageCode` option in `ElevenLabsProviderConfig` forces the TTS language via ISO 639-1 code (e.g. `'cs'` for Czech). Prevents auto-detection errors in multilingual content.
- **Typography-aware subtitle chunking** — Word-boundary splitting no longer breaks after single-character words (prepositions, conjunctions like Czech "v", "s", "k", "a", "i"). Follows standard typographic rules.

### Fixes

- **Cursor/click overlay coordinates with zoom** — Cursor overlay and click effects are now applied before zoom cropping. Previously, overlays used original viewport coordinates on the already-cropped frame, causing misaligned click positions during zoomed segments.

## 0.7.0 (2026-04-01)

### Features

- **Cursor overlay** — New `.cursorOverlay(config)` pipeline stage renders an animated cursor that appears briefly before each click, moves to the click position with ease-out animation, then disappears. Bundled default arrow cursor (30x44 PNG) or custom image via config.
- **Animated zoom with easing** — Replaced the segment-based zoom renderer with a single-pass `zoompan` filter. Zoom transitions now use customizable easing functions instead of linear fades.
- **Easing API** — `AutoZoomConfig` accepts `easing` parameter: built-in presets (`'linear'`, `'ease-in'`, `'ease-out'`, `'ease-in-out'`), cubic-bezier (`{ cubicBezier: [0.42, 0, 0.58, 1] }`), or custom JS functions (`{ fn: t => t * t }`). Default: `'ease-in-out'` (smoothstep).
- **Configurable transition duration** — `AutoZoomConfig.transitionMs` controls zoom in/out transition speed (default: 400ms).
- **Zoom-to-zoom panning** — When two zoom targets are close together, the camera pans smoothly between them instead of returning to 1.0x.
- **Cursor overlay CLI** — `--cursor-overlay` enables with defaults, `--cursor-overlay-config <path>` loads JSON config.

### Architecture

- Cursor overlay uses `movie` + `overlay` with per-click `enable` expressions and ease-out movement via `st()/ld()` temp variables
- Zoom now uses `zoompan` filter with `d=1` (per-frame for video) and `in/fps` as time variable, replacing the old multi-segment crop+concat approach
- New `src/render/easing.ts` — hybrid easing: analytic ffmpeg expressions for built-in presets, pre-sampled piecewise-linear for cubic-bezier/custom functions
- New `src/render/zoom-expression.ts` — zoompan expression builder with segment timeline (transition-in, hold, transition-out, pan)
- New `src/types/easing.ts` — `EasingSpec`, `EasingPreset` types
- New `src/cursor-overlay/` — defaults, trajectory builder, expression builder
- Audio mixing fix: `aresample=44100,aformat` before `amix` to handle mixed sample rate tracks

### Breaking Changes

- Internal zoom rendering changed from segment-based to expression-based. Public API (`autoZoom()` config) is backward-compatible — existing configs work unchanged.

## 0.6.0 (2026-03-31)

### Features

- **Click effect stage** — New `.clickEffect(config)` pipeline stage renders animated ripple highlights at click positions in the output video. Visual ripple uses an expanding circle with configurable color, opacity, radius, and duration. Fades out over the animation period.
- **Click sound** — Optional click sound mixed into the audio track. Bundled default click sound or custom audio file via `sound` config option. Volume adjustable via `soundVolume`.
- **Click filtering** — Filter which clicks to highlight via `filter` callback on `ClickEffectConfig`. Only `click` and `selectOption` actions with cursor coordinates are detected.
- **Speed-aware timing** — Click timestamps are automatically remapped through speed processing so ripples appear at the correct video time.
- **CLI flags** — `--click-effect` enables with defaults, `--click-effect-config <path>` loads full JSON config, `--click-sound <path>` sets custom sound file.

### Architecture

- Click events extracted from parsed trace in executor, stored as `ClickEvent[]` (viewport px + video time ms)
- Ripple clip generated once via ffmpeg lavfi (geq circle + fade=out:alpha=1), overlaid per-click using `movie` + `setpts` + `overlay` filter chain
- Sound track built via silence + click sound concat, mixed with voiceover via `amix`

## 0.5.0 (2026-03-31)

### Features

- **Smooth zoom transitions** — Zoom in/out uses fade-overlay blending between full view and zoomed view from the same source frames. No ghosting or element jumping.
- **Improved auto-zoom from trace** — Detects `fill`/`type` input actions from Playwright trace with configurable zoom levels per action type (`clickLevel`, `inputLevel`, `idleLevel`). Zoom window follows actual action duration from trace, not full subtitle timing.
- **Zoom window timing** — `StepZoom` now supports `startMs`/`endMs` for precise zoom windows independent of subtitle duration. Auto-zoom sets these from trace action boundaries.
- **Center bias** — `centerBias` option blends zoom coordinates toward viewport center for more balanced framing.
- **Configurable zoom via JSON** — Demo pipeline loads zoom overrides from `zoom-config.json` alongside test results.

### Fixes

- **Fix zoom cropping entire video** — `isnan(t)` guard prevents ffmpeg crop filter from locking output dimensions at zoom level during config-time evaluation where `t` is NaN.
- **Fix crop coordinates using wrong resolution** — Zoom now probes actual source video dimensions instead of using target resolution for crop math.

## 0.4.0 (2026-03-31)

### Features

- **Text processing pipeline stage** — New `.textProcessing(config)` stage sanitizes subtitle text before TTS synthesis. Removes typographic characters (smart quotes, guillemets, em/en dashes, ellipsis) that cause artifacts in voice models. Supports three processing layers applied in order: built-in rules, user-defined regex rules, and custom transform functions.
- **Separate TTS text from display text** — Text processing writes to `ttsText` field on subtitle entries. Voiceover uses cleaned text while burnt-in subtitles and SRT/VTT output preserve the original text.
- **CLI flags** — `--text-processing` enables built-in sanitization, `--text-processing-config <path>` loads custom rules from a JSON file.
- **Standalone `processText()` export** — Use the text processing engine outside the pipeline for custom workflows.

### Built-in Rules

When `builtins: true`:
- Remove curly/guillemet double quotes: `"` `"` `"` `„` `«` `»` and ASCII `"`
- Remove curly/guillemet single quotes: `'` `'` `‚` `‛` `‹` `›`
- Em dash (`—`) and en dash (`–`) with surrounding spaces → `, `
- Horizontal ellipsis (`…`) → `...`
- Non-breaking space → regular space
- Collapse multiple spaces, trim

## 0.3.2

- Increase timeout for long-running trace processing

## 0.3.1

- Initial public release with fluent pipeline API, TTS voiceover (OpenAI, ElevenLabs), subtitle generation, speed processing, zoom, and CLI
