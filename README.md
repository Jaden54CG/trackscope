TRACKSCOPE — IMPROVED LOCAL SAMPLE MATCHING

Open Trackscope-improved.html in a modern desktop browser (Chrome, Edge, Safari, or Firefox). No install or account is required.

WHAT CHANGED
- The Find the sample workflow no longer accepts the first coarse chroma candidate automatically.
- It shortlists up to four candidates from the local Record Library.
- It runs the full alignment and sample-breakdown analysis against each shortlisted source.
- It ranks verified candidates using aligned duration and average alignment agreement, and shows evidence beside alternative candidates.
- Weak alignments are rejected instead of being presented as confirmed samples.
- The existing manual “I have both” workflow, waveform player, chop/tempo/pitch breakdown, demo, and local library are retained.

IMPORTANT LIMITATION
This is still a local-catalog matcher, not a global Shazam-style database. You must add the suspected original recording to the Library (or load both files in “I have both”). A song title or filename is not audio evidence. It does not yet search Spotify, YouTube, MusicBrainz, or a worldwide catalog, and it cannot identify every sample automatically. The current app's analysis can also be less reliable when a sample is heavily filtered, chopped, layered, or transformed beyond its matching range.

PRIVACY
Audio processing stays in the browser; files are not uploaded by this HTML app. Library files are stored in that browser's IndexedDB.

TEST STATUS
- JavaScript syntax check passed with Node.js.
- Source-level checks confirm the original analysis engine and UI remain present and the multi-candidate verification path is included.
- A real-world match test against the suspected Kanye West source has NOT been completed because the original source recording was not supplied. Do not treat the previous web-reported candidate as an audio-alignment result.
