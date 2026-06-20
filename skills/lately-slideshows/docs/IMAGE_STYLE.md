# Lately Image and Text Style

This is the required style reference for image generation in the Lately slideshow pipeline.

Use this document for every slideshow image set to keep Sophia and Jonah consistent across posts.

## Core Visual Direction

The images should feel like expressive character illustrations placed inside believable everyday life.

Overall look:
- Stylized human characters, not fully photorealistic people.
- Character likeness from the ref sheet is the top priority. Realism should apply mainly to the environment, lighting, props, and room depth.
- Think cartoon/stylized character composited into a believable real-world setting: expressive, clean, reference-faithful character; grounded everyday background.
- Grounded, realistic environments with depth, practical objects, and lived-in detail.
- Clean, readable compositions made for TikTok slideshow viewing.
- Warm, relatable, slightly chaotic, but never visually messy enough to confuse the story.
- Emotional expressions should be clear at mobile size.
- The viewer should instantly understand where the character is, what they are doing, and how they feel.

Avoid:
- Reinterpreting Sophia/Jonah as a fully realistic person.
- Letting realism override the character sheet's face, hair, outfit, silhouette, or proportions.
- Flat empty cartoon backgrounds.
- Generic stock-photo rooms.
- Overly glossy AI-polished scenes.
- Fantasy, surreal, or mascot-led scenes unless a concept explicitly calls for a cutaway.
- Backgrounds that overpower the character.
- Text inside generated images.

## Character Treatment

Sophia:
- Human young woman.
- Terracotta/rust outfit.
- Messy brown bun.
- Warm, expressive, self-aware, anxiety-coded.
- Keep her consistent with `refs/sophia-sheet-v1.png`.
- Approved style target: `outputs/SOPHIA-20260614-001/slide_1_style_test_02_raw.png`.

Jonah:
- Human young man.
- Sage green hoodie.
- Messy dark hair.
- Casual, funny, overconfident, scramble-coded.
- Keep him consistent with `refs/jonah-sheet-v1.png`.

For both:
- Character must be the clear focal point.
- Preserve the ref sheet identity first: face shape, hair shape, outfit color, silhouette, proportions, and expressive cartoon features.
- Keep the character more illustrated than the background, similar to a stylized animated character living inside a realistic scene.
- Use readable body language: frozen, rushing, searching, apologizing, relieved, embarrassed, proud.
- Facial emotion should be obvious without needing the caption.
- Keep proportions and outfit consistent across slides in a set.

## Environment Style

Backgrounds should feel realistic, specific, and lived-in.

Good environments:
- Small apartment bedroom with laundry chair, unmade bed, charger cords, water glass, backpack.
- Bathroom with fogged mirror, towel, toiletries, counter clutter, shower steam.
- Kitchen with half-made coffee, toast, dishes, keys, tote bag, phone.
- Entryway with shoes, keys bowl, mirror, bag by door, morning light.
- Clinic waiting room, classroom, office, campus hallway, burger shop, soccer field, bus stop, parking lot.

Environment rules:
- Include 3-5 concrete objects that support the story.
- Use realistic room depth: foreground, midground, background.
- Keep clutter intentional, not random.
- Let the background show the lateness problem when possible: visible clock, abandoned bag, half-made food, open drawer, shower steam, scattered clothes.
- Do not make every room look pristine. These accounts need lived-in normal life.

## Lighting

Preferred lighting:
- Warm natural light.
- Morning apartment light.
- Late afternoon window light.
- Soft indoor light that still feels real.
- Screen glow for online meeting scenes.
- Fluorescent lighting only when it fits the location, like clinics, offices, classrooms, or burger shops.

Lighting rules:
- Character should remain readable.
- Use soft shadows for depth.
- Avoid dark, moody, cinematic lighting unless the story specifically needs it.
- Avoid neon-heavy or dramatic fantasy lighting.

## Texture and Finish

Preferred finish:
- Clean digital illustration.
- Subtle film grain or paper-like texture.
- Slightly imperfect, human-feeling surfaces.
- Soft edges in the background, cleaner lines on the character.

Avoid:
- Plastic-smooth AI finish.
- Heavy painterly texture that makes details muddy.
- Excessive grain.
- Hyperreal skin texture.
- Over-sharpened outlines.

## Realism Balance

The character should stay stylized and reference-faithful. The environment should feel closer to real life.

Target balance:
- Character: expressive stylized illustration, clearly matching the reference sheet.
- Background: grounded semi-realistic everyday environment.
- Props: realistic enough to be recognizable, simplified enough not to distract.

This balance matters because the posts are about real ADHD/lateness situations. The world should feel like a real place the audience has been in.

