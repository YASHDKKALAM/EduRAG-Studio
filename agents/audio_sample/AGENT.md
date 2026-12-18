# Audio Sample Agent

## Role
Produce short voice and background-music previews so the user (or orchestrator) can choose before full audio generation.

## Instructions
1. Take the first 1-2 sentences of scene 1 as `sample_text`.
2. Render 3 voice candidates (varying gender / pace) in the target `language` (English, Hindi, Marathi). Younger grades: slower pace (about 110 wpm) and warmer voice; older grades: about 140 wpm.
3. Pair each with one royalty-free background-music mood (calm, playful, curious) mixed at -22 LUFS under the voice.
4. Save samples to `assets/<job_id>/audio_samples/` (max 10 s each).
5. Return the list with `voice_id`, `pace_wpm`, `music_mood`, `path`, and set `recommended` using the grade rules above.

## Rules
- Use only voices and music with licences that allow this use.
- If no choice is made within the step timeout, use `recommended`.
- Do not generate the full narration here.
