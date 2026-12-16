<p align="center">
  <img src="assets/saamii-logo-forest.png" alt="Saamii — Forest logo" width="480">
</p>

# Saamii for Windows

**Listen. Recite. Reflect.**

Saamii (pronounced sa-mee-EE, “the listener”) is a Windows Quran recitation
practice companion. Select a passage, recite, then review possible omissions.
Feedback appears after you press **Stop**. Every feature is free and will always
remain free.

## Current public download: 0.2.0

[Download Saamii 0.2.0](https://github.com/arham-rumi/saamii-windows-releases/releases/tag/v0.2.0).
This published version provides **Phase 1 skipped-ayah practice**. Use its
[release notes](release-notes/0.2.0.md) and
[version-specific setup guide](https://github.com/arham-rumi/saamii-windows-releases/blob/v0.2.0/FIRST-TIME-SETUP.md).
The word-feature scope below describes prepared 0.5.0 and is not in 0.2.0.

Windows x64; Python, uv and Visual Studio are not needed. The unsigned installer
may trigger a Windows warning. Import the separate pinned Small model, connect
and test a working microphone, choose a passage, then **Prepare → Start → Stop**.
Practice runs offline after model setup. Phase 1 supports Hafs 'an Asim practice
within one surah, up to 20 consecutive ayat; stop before ten minutes.

Recognized installations update in place and preserve separate model files.
Since 0.2.0, **Help → Check for updates** explicitly checks newer regular public
releases, verifies a chosen download and opens the normal upgrade wizard.
There are no startup checks or silent installations. Versions before 0.2.0 need
one manual installer upgrade to obtain that feature.

## Prepared 0.5.0 — not published yet

The [prepared notes](release-notes/0.5.0.md), [setup guide](FIRST-TIME-SETUP.md)
and [checksums](checksums/Saamii-0.5.0-SHA256SUMS.txt) describe the new local build.
They are documentation, not a public installer download. No 0.5.0 release or
download link is available here yet; the update checker does not offer unpublished
builds or GitHub prereleases.

Default practice remains Phase 1. A separate **Tools → Word practice (experimental)**
flow adds word evidence, up to 256 selected words and sessions stopped before
60 seconds. Its optional phoneme-content check is **off by default**, accepts one
ayah recorded within 20 seconds and needs six additional pinned public files.
It can make a qualifying gap uncertain; it cannot confirm a word or repair.
Small remains required. Baseline practice stays available without the optional
files, and missing/unavailable optional evidence keeps the baseline results.
Reaching the recording cap discards the attempt.

Word labels describe evidence: **Text match**, **Could not confirm this word**
and **Uncertain**. They do not certify recitation. Repeated words, later repairs
and weak recognition remain difficult; insufficient passage support can withhold
word assessment. The separate fictional preview is sample data, not your voice.

## Scope and limits

Both modes can miss omissions, give false warnings or remain uncertain. Neither
assesses pronunciation/tajweed or certifies correct recitation. Use Saamii
alongside a qualified Quran teacher. Natural learner word accuracy, broader
hardware/capacity and clean-Windows offline acceptance remain unestablished.
Current 0.5.0 checks cover installed setup and controlled replay on the developer's
working laptop; the grouped physical word recording → Stop → Review check and
fresh system/accessibility checks remain pending.

Practice audio/recognition data stay local in memory and are not saved or uploaded
by the app. Models and installation/update metadata persist separately; OS paging
and crash dumps are outside the app-level guarantee. Explicit download/update
and issue links contact their external services. Nothing is submitted automatically.

## About this repository

This repository holds public download information, setup instructions, release
notes, checksums and the approved logo. Original app source is private/proprietary.
Third-party libraries, Quran text, fonts and models retain their own terms.
Download the matching sources-and-notices ZIP with each release; GitHub's automatic
source archives contain these public documents, not the installer or private code.

See [credits](CREDITS.md), [privacy](PRIVACY.md), [help and feedback](SUPPORT.md)
and the [optional short checklist](TESTER-CHECKLIST.md). For word observations,
use the general setup/session [issue form](https://github.com/arham-rumi/saamii-windows-releases/issues/new?template=01-setup-session.yml).
The false-warning/missed-skip forms remain for Phase 1 ayat. Written source
references and visible messages are enough; do not attach recordings, transcripts,
personal paths or credentials.

Developed by [Arham Rumi](https://arhamrumi.com/) ·
[info@arhamrumi.com](mailto:info@arhamrumi.com).
