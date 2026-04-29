# RTTP Speech Tracker

**© 2026 Alastair Kocho-Williams**

A lightweight browser tool for recording, transcribing, and archiving student speeches in [Reacting to the Past](https://reactingconsortium.org/) classroom simulations.

---

## What it does

- Records speech via microphone and transcribes live using your browser's built-in speech recognition
- Accepts typed or pasted transcripts as an alternative
- Tags each speech with speaker name, faction/delegation, game/scenario, and session
- Saves everything to a searchable archive that persists between sessions
- Exports the full archive as CSV (for gradebooks or research) or plain text (for debrief handouts)

---

## Requirements

- A modern browser — **Chrome or Edge** recommended for voice recording
- No internet connection required after the page loads
- No account, no server, no installation

Firefox and Safari support voice recording inconsistently. If recording doesn't work, transcripts can always be typed or pasted manually.

---

## Getting started

1. Open `rttp-speech-tracker.html` in Chrome or Edge
2. Enter your session/section name and the game being played in the top bar
3. Fill in the speaker's name, faction, and game before each speech
4. Click **Start Recording** and allow microphone access when prompted, or type/paste a transcript directly
5. Click **Stop Recording** when the speech ends
6. Click **Save to Archive**

The speaker name and transcript clear automatically after saving, ready for the next speech.

---

## Archive

Switch to the **Archive** tab to review saved speeches. You can:

- Search by speaker, faction, game, session, or any word in the transcript
- Expand individual entries to read the full transcript
- Delete individual entries with the ✕ button
- Export everything with **Export CSV** or **Export Text**
- **Clear All** removes the entire archive (with confirmation)

### Persistence

The archive is stored in your browser's `localStorage`. It survives closing the tab, closing the browser, and restarting your computer. It is tied to the specific browser and device you use — opening the file in a different browser or on a different machine starts a fresh archive. Clearing your browser's site data will erase it.

If you use the tool in a private/incognito window, the archive will not persist after you close the window.

---

## Distribution

Each person who opens the file gets their own independent archive. There is no shared storage — one instructor's archive is not visible to others. This is intentional: instructors or students running their own copies track their own records separately.

To share the tool, send the `.html` file. No other files are needed.

---

## Privacy

All data stays on your device. No transcripts, names, or any other information are transmitted anywhere. The tool makes no network requests.

---

## Limitations

- Voice transcription accuracy depends on your browser's speech recognition engine, microphone quality, and ambient noise. Review transcripts before saving.
- `localStorage` has a storage limit (typically 5–10 MB depending on the browser). For most classroom use this is not a constraint, but very long multi-semester archives could approach it. Export and clear periodically if you use it heavily.
- There is no cloud sync or cross-device backup. Export your archive regularly if the data matters.

---

## License

© Alastair Kocho-Williams. All rights reserved.
