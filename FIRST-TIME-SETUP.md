> **Prepared 0.5.0 guide — not a public download announcement.**
> Published 0.2.0 users should follow the [0.2.0 setup guide](https://github.com/arham-rumi/saamii-windows-releases/blob/v0.2.0/FIRST-TIME-SETUP.md).
> The word features below require the separately prepared 0.5.0 build.

# Saamii 0.5.0: install, upgrade and model setup

Windows x64. All features are free. Python, uv and Visual Studio are not required
on a recipient PC. These instructions apply to the installed 0.5.0 app; check the
[official release list](https://github.com/arham-rumi/saamii-windows-releases/releases)
for available downloads. Models are separate first-time imports. Practice works
offline after the models you use are ready.

## Install or upgrade

1. Use the matching `Saamii-Setup-0.5.0.exe`,
   `Saamii-0.5.0-sources-and-notices.zip` and `Saamii-0.5.0-SHA256SUMS.txt` attachments.
   The companion contains separately licensed library sources/notices, not app
   source, models or another installer. GitHub's automatic source ZIP is different.
2. Close Saamii and run setup. Recognized versions upgrade in the existing folder
   without manual uninstall; model files stay in their separate store. Read the
   recipient terms and Microsoft appendix, accept if you agree, then install.
   Installation is per-user; the unsigned installer may trigger a Windows warning.
3. Open the installed shortcut and check **Help → About Saamii** for **0.5.0**.
   Keep Sample preview off for real practice. The main screen is Phase 1;
   experimental word practice opens separately from Tools.

The checked application payload needs about **134.4 MiB**, plus models, installer
temporary space and any downloaded update cache. Small's three files total about
**34.4 MiB**; the six optional files add about **73.1 MiB**. These disk figures are
not RAM requirements or minimum-hardware guarantees.

## Required Small model for real practice

Use **Tools → Local model → Download links** or these pinned publisher URLs.
Save all three exact filenames into one folder, then choose **Import model** and
select that folder. Existing users can reuse the verified model already installed.

| Save as | Download | Bytes |
| --- | --- | ---: |
| `model.int8.onnx` | [Small model](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/model.int8.onnx) | 36,081,762 |
| `tokens.txt` | [Tokens](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/tokens.txt) | 180 |
| `LICENSE` | [Original MIT license](https://huggingface.co/Abdou/quran-asr-small/resolve/004f898639f3127a74eac1b898a2cb3ef0b5268d/LICENSE) | 1,062 |

If a file opens as text, save its actual original file; do not copy it into an
editor or save an HTML page. Show filename extensions to catch doubled `.txt`
suffixes. Imports verify size and SHA-256, store the public files locally and check
the native runtime. **Check model** rechecks readiness without recording.

Small file hashes:

```text
88f9df290d57b8890275d79187b77515aeeb12626a42bc76cbd0f8bfcaff00f0  model.int8.onnx
75b53814499cee84a07c7b7a318524d30bcaf84273c0f8b28a04176023e8c74f  tokens.txt
3a9d79091d3c680c22dfa9af3dc8dfa12e62f6f9eb94bad36361393453a5583c  LICENSE
```

## Optional phoneme-content model

You can skip this section and still use Phase 1 and baseline experimental word
practice. The optional check is **off by default** and never confirms a word,
repair, pronunciation or tajweed. It can only change qualifying baseline gaps to
uncertain. It currently accepts **one selected ayah and a whole recording of at
most 20 seconds**.

1. Open **Tools → Word practice (experimental)** and enable **Optional
   phoneme-content check** to reveal its model panel.
2. Use that panel's **Download links**, or save these six pinned files into a
   **separate folder** from Small. The two models' `LICENSE` files are different.

| Save as | Download | Bytes |
| --- | --- | ---: |
| `model.onnx` | [Tilawa v3 Full INT8](https://tilawa.dev/v3/models/tilawa-v3-full-c16-l256-int8/1/model.onnx) | 68,114,094 |
| `ref-v3.json` | [Reference](https://raw.githubusercontent.com/yazinsai/tilawa/da592978384ef060fb5a752b2d4c94739b1c00fa/packages/tilawa-core/assets/ref-v3.json) | 8,517,268 |
| `models-v3.json` | [Registry](https://raw.githubusercontent.com/yazinsai/tilawa/da592978384ef060fb5a752b2d4c94739b1c00fa/packages/tilawa-core/src/models-v3.json) | 34,800 |
| `LICENSE` | [Original MIT license](https://raw.githubusercontent.com/yazinsai/tilawa/da592978384ef060fb5a752b2d4c94739b1c00fa/LICENSE) | 1,065 |
| `NOTICE.md` | [Original notices](https://raw.githubusercontent.com/yazinsai/tilawa/da592978384ef060fb5a752b2d4c94739b1c00fa/NOTICE.md) | 7,256 |
| `model-card.md` | [Original model card](https://raw.githubusercontent.com/yazinsai/tilawa/da592978384ef060fb5a752b2d4c94739b1c00fa/docs/model-card.md) | 19,405 |

3. Choose **Import phoneme files…**, select that six-file folder and wait. The app
   verifies every size/hash and checks the native runtime. **Check phoneme files**
   rechecks it; readiness states that no recording was started. Keep all original
   notices: selected weights use CC BY 4.0; SDK/generated reference uses MIT with
   underlying Tanzil provenance. This optional model does not replace Small.
4. For its content check, select exactly one ayah and stop within 20 seconds.
   Longer recordings, multi-ayah passages, unavailable files or an optional failure
   retain baseline evidence with an explanatory status. You can turn the option
   off; closing and reopening word practice starts it off again.

Exact optional-file hashes:

```text
411d8e8b2767953c456bb0fe1daa937b7de8631f8e88e8fbed647c3b09c4f6b0  model.onnx
9e9cdfa8e6cf394306b0980d9a0db33040aa187fbb1ad2c797271eaf555ed077  ref-v3.json
98a1de9211291d36320c766399f946c531da7b515200aadeed28631515674f03  models-v3.json
aaba1020f09b4d3798b1d6965d7ead0c0ddbaf5252a949fa5cc8120c2b8f27e5  LICENSE
d0ab594f055ec8075648c309938850e198f557ac89619f5509b44b1e42ef6adf  NOTICE.md
ed9b3edb339e5bff92ef09111ba2cf05c8394555556c11a0a509e06aa061e464  model-card.md
```

## Select an input and practise

1. Connect a working microphone/headset, then **Refresh** and select it. A Bluetooth
   headset needs an input microphone, not just playback. **Test microphone** is a
   short discarded sound check; a listed device alone does not establish that it
   works. Check its connection, mute control and Windows input/permission settings
   if no level is detected.
2. Use a passage in Hafs 'an Asim and choose the appropriate flow:
   **Phase 1** uses up to 20 consecutive ayat in one surah; **Tools → Word practice
   (experimental)** uses up to 256 selected words. There is no selectable riwayah
   setting or automatic riwayah assessment.
3. **Prepare** checks readiness without recording. Wait for **Start**, then choose
   it yourself. Recite and press **Stop**: before ten minutes for Phase 1, before
   60 seconds for baseline word practice, and within 20 seconds/one ayah for the
   optional check. Reaching a recording cap discards the attempt. Feedback follows
   Stop and processing; it is never live correction while reciting.
4. Read evidence labels carefully. **Text match** is recognized text support;
   **Could not confirm this word** can reflect an omission or recognition loss;
   **Uncertain** remains unresolved. Optional content never becomes a confirmed
   repair. Insufficient passage support can withhold a word assessment altogether.
5. **Cancel** discards the attempt. Retry/change passage starts a fresh attempt;
   disconnect/lock/sleep may discard it, and reconnecting never authorizes automatic
   recording. Keep original notices with imported models.

If optional preparation fails, turn that option off to continue with baseline
word practice; if Small fails, import its matching files and recheck. Do not replace
either model with an arbitrary newer export. No API key, payment or paid model
subscription is needed. Report persistent messages in writing without private audio.

## Integrity, privacy and updates

Compare your installer and companion with the matching attached checksum file:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Saamii-Setup-0.5.0.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Saamii-0.5.0-sources-and-notices.zip
```

Checksums detect mismatched bytes; they are not code signatures. Imports perform
their own model integrity checks. Practice audio/recognition data stay local in
memory and are not saved or uploaded by the app. Imported models and installation/
update metadata persist separately; OS paging/crash dumps are outside that promise.
Opening a download link contacts its publisher. No network download starts merely
by showing the file list or practising with ready models.

**Help → Check for updates** explicitly contacts the public GitHub release API.
It offers newer regular releases only, not unpublished builds or GitHub prereleases.
An optional update download is verified before **Install and close Saamii** opens
the normal wizard. It is not a silent installation; models remain separate.
Before 0.2.0, install a newer release manually once to obtain the update checker.

**Help → Report a problem** opens the [public issue forms](https://github.com/arham-rumi/saamii-windows-releases/issues/new/choose).
For word feedback, use the general setup/session form and identify **Word practice**,
the optional checkbox state, version, passage and visible message. Do not attach
recordings, private transcripts, personal paths, credentials or unrelated screenshots.
Phase 1's **Copy report for feedback** is optional; review clipboard contents before
sharing, since Windows may keep history/sync. The app submits nothing automatically.

## Experimental limits

Findings can be wrong. Word-omission accuracy on natural learners is not established;
repeated words, repairs and weak recognition remain difficult. Pronunciation/tajweed
and recitation correctness are not assessed. The present 0.5.0 checks include
installed setup and controlled replay; the grouped live headset word recording →
Stop → Review, fresh system/accessibility checks, broader capacity and clean-Windows
offline acceptance remain pending. Use Saamii alongside a qualified Quran teacher.
