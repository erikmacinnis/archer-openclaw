---
name: lately-slideshows
description: Single source of truth for Sophia/Jonah slideshow pipeline.
---

# Lately Slideshows Pipeline

This skill is the single source of truth for creating Sophia (@sophia.lately) and Jonah (@jonah.lately) TikTok slideshow posts.

The pipeline has three steps:
1. Concept creation in Telegram.
2. Slideshow creation after Telegram approval.
3. Timeline logging.

Do not skip approval gates. Do not post or schedule externally without Erik's explicit approval.

## Supporting Documents

Read only the docs needed for the current step.

Core references:
- Character canon: `docs/CHARACTER_CANON.md`
- Story/voice guide: `docs/STORY_ENGINE.md`
- Image and text style: `docs/IMAGE_STYLE.md`
- Concept creation guide: `docs/CONCEPT_CREATION.md`
- Slideshow creation guide: `docs/SLIDESHOW_CREATION.md`
- Feedback loop: `docs/FEEDBACK_LOOP.md`
- Concept bank: `docs/CONCEPT_BANK.md`
- Envato reference library: `/Users/erikmacinnis/.openclaw/workspace/assets/envato-exports/`

Timelines:
- Sophia timeline: `timelines/sophia.md`
- Jonah timeline: `timelines/jonah.md`

Character ref sheets:
- Sophia: `/Users/erikmacinnis/.openclaw/workspace/refs/sophia-sheet-v1.png`
- Jonah: `/Users/erikmacinnis/.openclaw/workspace/refs/jonah-sheet-v1.png`

## Step 1: Concept Creation In Telegram

Use this step when Erik asks in Telegram for a concept, idea, storyline, post outline, or a concept for a specific character.

Usually Erik will specify a character, such as "create a concept for Sophia" or "make one for Jonah." If he names the character, use that character. If he does not, choose the character that best fits the premise and say why.

Before creating concepts, read:
- `docs/CHARACTER_CANON.md`
- `docs/STORY_ENGINE.md`
- `docs/CONCEPT_CREATION.md`
- The relevant timeline file for that character, so the concept does not accidentally repeat recent story territory.

Reply in Telegram with one complete concept. A concept response must include:
- Title.
- Character/account.
- Story summary.
- Event they need to attend.
- Core obstacle.
- Outcome.
- Hook text for slide 1.
- Text for each slideshow slide.
- Image idea for each slide.
- Caption draft.
- Short rationale for why the concept should work.

Concept quality rules:
- Stories should be about a chronically late ADHDer trying to get to a specific event.
- Hooks and overlay text should be natural, casual, and a little Gen Z, like Sophia/Jonah would actually think, say, or text.
- Avoid polished copywriter language, generic ADHD phrasing, and vague events.
- Keep the event, obstacle, and emotional payoff concrete.

Approval gate:
- Stop after the concept.
- Wait for Erik to approve the concept in Telegram before moving to slideshow creation.
- Do not generate images before Telegram approval unless Erik explicitly asks to generate.

If Erik says the idea is not good:
1. Understand and restate what went wrong.
2. Identify the failure mode: character fit, hook voice, story stakes, obstacle, pacing, ending, or image ideas.
3. Suggest a better improvement.
4. Suggest a process/spec change to prevent the same mistake if the feedback reveals a repeatable issue.
5. Revise the concept in Telegram.

## Step 2: Slideshow Creation After Telegram Approval

Use this step only after Erik approves the concept in Telegram or explicitly asks to create/generate the slideshow.

Before creating images, read:
- The approved concept.
- `docs/SLIDESHOW_CREATION.md`
- `docs/IMAGE_STYLE.md`
- Relevant character canon/ref sheet.

Cost efficiency rules:
- Use the approved slide image ideas and text.
- Generate one image per slide for the first pass.
- Generate sequentially, not in parallel.
- Do not create speculative variants unless Erik asks.
- If one slide fails, diagnose and regenerate that slide only unless the whole style direction is wrong.

Image rules:
- `docs/IMAGE_STYLE.md` is required for every image generation run.
- Keep Sophia/Jonah visually consistent with their ref sheets.
- Use realistic everyday backgrounds with depth, texture, and lived-in details.
- Use Envato assets as prop references or secondary visual inspiration, not as replacements for Sophia/Jonah.
- No text inside generated images. Add overlay text afterward.

Text overlay rules:
- Use the approved hook/slide text exactly unless Erik asks for wording edits.
- Use the text style rules from `docs/IMAGE_STYLE.md`.
- Text must never have a background.
- Text must never reach the image boundaries before wrapping.
- Text must never be cut off.
- Use generous margins, readable font sizing, and wrapping.
- Keep text clear of faces and the main action.

Review gate:
- Present the generated slideshow to Erik in Telegram for approval.
- Do not post, schedule, or externally send elsewhere unless Erik explicitly approves that action.

If Erik gives image/style/text feedback:
1. Understand and restate what went wrong visually or textually.
2. Identify the failure mode: character consistency, background realism, action mismatch, emotion mismatch, style drift, text readability, wrapping/cutoff, or layout.
3. Suggest how to improve the prompt, generation approach, or overlay config.
4. Suggest a process/spec change to prevent the same mistake if useful.
5. Regenerate only what needs to be regenerated.

## Step 3: Timeline Logging

Use this step after a concept is approved, images are created, a post is approved, a post is posted, or Erik gives feedback tied to a specific post.

Update the correct timeline file:
- Sophia: `timelines/sophia.md`
- Jonah: `timelines/jonah.md`

Each timeline entry should include:
- Stable post ID.
- Date created.
- Date posted, if posted.
- Status.
- Summary of what the post was about.
- Event.
- Obstacle.
- Outcome.
- Hook.
- Links/paths to concept, slide files, Telegram thread/message, TikTok/Postiz entry where available.
- Feedback notes.
- Performance metrics when they become available later.
- Learnings to repeat or avoid.

For now, timeline logging is mainly for memory and reference. Later, when post search/performance data is available, use timelines plus performance to fine tune concepts, hooks, specs, and image styles toward better-performing posts.

## Durable Feedback Updates

When feedback reveals a reusable preference or recurring mistake, update the right supporting document:
- Character/life detail: `docs/CHARACTER_CANON.md`
- Story or hook voice: `docs/STORY_ENGINE.md` or `docs/CONCEPT_CREATION.md`
- Image/text style direction: `docs/IMAGE_STYLE.md`
- Production process: `docs/SLIDESHOW_CREATION.md`
- Feedback handling: `docs/FEEDBACK_LOOP.md`
- Timeline/post history: character timeline file
- Long-term memory: `MEMORY.md`

Skill changes should normally go through Skill Workshop. If the live skill and approved workflow drift apart, correct the live skill and explain the drift.

## Inactive Integrations

Do not save concepts to an external idea-board/database during the current workflow. Keep concept review and approval in Telegram, then log post history in the character timeline files.

## External Actions

Ask before external actions such as posting, scheduling, sending outside the active Telegram review thread, or publishing. Erik manually posts unless he explicitly asks otherwise.

## Minimum Behavior Summary

- If asked for a concept in Telegram: create one complete concept in Telegram, then wait.
- If asked to generate/create slideshow images: use the Telegram-approved concept, use `docs/IMAGE_STYLE.md`, generate cost-efficiently, overlay text with no background and no cutoff, then ask for review in Telegram.
- If feedback arrives: diagnose the miss, improve the work, and update the reusable process when appropriate.
- If a post reaches a meaningful stage: update the appropriate character timeline.
