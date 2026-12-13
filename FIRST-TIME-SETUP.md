# Saamii 0.2.0: first-time setup

These instructions are for the installed Windows x64 app.
You do not need Python, uv, Visual Studio or a development environment.
All app features are free. Model downloads require internet access once;
normal practice runs locally afterward.

## Install

1. Download `Saamii-Setup-0.2.0.exe` from the [0.2.0 release](https://github.com/arham-rumi/saamii-windows-releases/releases/tag/v0.2.0).
   Keep the matching `Saamii-0.2.0-SHA256SUMS.txt` if checking your download.
2. Close Saamii, then run the installer. Recognized existing versions update in
   the same folder without uninstalling. Model files are kept. Read the recipient terms and Microsoft appendix, select
   the acceptance checkbox if you agree, then continue. Installation is per-user.
   The installer is unsigned, so Windows may show an unfamiliar-app warning.
3. Open Saamii from its installed shortcut. Its title/About should show 0.2.0.
   Keep **Tools → Sample preview** unchecked for real microphone practice.

The sources-and-notices ZIP contains matching third-party materials; it is
not another installer, a model pack or Saamii's original application source.
GitHub's automatic “Source code” archives are not the installer either.

## Download and import the recognition model

1. Open **Tools → Local model → Download links…**. Opening the list itself
   does not download anything. Each file button opens your default browser.
2. Download all three files below into one folder. You may use these direct
   publisher links instead. They pin the revision Saamii accepts; do not choose
   a newer revision, another model, `model.onnx` or a training dataset.

| Save as | Download | Bytes |
| --- | --- | ---: |
| `model.int8.onnx` | [Model](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/model.int8.onnx) | 36,081,762 |
| `tokens.txt` | [Tokens](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/tokens.txt) | 180 |
| `LICENSE` | [Original license](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/LICENSE) | 1,062 |

3. If a small file opens as text in your browser, save the actual file using
   its download/save option. Preserve its bytes and filename. Do not copy text
   into an editor or save a web page. In File Explorer, show file extensions
   to catch names such as `LICENSE.txt` or `tokens.txt.txt`.
4. Return to Saamii, choose **Tools → Local model → Import model…**, and select
   the folder containing the three files, rather than an individual file.
5. Wait for readiness. Import checks file sizes and SHA-256, copies the assets
   to your user-local model store and checks the native runtime. It starts no
   practice recording. **Tools → Local model → Check model** rechecks readiness.

The model remains stored locally for reuse. Do not delete its original license.
You do not need to repeat the download/import for each practice session.

## Check the microphone and practise

1. Connect the microphone/headset before selecting it. Use **Refresh** if it
   was connected after Saamii opened. A Bluetooth headset must expose an input
   microphone, not just headphone playback, in Windows Sound settings.
2. Select your input, choose **Test microphone**, speak briefly and check the
   level/status. This short test discards its input. A device name alone does
   not mean the microphone is working. If silent, check Windows microphone
   permission for desktop apps, the selected input, mute switch and connection.
3. Select 1–20 consecutive ayat within one surah, for Hafs 'an Asim practice.
   Start with a short passage you know. Choose **Prepare**, wait for **Start**,
   then choose **Start** to begin recording.
4. Choose **Stop** before the ten-minute limit and wait for the report. Reaching
   the recording limit ends/discards the attempt with an explanation, rather
   than producing a normal report. Feedback is provided only after Stop.
5. Review possible skips and uncertain/order notes. **Cancel** discards an
   attempt; **Record again** or **Change passage** clears the current report.
   Prepare and start each new attempt explicitly.

If the headset disconnects, Windows locks or the laptop sleeps, the attempt
may be discarded. Reconnect/unlock, return to setup, refresh/select the input
and prepare a fresh attempt. Reconnecting does not automatically record.

## If setup fails

- **Missing/different model files:** use the exact three links above, let all
  downloads finish, check filenames and import the folder again. No access key
  or paid model subscription is part of Saamii's setup.
- **Browser/network download failure:** retry the pinned publisher links in your
  browser later. Downloading a different model will not satisfy verification.
- **Storage/import failure:** check free disk space and write access to your
  user profile. Do not run multiple imports at the same time.
- **Preparation/runtime failure:** use Check model, confirm the input device,
  then retry. Record the visible message if it persists; do not attach private
  recordings, transcripts or unrelated desktop information.

## Optional checksum check

In PowerShell, open the folder holding your installer and companion ZIP:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Saamii-Setup-0.2.0.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Saamii-0.2.0-sources-and-notices.zip
```

Compare each result with the release's checksum file; letter case is irrelevant.
A checksum detects mismatched bytes; it is not a code-signing signature.
Model import performs its own integrity check against these pinned values:

```text
88f9df290d57b8890275d79187b77515aeeb12626a42bc76cbd0f8bfcaff00f0  model.int8.onnx
75b53814499cee84a07c7b7a318524d30bcaf84273c0f8b28a04176023e8c74f  tokens.txt
3a9d79091d3c680c22dfa9af3dc8dfa12e62f6f9eb94bad36361393453a5583c  LICENSE
```

Saamii can miss omissions or give false warnings. It does not assess
individual missing words, pronunciation or tajweed, and cannot certify correct
recitation. Processing is local; practice audio, transcripts and reports are
not saved by the app or uploaded. The public model persists separately;
operating-system paging/crash dumps are outside that application-level guarantee.

## Share feedback safely

In Review, choose **Copy report for feedback**. The summary contains version,
passage references, duration and findings, without recordings or personal details.
Copied text remains on your clipboard after Review closes.

Choose **Help → Report a problem…**, then **Open GitHub issue forms**. Paste
the summary into the relevant form and add what you actually recited. Review
your text first: GitHub issues are public. Saamii submits nothing automatically.

## Check for app updates

Open **Help → Check for updates…** while Setup or Review is idle. A check
contacts the official public GitHub release API; startup does not check. If a
newer regular release is available, choose **Download update**, wait for size/
SHA-256 verification, then choose **Install and close Saamii**. Complete the
normal wizard. Models stay in their separate store; do not uninstall first.

Close the update dialog to cancel or choose Not now after downloading. No
practice data is attached. Source/portable copies can view releases in a browser
but in-place installation requires the installed Windows app.

The 0.1.31 app predates this feature: install 0.2.0 manually once to obtain it.
