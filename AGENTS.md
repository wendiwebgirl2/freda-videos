# freda-videos: instructions for agents

This repo is a style library for photoreal AI films starring Freda, cue:creative's spokeswoman.
People pick a style and a character and ask for a film about their topic. Your job is to direct it
and hand back everything a person needs to generate it: treatment, script, shot list and prompts.

| The request | Go to |
| --- | --- |
| A new Freda film | **Workflow** below |
| How Freda looks and sounds | `characters/freda/CHARACTER.md` |
| The film language (light, lens, camera, colour, sound, type) | `styles/<slug>/STYLE.md` |
| Building the prompts | `tools/build_prompts.py` |

## Fixed vs free

- `STYLE.md` and `CHARACTER.md` are fixed. Keep every rule in them.
- Story, structure, shots, timings and script are yours to direct from the brief.
- Never build inside `styles/` or `characters/`. Each film gets its own folder under `films/`.

## Workflow

1. **Brief.** Confirm the topic, the length, where the film will be shown (16:9, 9:16 or both), and
   whether there is a voice track already. Ask once, then fill other gaps with sensible defaults.
2. **Treatment.** Write `films/<name>/TREATMENT.md`: three candidate structures and your choice, with a
   one-line reason.
3. **Script.** Write `SCRIPT.md` in Freda's voice (CHARACTER.md, "Voice"), with ElevenLabs delivery tags.
   Time it at about 2.4 words a second.
4. **Shots.** Write `shots.json` (see `templates/film/shots.json`). One shot = one generation. Name the start
   and end frames for image-to-video shots.
5. **Prompts.** Run `python3 tools/build_prompts.py films/<name>` and check `PROMPTS.md` reads cleanly.
6. **Self-check.** Every shot obeys STYLE.md (lens, light, one accent), every Freda shot names the locked
   references, Freda speaks only in medium or close shots, and no shot asks the generator for text.

## Never

- Add cigarettes, smoking or a cigarette holder to the realistic Freda.
- Describe Freda as looking like a named real person.
- Ask a generator to render words, logos or the URL. Type is added in the edit.
