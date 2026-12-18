---
name: transcript-to-captions
description: "Turn speech recognition output into timed transcript and captions with a review queue."
---

# Transcript To Captions

Keep raw recognition and corrected text as separate outputs. Use a glossary for names and loanwords, and resolve low confidence lines against the audio. Mark unresolved spans with their time range rather than guessing.

For captions, break on phrases, keep cue timing monotonic, and check reading load at export size. Preserve code-switching when requested. Treat speaker labels as provisional unless audible or supplied.

Deliver the cleaned transcript, caption file if requested, and flagged intervals. Example: a Roman Urdu sentence with “the application deadline” can retain the English phrase as a single readable cue where timing permits.
