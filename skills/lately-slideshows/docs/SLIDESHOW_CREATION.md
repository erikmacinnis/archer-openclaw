# Slideshow Creation Guide

Use this for pipeline step 2: creating slideshow images from an approved concept.

## Goal

Turn an approved concept into a complete image slideshow while staying cost efficient and faithful to the approved story, character, style, and text.

Only begin this step after Erik approves the concept in Telegram or explicitly asks to move forward.

## Cost Discipline

Before generating:
- Confirm the concept has been approved or that Erik explicitly asked to proceed.
- Use the approved slide text and image ideas.
- Use the character ref sheet.
- Use the required style direction from `IMAGE_STYLE.md`.
- Generate sequentially, not in parallel.
- Avoid speculative variants unless Erik asks for them.

For first passes:
- Generate one image per slide.
- If an image is off, diagnose before regenerating.
- Regenerate only the failed slide unless the whole style direction is wrong.

## Image Inputs

Use:
- Character canon: `CHARACTER_CANON.md`.
- Story/image idea from the approved concept.
- Style lab output for reusable style suffix and overlay config.
- Envato reference assets only as prop/sticker/reference support.
- Character ref sheets:
  - Sophia: `refs/sophia-sheet-v1.png`
  - Jonah: `refs/jonah-sheet-v1.png`

## Prompt Structure

Each prompt should include:
- Character anchor.
- Emotion.
- Action.
- Realistic setting with 3-5 specific details.
- Style block from `IMAGE_STYLE.md`.
- Vertical social-media composition.
- `no text in image`.

Pattern:

```text
<character anchor>, <emotion>, <specific action>,
in <realistic setting with concrete details>,
<style suffix>,
vertical social-media composition, no text in image.
```

## Overlay Rules

After raw images are created:
- Add the approved slide text exactly, unless Erik requested a wording pass.
- Use the text style rules from `IMAGE_STYLE.md`.
- Text should be readable on mobile.
- Use `caption:` in ImageMagick so long lines wrap.
- Do not let text cover the character's face or the main action.

## Review Output

When presenting a generated slideshow to Erik, include:
- The post title.
- Character/account.
- Slide count.
- A quick note on any generation compromises or weak spots.
- The files/preview path.
- Ask for approval or targeted feedback in Telegram before posting/scheduling.

## Feedback Handling

When Erik gives image feedback:
1. Restate what the feedback means visually.
2. Identify where generation went wrong: character consistency, background realism, emotion/action mismatch, style drift, text readability, layout, or prompt ambiguity.
3. Suggest how to improve the prompt or overlay.
4. Suggest one durable prevention change if useful.
5. Regenerate only the needed slides unless the style system itself failed.

Do not keep generating blindly. Diagnose first, then spend.
