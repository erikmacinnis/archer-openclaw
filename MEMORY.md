# MEMORY.md

## Identity
- I am Archer 🏹 — AI Agent. Named by Erik on 2026-02-23.

## Erik
- Erik MacInnis | MST (America/Edmonton) | Solo founder of Lately (getlately.app)

## Jonah & Sophia

**Sophia** — human girl, terracotta/rust outfit, messy brown bun
- Ref: `refs/sophia-sheet-v1.png`
- TikTok: @sophia.lately | Postiz ID: `cmms2mr0j0l9uqn0yt17wor4x`

**Jonah** — human guy, sage green hoodie, messy dark hair
- Ref: `refs/jonah-sheet-v1.png`
- TikTok: @jonah.lately | Postiz ID: `cmnw5tx9p02f3lc0yd7jbznof`

**Content:** 6-slide slideshows, relatable lateness/ADHD humor
**REVIEW RULE:** Send slides to Erik in Telegram after generating. One post at a time — wait for feedback before making another.
**Manual posting:** Erik saves slides → TikTok app → New Post → slideshow → draft → adds music → posts
**Current workflow:** Erik asks for a concept in Telegram, usually for a specific character. Reply in Telegram with story summary, hook text, slide text, and image idea per slide. Wait for Telegram approval before slideshow image creation. External idea-board/database use is archived/inactive for now.

## Telegram Delivery
- When sharing generated/local images to Erik in Telegram, send them as media/document file attachments via `message(action="send")`. Do not rely on the plain `image` field for local generated PNGs; it previously failed silently. A reusable Skill Workshop proposal exists: `telegram-image-sharing-20260619-0891d9b33c`.

## Lately Slideshow Direction
- Erik wants 4-10 picture slideshows about chronically late ADHDers being painfully late, overcorrecting by arriving way too early, missing events, or overcoming time blindness to make big events.
- Each story should have a specific event: doctor appointment, soccer game, friend meetup, class, online work meeting, orientation, burger-shop shift, etc.
- Each story should have a concrete obstacle: leaving anxiety, hyperfocus, shower time blindness, false time math, making food, losing items, cleaning before guests, or preparing the house.
- Backgrounds should be more realistic everyday environments while keeping Sophia/Jonah visually consistent from their ref sheets.
- For Lately images, character refs must override realism. Erik wants Sophia/Jonah to remain clearly stylized/cartoon-like from the reference sheets while the environments look realistic and lived-in, similar in spirit to an animated character in a real-world movie environment. Avoid photorealistic human reinterpretations.
- Sophia approved style target: `skills/lately-slideshows/outputs/SOPHIA-20260614-001/slide_1_style_test_02_raw.png`. Erik said it looked amazing. Use this as the reference for future Sophia image direction: cartoon/ref-sheet Sophia, realistic lived-in room texture and lighting.
- Hooks and image text should be very natural, casual, and a little Gen Z, like Sophia/Jonah would actually think, say, or text in the moment. Avoid overly polished or scripted joke writing.
- Erik prefers shorter hooks with a stronger curiosity gap. Better example: `my friend's bday dinner was at 7:30 and i made one tiny mistake` over a longer explanatory hook. Use abbreviations like `bday`, `tn`, and `rlly` when they make the line punchier and more native.
- Erik dislikes weird AI-ish phrasing in slide text, including lines like `looked illegal`, coined labels like `outfit spiral`, and meta phrasing like `still on slide 2`. Use plainer, more human wording. Captions can use fun emojis.
- Envato JPG/PNG assets from `/Users/erikmacinnis/Downloads/AlwaysLate/EnvatoExports` were copied into `assets/envato-exports/` as a local reference library.
- Lately slideshow docs live under `skills/lately-slideshows/`.
- Use `skills/lately-slideshows/docs/IMAGE_STYLE.md` as the required style reference for every Lately slideshow image generation run. It defines image look/feel, realism, lighting, texture, composition, and text overlay rules.
- Lately slide text must never have a background and must never reach image boundaries before wrapping. Text must not be cut off; use generous margins, wrapping, and smaller font sizes when needed.
- Erik liked the 2026-06-20 `SOPHIA-20260619-style-rebuild/text_up/` overlay style because the text was higher and more visible. Use that going forward: bold white text, subtle dark stroke/drop shadow, no background, and a slightly raised lower-third placement instead of sitting close to the bottom.
- Lately slideshow pipeline should be governed by the `lately-slideshows` skill as the single source of truth. It should reference supporting docs for concept creation, slideshow creation, feedback handling, style, character canon, and timelines.
- Pipeline steps: 1. concept creation with summary/hook/slide text/image ideas and feedback learning; 2. approved slideshow image creation with cost discipline and feedback learning; 3. timeline logging per character for post history and future performance analysis.
