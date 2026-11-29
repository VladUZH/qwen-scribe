# Changelog

All notable changes will be documented here. The project follows Semantic
Versioning after `1.0.0`; beta versions may still change setup and storage
details when clearly documented.

## [Unreleased]

### Security

- Dictated text no longer lands in an on-disk HTTP cache. The native helper
  used the shared `NSURLSession`, which stored job-status responses, transcript
  included, in `~/Library/Caches/io.github.vladuzh.qwenscribe/Cache.db`, where
  deleting the transcript in the app did not remove them. The helper now uses
  an ephemeral session with no cache, empties the old cache on launch, and the
  server marks every response `Cache-Control: no-store`

### Added

- **Paste Last Dictation** with **Control-Command-V** or the menu bar: recover
  the latest successful desktop dictation in the currently focused text field,
  even after a missed automatic insertion or a clipboard change. The native
  helper keeps one nonempty result in memory until replaced or the app quits,
  including when history is disabled. Recording/transcription is never
  interrupted, and a shortcut conflict leaves the menu action available.

- The app carries its own Python. A Mac with no Python installed can now run
  it: `Contents/Resources/Python` holds a pinned, SHA-256-verified
  `python-build-standalone` 3.12 build, and the launcher makes the private
  environment from that interpreter rather than hunting for one and failing
  with a dialog. Python is still needed to run from source, and
  `BUNDLE_PYTHON=0 make app` builds without the runtime for anyone who
  prefers their own. The app grows by roughly 30 MB compressed; Tcl/Tk is
  removed from the runtime, nothing else is, and the standard library is
  compiled at build time so that no launch ever writes into the signed app

- The app decodes media itself, so ffmpeg is needed only for AVI, Matroska,
  WebM, Ogg, Opus and WMA. The helper gained `--decode`, which turns anything
  AVFoundation reads into the 16 kHz mono the model wants; a WAV already in
  that form is read by the server directly, with nothing but Python's own
  `wave` module. A file the helper cannot read still falls back to ffmpeg,
  and the page's warning now names the six formats rather than implying
  nothing works

### Changed

- The helper checks for a finished dictation every 0.1 s instead of every
  0.5 s, so text is pasted up to 0.4 s sooner
- The page is a drop zone again. It had grown to hold every control at once:
  three transcription options, twelve dictation and performance settings, and
  a note under each of two model pickers, all on screen together. What stays
  is the drop zone, the model and language, the timestamp toggle, and the
  one-line dictation card. Everything else moved behind the gear in the
  corner, into a **Settings** panel with four groups — Transcription,
  Dictation, Models, Advanced — one visible at a time. **Set up** on the
  dictation card opens the panel at its own group, and Escape, the close
  button, or a click on the page closes it
- Closing the settings panel always hands focus back to something: the
  control that opened it, or the gear when that control is gone. Safari,
  following the platform, does not focus a button when it is clicked, so on
  a Mac there was nothing to restore and focus was left nowhere
- A setting that is quietly changing every transcript is named on the page
  rather than left behind a panel: while a vocabulary hint is set, a label
  above the dictation card says how many terms it holds and opens the field
- The page says something about the model only when the chosen one cannot be
  used yet: one line naming what it needs and the button that does it. The
  whole catalog, with each entry's state, memory, size on disk and its one
  action, is in **Settings → Models**

### Added

- Quantized models in the picker: **1.7B 8-bit** (fastest accurate) and
  **0.6B 4-bit** (fastest) next to the two upstream models. Either is made
  on this Mac from the upstream weights when you press **Prepare** under the
  picker; the conversion runs in the same queue as transcriptions, shows its
  steps, can be cancelled, and leaves the variant under
  `~/Library/Application Support/Qwen Scribe/models`, where it survives app
  upgrades. **Remove** deletes it again. The note under each picker says
  what the chosen model needs and how much memory it takes; `docs/models.md`
  says what to expect from each. The default stays the fp16 1.7B
