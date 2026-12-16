# Privacy and local processing

Saamii processes practice audio locally in memory. The app does not upload
practice audio or save practice recordings, transcripts or reports to disk.
Session data is cleared when you discard/leave an attempt or close the app.
Operating-system paging and crash dumps are outside this application-level
guarantee.

Recording begins only when you choose **Start**. **Test microphone** is a
separate short sound check whose input is discarded. Cancel discards an
attempt; an interruption does not authorize automatic recording afterward.

Phase 1's **Copy report for feedback** writes an optional summary to the system
clipboard only when you choose it. It includes app version, passage references, duration
and fixed finding labels, without audio, transcripts, identifiers or personal
details. Copied text may remain in Windows clipboard history or synchronization
after Review closes. Review it before sharing; Saamii does not erase clipboard
history or automatically paste/submit it.

The imported Small model is stored locally for reuse. Prepared 0.5.0 also has a
separate optional six-file phoneme model/reference store with original notices.
It is off by default; explicit import and readiness checks start no recording.
Baseline word practice does not require those extra files. Word processing and
the optional check use local memory after Stop, and clear session data afterward;
neither saves/uploads your audio or recognized text. No user voice is used for
model training by the app. These word features are not in published 0.2.0.

Windows installation metadata and the local terms-acceptance receipt are separate
from practice data. The receipt records the terms revision and document hashes,
without your name, a timestamp or telemetry.

**Help → Check for updates** contacts the official public GitHub releases API
only when you choose it. An optional update download contacts GitHub's release
storage. No practice audio, transcript, report, passage selection, device ID or
personal path is attached. These services receive ordinary network/request
information, including your IP address. Startup does not check automatically.
Verified public installers use a separate local update cache. Cancelling before
launch removes that attempt's partial/saved file; an installer already launched
is retained so its wizard can finish after Saamii closes. Model storage is separate.

Opening a website, model download or email link is your explicit action and
uses the selected external service. GitHub downloads/issues, Hugging Face,
Tilawa's model host and email have their own privacy policies. The optional
model list merely displays pinned links; a file button opens a browser only
on your action. Saamii does not automatically submit feedback or crash reports.

Public GitHub issues are visible to other people. See [feedback guidance](SUPPORT.md)
before sharing details. Do not upload private recordings, transcripts, personal
file paths, unrelated screenshots or credentials.
