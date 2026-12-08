# Privacy and local processing

Saamii processes practice audio locally in memory. The app does not upload
practice audio or save practice recordings, transcripts or reports to disk.
Session data is cleared when you discard/leave an attempt or close the app.
Operating-system paging and crash dumps are outside this application-level
guarantee.

Recording begins only when you choose **Start**. **Test microphone** is a
separate short sound check whose input is discarded. Cancel discards an
attempt; an interruption does not authorize automatic recording afterward.

The imported public recognition model is stored locally for reuse. Windows
installation metadata and the local terms-acceptance receipt are separate
from practice data. The receipt records the terms revision and document hashes,
without your name, a timestamp or telemetry.

Opening a website, model download or email link is your explicit action and
uses the selected external service. GitHub downloads/issues, Hugging Face
downloads and email have their own privacy policies. Saamii does not
automatically submit feedback or crash reports.

Public GitHub issues are visible to other people. See [feedback guidance](SUPPORT.md)
before sharing details. Do not upload private recordings, transcripts, personal
file paths, unrelated screenshots or credentials.
