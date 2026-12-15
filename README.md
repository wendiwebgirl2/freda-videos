# freda-videos

Style library for cue:creative's live-action AI films starring **Freda**, the cue:cast spokeswoman.

It works like [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar): a style is a fixed film language
(`styles/<slug>/STYLE.md`), and each film is a brief that uses it. The difference is the output. Lemo-opuscar
films are drawn in code; these films are photoreal, so this repo produces **prompts, shot lists and scripts**
for image and video generators (start/end-frame image-to-video, plus HeyGen or Hedra for talking shots).

## What's here

| Folder | What it holds |
| --- | --- |
| `styles/lobby-studio/` | **Lobby Studio**: the cinematic, studio-lit style for every Freda film. `STYLE.md` + `style.json` + lobby reference photos |
| `characters/freda/` | Freda's look bible (`CHARACTER.md`), the prompt tokens that keep her consistent (`character.json`), and reference images |
| `films/<name>/` | One folder per film: `TREATMENT.md`, `SCRIPT.md`, `shots.json`, and the generated `PROMPTS.md` |
| `tools/build_prompts.py` | Builds a film's `PROMPTS.md` from its `shots.json` + the style + the character |
| `templates/` | Starting files for a new film |

## Make a film

1. Copy `templates/film/` to `films/<new-name>/`.
2. Write `TREATMENT.md` and `SCRIPT.md` (Freda's voice: see `characters/freda/CHARACTER.md`).
3. List the shots in `shots.json`.
4. Build the prompts:

   ```
   python3 tools/build_prompts.py films/<new-name>
   ```

5. Generate each shot from `PROMPTS.md`, always attaching the reference images it names.

## Films

| Film | Status |
| --- | --- |
| `films/freda-debut/` | The mannequin-to-woman transformation and cue:cast introduction. Prompts ready; all reference frames locked (close-up, three-quarter, full-standing, seated, mannequin) |

## Rules that apply to every film

- Lock Freda's face first (see `characters/freda/CHARACTER.md`, "Locking the face"), and generate every later shot from the locked images.
- No cigarettes or smoking props on the realistic Freda.
- No text inside generated frames. All type is added in the edit.
- Freda's face is original. It must not resemble any real actress or public figure.
