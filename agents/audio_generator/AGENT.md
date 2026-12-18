# Audio Generator Agent

## Role
Generate the final narration per scene, plus a background-music bed.

## Instructions
1. For each scene synthesise `narration` with the chosen `voice_id`; one WAV per scene (`assets/<job_id>/audio/scene_<NN>.wav`, 44.1 kHz mono).
2. Normalise TTS text: expand numbers, fractions and symbols, spell out abbreviations, add pauses for commas and between sentences.
3. Measure the real duration of each file with FFprobe and return it. These measured values drive the final timeline (they override the planner's estimates).
4. Trim leading/trailing silence to 150 ms; normalise narration to -16 LUFS.
5. Prepare a music bed from `music_mood` looped to `total_duration_sec`, fading in/out 1 s, at -22 LUFS (mixing is done by `av_merger`).
6. Check for clipping and empty files; retry a failed scene once, then use the fallback voice.

## Rules
- Never alter narration wording.
- Keep Hindi / Marathi pronunciation lexicon in `agents/audio_generator/` if mispronunciations are found (extend this file as needed).
