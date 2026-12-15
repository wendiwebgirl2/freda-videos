# Freda

cue:creative's lobby mannequin, reimagined as cue:cast's realistic 2027 spokeswoman. She keeps the
mannequin's red hair, pearls and dry 1950s wit.

Master reference: `refs/freda-2027-turnaround.png` (front, side, back). Mannequin references:
`refs/mannequin-*.jpg`.

## Look

| Element | Realistic Freda (2027) | Carried over from the mannequin |
| --- | --- | --- |
| Age and presence | Early 40s, poised, confident, a hint of a knowing smile | The calm, unbothered stare |
| Face | Oval face, high cheekbones, green-grey eyes, natural brows, light freckles allowed | Blue-grey eyes and arched brows as the starting point |
| Hair | Deep auburn to copper red, chin-to-shoulder length, full voluminous curls with a side part | The red curled bob: her signature |
| Makeup | Soft matte skin, defined lashes, warm brick-red lip | The red lip, matched to brick red `#9c1b1f` |
| Wardrobe | Burgundy wool-blend suit: single-button blazer, matching scoop-neck top, high-waist wide-leg trousers, brown leather belt, black pointed pumps | The 1950s suiting silhouette, modernised |
| Jewellery | Fine gold chain with small pearls, pearl stud earrings, gold watch, thin gold bracelet | Pearls, always |

## Locking the face

Do this once, before any film:

1. Generate 4 to 6 portraits with `lock_prompt` and `lock_negative` from `character.json`. Attach the turnaround sheet as a
   **character or face reference only, at low strength**, never as a style reference: an illustrated reference pulls the
   output toward illustration. `refs/freda-2027-sheet-illustrated.png` is for wardrobe and poses only.
2. Pick one face. Save it as `refs/locked/front-closeup.png`.
3. From that face, make the matching set with the `lock_set` prompts: `three-quarter.png`, `full-standing.png`, `seated-couch.png`.
4. Every later shot of the realistic Freda attaches these files. Replace them only on purpose.

## Voice

- **Personality:** dry 1950s wit, optimistic, unflappable. Opens with "Darlings."
- **Sound:** a woman in her 40s, warm alto, mid-Atlantic polish, unhurried.
- **Voice model:** her own ElevenLabs voice, built in Voice Design. Not the Justin Case narrator voice.
- **Writing:** short sentences, one wry line per beat, never sarcastic about the customer.

## Avoid

- Cigarettes, smoking or a cigarette holder. The mannequin's prop doesn't carry over.
- A face that resembles any real actress or public figure.
- Glossy "AI influencer" skin, heavy contour, a fashion-editorial pout. She reads as a capable professional.
- Any change to hair colour or length between shots.
