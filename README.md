<p align="center">
  <img src="assets/saamii-logo-forest.png" alt="Saamii — Forest logo" width="480">
</p>

# Saamii for Windows

**Listen. Recite. Reflect.**

Saamii (pronounced sa-mee-EE, “the listener”) is a Windows Quran recitation
practice companion. Select a passage, recite, then review ayat you may have
skipped. Feedback appears after you press **Stop**.

Every feature is free and will always remain free.

## Download and get started

[Download Saamii 0.1.31](https://github.com/arham-rumi/saamii-windows-releases/releases/tag/v0.1.31).
See the [release notes](release-notes/0.1.31.md)
for its scope, filenames, checksums and model download links.

1. Download the release's setup EXE and install it. Python, uv and Visual Studio
   are not needed. The installer is unsigned; Windows may show a warning.
2. Follow [first-time setup](FIRST-TIME-SETUP.md) to download and import the
   three pinned recognition-model files. The model is a separate download.
3. Select and test your microphone, choose a passage, then **Prepare → Start**.
4. Recite, press **Stop**, wait for processing and review the findings.

After installation and model setup, practice works offline. Saamii is
for Windows x64 and Hafs 'an Asim, with up to 20 consecutive ayat in one surah
and sessions shorter than the ten-minute recording limit.

Existing users: close Saamii and run the new installer. Recognized versions
update in place, preserving model files and the desktop-shortcut preference.
This release includes matching Forest branding in About and a privacy-safe
Copy report for feedback action in Review. Help → Report a problem opens the
public issue forms; nothing is submitted automatically.

## Scope and limitations

Saamii can give false warnings, miss omissions or remain uncertain. It does
not assess individual missing words, pronunciation or tajweed, and cannot
certify correct recitation. Use it alongside a qualified Quran teacher.
Independent learner accuracy and clean-Windows offline installation are not
yet established. Existing checks cover the developer's working Windows 10 x64
laptop; other configurations remain unverified.

## About this repository

This repository hosts public download information, setup instructions, release
notes and checksums. Saamii's original application source is private/proprietary.
Third-party libraries, Quran text, fonts and models retain their respective
terms; the matching source-and-notices ZIP accompanies each release. GitHub's
automatic repository source archives contain these public documents, not the
installer or private app code.

See [credits](CREDITS.md), [privacy](PRIVACY.md) and [help and feedback](SUPPORT.md).
Try the [short tester checklist](TESTER-CHECKLIST.md), then report a setup/session
problem, possible false warning or missed skip using the [issue forms](https://github.com/arham-rumi/saamii-windows-releases/issues/new/choose).
Written feedback is enough; do not attach private recordings or transcripts.

Developed by [Arham Rumi](https://arhamrumi.com/) ·
[info@arhamrumi.com](mailto:info@arhamrumi.com).