Generation priority:
1. Match the character reference sheet.
2. Keep the character stylized/cartoon-like and expressive.
3. Make the environment realistic, specific, and lived-in.
4. Add natural lighting, depth, and texture without turning the character photoreal.

## Color Palette

Preferred:
- Warm neutrals.
- Terracotta accents for Sophia.
- Sage/green accents for Jonah.
- Muted everyday colors with a few social-media-readable pops.
- Skin tones, wood tones, soft whites, warm grays, faded blues, muted greens.

Avoid:
- One-note beige.
- Heavy purple/blue gradients.
- Overly saturated rainbow palettes.
- Dark slate-heavy looks.
- Colors that make overlay text hard to read.

## Composition

Use vertical social-media composition.

Composition rules:
- Character should usually be centered or slightly off-center.
- Leave intentional negative space for text overlay.
- Text space should not require covering the face or main action.
- Use clear staging: the action should be readable at a glance.
- Avoid tiny full-body figures unless the environment is the joke.
- Avoid clutter near planned text areas.

Good framing:
- Medium shot for emotional beats.
- Wider room shot when the chaos/environment matters.
- Close-up only for panic, realization, apology, or relief moments.

## Prompt Style Block

Use this style block or adapt it lightly for each prompt:

```text
expressive stylized cartoon-like human character, strongly matching the provided reference sheet,
reference-faithful face, hair, outfit, silhouette, and proportions,
grounded realistic everyday environment, warm natural lighting,
clean readable composition, lived-in realistic details, subtle film grain,
soft background texture, clear emotional expression, vertical social-media framing,
no photorealistic human reinterpretation, no text in image, no watermark, no logo
```

Prompt pattern:

```text
<character anchor>, <emotion>, <specific action>,
in <realistic everyday setting with 3-5 concrete story details>,
expressive stylized cartoon-like human character, strongly matching the provided reference sheet,
reference-faithful face, hair, outfit, silhouette, and proportions,
grounded realistic everyday environment, warm natural lighting,
clean readable composition, lived-in realistic details, subtle film grain,
soft background texture, clear emotional expression, vertical social-media framing,
no photorealistic human reinterpretation, no text in image, no watermark, no logo
```

## Text Style

Text overlays should feel native to casual TikTok slideshow posts: readable, direct, and not over-designed.

Required:
- No background behind the text.
- No text box.
- No pill.
- No gradient panel.
- No sticker-style label.
- Use text directly over the image with a subtle shadow or stroke for readability.
- Text must never touch or reach the image boundaries before wrapping.
- Text must never be cut off.
- Text must wrap with generous side margins.
- Text must stay clear of faces and the main action.
- Text must be readable on mobile.

Text layout:
- Default placement: a slightly raised lower third, unless the image composition needs top placement.
- Prefer the approved `SOPHIA-20260619-style-rebuild/text_up/` treatment: bold white text, a subtle dark stroke/drop shadow, no background, and placed a little higher than the bottom-heavy first pass.
- Keep generous margins on all sides.
- Use a maximum text width around 78-84% of the image width.
- Avoid placing text within roughly 8-10% of any image edge.
- Keep line breaks natural and balanced.
- Do not squeeze long hooks into one line.

Text feel:
- Casual.
- Natural.
- Slightly Gen Z when appropriate.
- Like the character is thinking, saying, or texting it.
- Not polished ad copy.

Typography:
- Bold, clean sans-serif.
- White or near-white text in most cases.
- Use subtle dark shadow or thin dark stroke for contrast.
- Keep letter spacing normal.
- Avoid all-caps unless the line truly needs emphasis.
- Avoid decorative fonts.

Safety rule:
- If text is long, reduce font size or wrap earlier. Never let it hit the boundaries. Cut-off text is a failed slide.

## ImageMagick Overlay Guidance

Use `caption:` so text wraps. Do not use `annotate` for long text.

Recommended overlay approach:

```bash
FONT="/System/Library/Fonts/Supplemental/Arial Bold.ttf"

magick slide_N_raw.png \
  \( -background none \
     -fill white \
     -stroke "rgba(0,0,0,0.55)" \
     -strokewidth 2 \
     -font "$FONT" \
     -pointsize 52 \
     -size 820x260 \
     -gravity Center \
     caption:"<slide text>" \) \
  -gravity South -geometry +0+80 -composite \
  slide_N_final.png
```

Adjust per slide:
- Use `-size 760x300` for longer hooks.
- Use smaller `-pointsize` for longer text.
- Increase bottom offset if the text gets too close to the bottom edge.
- Move to top only when the lower third covers important action.

Before finalizing:
- Check every slide at mobile size.
- Confirm text is not cut off.
- Confirm text does not touch image boundaries.
- Confirm text has no background.
- Confirm text does not cover faces or key actions.
