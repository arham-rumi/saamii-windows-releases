# Credits and third-party materials

Saamii is developed and published by [Arham Rumi](https://arhamrumi.com/).
Thank you to the maintainers and communities making local Quran practice
software possible. These acknowledgements do not imply endorsement.

- **Quran text and metadata:** [Tanzil Project](https://tanzil.net/).
  Saamii preserves the displayed Uthmani text unchanged. The supplied text and
  separately attributed metadata retain their CC Attribution 3.0 notices;
  adapted Latin display spellings are identified in the metadata notice.
- **Arabic typography:** Scheherazade New by SIL, under the SIL Open Font License.
- **Recognition model:** [Abdou's Quran ASR Small](https://huggingface.co/Abdou/quran-asr-small),
  with its original MIT notice retained alongside the imported model. Use the
  exact pinned files listed in [setup](FIRST-TIME-SETUP.md).
- **Optional phoneme-content assets in prepared 0.5.0:**
  [Tilawa v3 Full](https://github.com/yazinsai/tilawa/tree/da592978384ef060fb5a752b2d4c94739b1c00fa),
  by yazinsai and contributors. The unchanged selected INT8 version-1 weights
  are declared CC BY 4.0 in the pinned model card; SDK/generated reference uses
  MIT with underlying Tanzil provenance. Preserve the imported LICENSE,
  NOTICE.md and model-card.md. Saamii uses its own bounded interpretation and
  frontend; upstream SDK/generator/Node runtime and historical teacher/NPL assets
  are not bundled. The [six pinned files](FIRST-TIME-SETUP.md#optional-phoneme-content-model)
  are separate imports. The optional check does not assess pronunciation or tajweed.
  These features are not in the published 0.2.0 app.
- **Recognition and audio libraries:** sherpa-onnx, ONNX Runtime,
  kaldi-native-fbank, NumPy, sounddevice and PortAudio, including their
  incorporated components and notices.
- **Desktop and build tools:** Python, Qt for Python (PySide6 and Shiboken6),
  uv, Ruff, Hatchling, PyInstaller and NSIS. Qt libraries remain replaceable.
- **Microsoft runtime components:** retain their own terms and notices.
- **Community:** Quran text and recitation researchers, accessibility reviewers,
  testers and open-source maintainers. Pullio inspired the project's desktop
  structure and interface work.

Use **Help → Credits and third-party notices** in the installed app and the
matching `Saamii-<version>-sources-and-notices.zip` release asset for full
notices, corresponding library sources and build information. This summary
does not replace those materials or the installer terms. Download the companion
for the same version as your installer.

All Saamii features remain free. Saamii's original application source remains
proprietary; free access does not grant an open-source license to that code.
The separate rights of third-party materials are preserved.