- `GET /api/models` lists the catalog with each entry's state; `POST
  /api/models/{id}/prepare` and `DELETE /api/models/{id}` manage a variant
- `docs/models.md` carries measured figures for the 0.6B 4-bit conversion,
  from a real conversion on a macOS runner: 5 to 7 times faster than fp16,
  0.54 GB on disk, and the three transcripts it differed on, including the
  one word Japanese got wrong

### Changed

- `compare_models.py` compares Chinese, Japanese and Korean character by
  character. Those scripts are written without spaces, or space the same
  words differently, so a whitespace word is not a unit of meaning: two
  identical Korean transcripts were being reported as 22% different, while
  a single wrong Japanese word hid inside one long token
- A conversion made with `quantize_8bit.py` no longer silently replaces the
  1.7B; it is its own picker entry. An existing `models/qwen3-asr-1.7b-8bit`
  next to `server.py` is moved into the store when the server starts, so it
  is offered rather than made again. `QWEN_SCRIBE_MODEL_DIR` now names the
  store; `quantize_8bit.py` takes the variant as an argument and
  `compare_models.py` compares every prepared variant with its fp16 model

## [0.3.0-beta.1] - 2026-09-04

The dictation release. Everything a daily dictation user asked for after
v0.2.2, plus the model lifecycle that makes the first dictation of the day
quick and stops a model from holding memory all day. Under the hood the
server became a package, the dependency lock is generated by a resolver,
and the macOS CI job installs and tests the real runtime.

### Added

- A dictation dictionary: names and terms you dictate often, entered once
  behind **Set up** on the dictation card and sent with every dictation as
  the model's vocabulary hint. Until now dictation sent no hint at all, even
  though hints are what Qwen3-ASR does well with names and jargon
- **Save dictations to history** can be switched off. A dictation is then
  transcribed and pasted as before but never written to disk; the text is
  held in memory only until the helper has collected it, at most a minute.
  Uploaded files are unaffected by the choice
- A press-to-start, press-to-stop dictation mode, chosen behind **Set up** or
  in the menu bar. A tap starts recording, the next tap stops it, and a press
  held longer than a tap still behaves as hold-to-talk. While a toggled
  recording runs the HUD counts the seconds, since there is no held key to
  remind you it is on
- The longest one dictation may run is now a setting, from one minute to ten,
  two by default; it was a fixed two minutes
- The first-run model download reports its progress on the job, "1.2 of
  3.4 GB", instead of sitting on "Loading model" for the minutes it takes,
  and the dictation HUD shows "Loading model…" with the same figure rather
  than "Transcribing…" while it waits
- The dictation model is loaded when the app starts, so the first dictation
  of the day is not the slow one; a changed dictation model is loaded as
  soon as it is chosen. Off by unticking **Load the dictation model at
  launch** behind Set up
- Spoken layout commands for English dictation: "new line" and "new
  paragraph", said on their own between sentences, become line and
  paragraph breaks. Inside a sentence they stay words, so "a new line of
  products" is left alone. Off with one tick behind Set up
- Replacements for dictation: "what you say => what to paste", one per line
  behind Set up, matched as whole words regardless of case, longest phrase
  first. Dictated text also has its whitespace tidied before it is pasted.
  None of this ever touches a file's transcript
- **Launch at Login** in the menu bar, through macOS's own login-item
  service; the check mark reflects what macOS actually has, and the item
  takes you to System Settings when macOS wants the login item approved
- The Fn (Globe) key as a push-to-talk key. macOS synthesizes Fn around every
  arrow and navigation key, which is why it was never offered; the helper now
  watches the physical key through the keyboard's own reports instead, under
  the Input Monitoring grant it already has, and the menu bar offers Fn only
  while a keyboard with one is attached

### Changed

- A model unused for 20 minutes is released from memory rather than held
  until quit. On an 8 GB Mac that had used both models, 4.6 GB stayed
  claimed all day. The interval is a setting, from ten minutes to four
  hours or never; the next use reloads the model in a few seconds
- The pre-release Mac checks run on GitHub's Apple Silicon runner as a
  workflow: it builds the app, starts the server through the app's own
  launcher, and transcribes speech synthesised by macOS in English, Korean
  and Japanese through the real 0.6B model with word timestamps. This build
  passed all of them; recording, the push-to-talk keys and pasting still
  need a person at a Mac, since a runner cannot grant those permissions
- A release can be cut from GitHub alone: a commit on `main` titled
  `Release v0.3.0-beta.1`, or the Tag release workflow's Run workflow button,
  creates the tag and starts the build that drafts the release. Publishing
  the draft is still a person's click, as before

## [0.2.2-beta.1] - 2026-09-04

Everything in this release comes from one hands-on testing report on r/macapps
from someone who ran real video files through v0.2.1-beta.1, plus what a full
end-to-end test pass of the result turned up before tagging. It was merged
together with 0.3.0-beta.1 and ships inside that build rather than as a
separate download.

### Added

- Several files can be dropped or chosen at once, and more can be added while
  one is transcribing. They upload one after another and take their places in
  the Queue in the order they arrived
- A testing-report issue template, so a hands-on report like the one behind
  this release has a place to land in the repository
- A visible transcription queue. Every job is listed in the order the worker
  will reach it, with its position while it waits, a Cancel button that stops
  a queued or running job, Retry for a failed one that does not need the file
  uploaded again, and Open for a finished one. Cancelling a running job says
  it is finishing the current chunk, because a model call cannot be
  interrupted part-way; cancelling a waiting one takes effect at once
- A "one sentence per line" toggle on the transcript, so a long result is not
  one unbroken wall of text. Copy text and Download .txt follow the view, and
  the choice is remembered
- The file-transcription choices — model, language, word timestamps, turbo,
  and vocabulary hints — are now remembered. They are stored by the server
  alongside the dictation settings, so they survive a reload, a restart, a
  cleared browser cache, and a different browser
- All fourteen languages Qwen3-ASR supports are now selectable — Arabic,
  Chinese, Dutch, Hindi, Japanese, Korean, Portuguese, and Turkish join the
  six that were already listed

### Changed

- The interface now has a primary path instead of showing every control it
  owns at once. What stays on screen is what changes per file — the drop
  zone, model, language, and word timestamps. Domain vocabulary, the full
  format list, and the size limit moved into a "More options" disclosure that
  opens itself whenever something inside it is set, so a setting that is
  doing something is never hidden
- Desktop dictation is one card of two lines rather than two paragraphs with
  three dropdowns permanently open beneath it. Its push-to-talk key, model,
  and language moved behind "Set up", which also means the dictation
  selectors and the file-transcription ones are no longer on screen together
- The macOS permission note appears only while a permission is actually
  missing, and names the ones being withheld instead of listing all three
- Speculative decoding is no longer offered in the interface. Its own label
  said it is slower than normal decoding, which made it a control whose
  honest description told people not to use it; the server still accepts the
  parameter, so it can return when it is genuinely faster
- The 4 GB per-file cap is now explained in "More options" and in the README,
  and the error explains that it protects against a staged upload needing
  twice the file's size in free disk space rather than being a model limit
- The web interface now says that Qwen Scribe is a menu-bar app, and that Open,
  Restart Server, and Quit live there — a tester reported being unable to find
  any way to quit or restart it
- Vocabulary hints are capped at 2000 characters on upload, matching the limit
  already applied to the stored setting; the hint is prepended to every chunk's
  prompt, so its cost is paid once per chunk for the whole file

### Fixed

- Quitting or stopping the app while a file was transcribing left the staged
  copy of that file in the temporary folder, where it stayed until a later
  start found it more than a day old. The copy a failed job keeps for Retry
  stayed behind the same way. The server now removes every staged copy as it
  shuts down. The cause: the worker's own cleanup never ran on a real quit,
  because uvicorn re-raises the termination signal the moment the shutdown
  hook returns, and only the queued jobs' files were being handled there
- A file dropped while a larger one was still uploading silently abandoned
  that upload: the page cancelled the in-flight request, a rule from the
  days of one job at a time. Uploads now wait their turn instead
- Dropping more than one file at once transcribed only the first, with no
  message about the others
- Word timestamps and SRT export now work for Japanese and Korean audio. The
  forced aligner needs the `nagisa` and `soynlp` tokenizers for those two
  languages; they were never installed, and the error told users to run a
  `pip install` that could not reach the app's own private environment
- A word-timestamp failure no longer destroys the transcription. The chunk is
  retried without timestamps, the finished text is kept and saved to history,
  and the transcript view explains why there is no `.srt`. That retry is also
  what tells a timestamp failure apart from a failing decoder: when it fails
  too, the job reports the real error rather than blaming the timestamps
- Retrying a large file no longer freezes the interface. The upload was
  copied while holding the lock that also serialises progress updates, the
  queue view, new uploads, and shutdown, so retrying a multi-gigabyte video
  stalled all of them for the length of the copy. Retry is also idempotent
  now: a double click queues one job, not two
- A job cancelled just as its last chunk finished could still complete and
  save itself to history after the interface had already reported it stopping
- The transcript header no longer breaks "Copy text" and "Download .txt"
  across two lines each when the filename is long
- `hidden` had no effect on the settings rows, because a class setting
  `display` outranks the browser's own rule for the attribute
## [0.2.1-beta.1] - 2026-08-02

### Fixed

- Speculative decoding now reuses the cached 0.6B model instead of loading a
  second copy into unified memory
- Queued uploads are removed during shutdown, worker-submission failures clean
  up immediately, and completed jobs are pruned as they finish
- Long Chinese, Japanese, and Korean transcripts no longer gain spaces at
  chunk boundaries; history search now handles Unicode case folding, and
  invalid numeric dates no longer break the history API
- Browser polling is single-flight, a newer upload cancels the older request,
  and submissions wait for the server-owned language configuration
- Quit and Stop requests end active microphone capture before waiting for the
  model server; delayed paste retries now revalidate focus, modifiers, and the
  clipboard before reporting success; the privacy prompt reflects the
  configurable hotkey
- Release tooling validates versions before destructive paths, preserves the
  submitted archive until a notarized replacement is verified, and refuses to
  overwrite already-published GitHub release assets; beta tags now create
  GitHub releases marked as pre-releases
- Privacy and security documentation now reflects the configurable
  push-to-talk key and the currently supported beta line

### Changed

- Speculative decoding is labeled experimental because the pinned upstream
  implementation currently benchmarks slower than normal decoding
- Documented that Japanese and Korean word timestamps need optional upstream
  tokenizer dependencies that are not yet included in the runtime lock

## [0.2.0-beta.1] - 2026-07-30

### Added

- Menu-bar status item with live dictation state, a push-to-talk key picker,
  and explicit Open, Restart Server, and Quit controls
- In-app dictation settings — push-to-talk key (right Command, right Option,
  or right Control), model, and language — persisted by the server and
  applied by the desktop helper within seconds
- Search across saved transcripts, matching filenames and full text
- Export of every saved transcript as one zip of plain-text files plus the
  complete JSON
- Tag-triggered release workflow that drafts a GitHub release with SHA-256
  checksums and provenance notes, and signs with a Developer ID when
  repository secrets are configured; `scripts/notarize.sh` and `RELEASING.md`
  cover the release-owner steps

### Changed

- The dictation card in the web interface shows the configured push-to-talk
  key instead of assuming right Command

## [0.1.0-beta.1] - 2026-07-29

First public beta. This is a source-only release: build the Mac apps locally
with `make app`. Signed and notarized binaries are planned for v0.2.

### Added

- Local audio and video transcription with Qwen3-ASR on MLX, using the 1.7B
  model for accuracy or the 0.6B model for speed
- Automatic language detection, optional forced language, vocabulary hints,
  word timestamps, and SRT export
- Automatic transcript history with reopen, individual delete, and delete-all
  controls
- System-wide hold-right-Command dictation with clipboard restoration
- Floating listening, transcribing, completion, and error HUD
- Reproducible source, app-bundle, and beta-archive build commands
- Repository publication checks and GitHub Actions CI
- Privacy, security, contribution, conduct, license, and third-party notices
- Local Host-header, cross-origin request, and browser security-header protection

### Fixed

- The Mac app now finds ffmpeg installed with MacPorts (/opt/local/bin) and,
  failing that, anywhere on the login shell's PATH — Finder launches previously
  saw only the Homebrew paths, so MacPorts users were told ffmpeg was missing
- Error messages and docs no longer assume Homebrew is the only way to install
  ffmpeg
- Right Command is now detected by its device-specific modifier bit, so holding
  the other Command key no longer swallows the key release and leaves dictation
  recording indefinitely
- Dictation no longer claims "Text inserted" when Accessibility access is
  missing; the transcript is left on the clipboard and the failure is reported
- Desktop dictation reports a restarted server instead of freezing for ten
  minutes, and cleans up its recording when stopped with SIGTERM
- The browser stops polling a job the server no longer has, and overlapping
  uploads can no longer strand a polling timer that re-renders the page forever
- Re-selecting the same file in the picker starts a new transcription again
- A partial transcript stays readable and exportable when a job fails part-way
- Subtitle export no longer inserts a space between every character for
  Chinese, Japanese, Korean, and Thai
- A damaged transcript file no longer makes the entire history return 500
- Transcript writes are flushed before the atomic rename, and a failed write no
  longer leaves an invisible `.json.tmp` orphan behind
- Deleting a transcript also drops the finished job, which was still serving the
  deleted text from memory
- Finished jobs are evicted, so a long-running server no longer retains every
  transcript it has ever produced in memory
- Stopping the server no longer silently runs the whole queue to completion
- Oversized uploads are refused before the request body is written to disk, and
  a rejected upload no longer leaves a partial temporary file
- `Stop Qwen Scribe` confirms the process actually exited instead of reporting
  success and leaving an orphan
- `make setup` replaces an environment broken by a Python upgrade instead of
  skipping installation and leaving it empty
- Release archives include `NOTICE`, as Apache-2.0 section 4(d) requires, and
  are named after the version of the app bundle they actually contain
- Made the native recorder the app bundle's declared main executable so macOS
  Accessibility, Input Monitoring, and Microphone permissions persist across
  normal stop/start cycles

### Security

- Removed the test-only `testserver` hostname from the production Host
  allow-list, which had left a permanent hole in the DNS-rebinding check
- Rejected requests now carry the same security headers as accepted ones

### Changed

- Documented minimum Python is now 3.12, matching what the pinned dependency
  lock can actually install; it previously promised 3.10
- The web interface takes its supported-format list from the server instead of
  a hardcoded copy that had drifted
- Added reviewed direct dependencies and a fully resolved runtime lock
- Removed remote web-font requests in favor of macOS system fonts
- Raised the documented and bundled minimum to macOS 14 for current MLX
- Mac app builds now create their own private environment rather than copying a
  developer `.venv`
- Model weights and generated app bundles are explicitly excluded from source

[Unreleased]: https://github.com/VladUZH/qwen-scribe/compare/v0.3.0-beta.1...HEAD
[0.3.0-beta.1]: https://github.com/VladUZH/qwen-scribe/compare/v0.2.2-beta.1...v0.3.0-beta.1
[0.2.2-beta.1]: https://github.com/VladUZH/qwen-scribe/compare/v0.2.1-beta.1...v0.2.2-beta.1
[0.2.1-beta.1]: https://github.com/VladUZH/qwen-scribe/compare/v0.2.0-beta.1...v0.2.1-beta.1
[0.2.0-beta.1]: https://github.com/VladUZH/qwen-scribe/compare/v0.1.0-beta.1...v0.2.0-beta.1
[0.1.0-beta.1]: https://github.com/VladUZH/qwen-scribe/releases/tag/v0.1.0-beta.1
