# Lately Slideshow Story Engine

Use this when creating 4-10 picture slideshows for Sophia or Jonah.

Pipeline source of truth: the `lately-slideshows` skill. This file only describes story structure and voice.

## Default Shape

Recommended length: 6 slides.

Flexible range:
- 4 slides for a fast joke.
- 6 slides for the standard TikTok story.
- 8-10 slides for a bigger emotional arc or important life event.

Story spine:
1. Event: name the exact thing they need to attend.
2. Promise: they believe this time will be different.
3. Trigger: one ADHD/time-blindness problem starts the slide.
4. Spiral: the fix becomes a new problem.
5. Rush or freeze: the cost becomes visible.
6. Outcome: late, too early, missed it, or proud relief.

## Arc Types

Painfully Late:
- They care about the event.
- The obstacle starts small and relatable.
- The middle escalates into absurd realism.
- The ending has a sting, but not a humiliation pile-on.

Overcoming Tardiness:
- They identify the specific pattern.
- They use one believable support.
- The win should feel tiny but massive: sitting in the waiting room on time, joining the meeting dressed, arriving before kickoff, clocking in without sprinting.

Too Early Because Anxiety:
- They overcorrect.
- The comedy comes from sitting there with too much time, overthinking, or realizing the building is still locked.
- End with relief plus mild existential dread.

Missed It Entirely:
- Use sparingly.
- Best for low-to-medium stakes or internal disappointment.
- Make the validation clear: missing the thing hurts because they cared.

## Slide Text Rules

- Text should sound like the character's inner monologue.
- Hooks and overlays should feel natural, casual, and a little Gen Z, like something the character would actually think, say, or text in the moment.
- Prefer conversational phrasing over polished joke writing. It should feel slightly messy, specific, and real.
- Good voice: "be so fr", "why am I like this", "I fear I have made a mistake", "okay so", "no because", "this was supposed to be easy", "I was doing so well too".
- Use Gen Z phrasing lightly. Do not force slang into every slide or make the character sound like a brand account wearing a bucket hat.
- Avoid explaining ADHD clinically unless the joke needs it.
- Prefer concrete times: "appointment at 9:15", "shift starts at 4", "meetup is in 22 minutes."
- Avoid generic "I'm so ADHD" lines unless used as a punchline.
- Keep overlays short enough to read quickly.
- Avoid lines that sound too scripted, essay-like, or stand-up-comedy polished.

Voice tests:
- Natural: "my appointment was at 9:15 and somehow I was still surprised by 9:03"
- Too polished: "At 9:03 my brain remembered traffic exists."
- Natural: "I said I needed 20 minutes. be so fr."
- Too generic: "Time blindness strikes again."
- Natural: "I was only going to clean one thing. obviously that was a lie."
- Too written: "I accidentally opened an archaeological dig."

Hook preference:
- Default to shorter hooks when possible.
- Early slides should create a curiosity gap instead of explaining the whole premise.
- Prefer lines that make the viewer ask "what was the mistake?" or "how did this happen?"
- Good: "my friend's bday dinner was at 7:30 and i made one tiny mistake"
- Weaker: "my friend's birthday dinner was at 7:30 and i really said okay tonight we're gonna be early and hot"
- Use abbreviations like `bday`, `tn`, and `rlly` when they make the line feel more native and reduce drag.
- Avoid weird novelty phrasing that sounds AI-written instead of human, like "looked illegal" or coined labels like "outfit spiral."
- Avoid meta lines a real person would not say, like references to "slide 2." If the feeling is "I'm still stuck at the first problem," say that directly.
- If a line sounds funny because it is oddly phrased rather than because it is true, rewrite it.

## Image Rules

Each slide gets a full image. No plain text backgrounds.

Always use `IMAGE_STYLE.md` for reusable image styling and text overlay styling before production. That document is the style source for generation consistency.

Visual direction:
- Character consistency from the reference sheet comes first.
- Backgrounds should feel like real environments with recognizable objects, lighting, depth, and lived-in mess.
- Keep the character stylized and expressive, but place them in grounded everyday rooms and locations.
- No text in the generated image. All text is added afterward.

Prompt pattern:

`[Sophia/Jonah visual anchor], [specific emotion], [specific action], in [realistic everyday setting with 3-5 concrete details], expressive stylized character, clean outlines, grounded realistic background, warm natural lighting, vertical social-media composition, no text in image.`

Examples:
- Sophia, messy brown bun and terracotta outfit, frozen with one shoe on while staring at a clock, in a realistic small apartment entryway with keys bowl, tote bag, mirror, scattered shoes, and morning light, expressive stylized character, clean outlines, grounded realistic background, no text in image.
- Jonah, messy dark hair and sage green hoodie, panicked while searching under laundry for his wallet, in a realistic bedroom with gaming chair, unmade bed, phone charger, hoodie pile, and afternoon light, expressive stylized character, clean outlines, grounded realistic background, no text in image.

## Envato Asset Library

Copied image references live at `assets/envato-exports/`.

Use these mostly as:
- Prop inspiration.
- Sticker or reaction insert references.
- Mascot-style cutaways when a concept calls for a symbolic object.
- Visual texture for recurring icons like clocks, phones, food, backpacks, computers, sports balls, coffee, and alarms.

Do not let the Envato assets replace Sophia or Jonah as the main character. The accounts are about human relatable lateness, not a walking taco cinematic universe. Yes, tempting.

## Repeatable Event Buckets

Medical:
- Doctor appointment.
- Dentist appointment.
- Therapy intake.
- Prescription pickup before closing.

Work:
- Burger-shop shift.
- Online work meeting.
- Orientation.
- Training session.
- First day.

School:
- Class.
- Exam.
- Group presentation.
- Campus tour.
- Lab.

Social:
- Meetup with friends.
- Birthday dinner.
- Date.
- Family brunch.
- Friends coming over.

Sports and hobbies:
- Big soccer game.
- Gym class.
- Rehearsal.
- Rec league.
- Creative workshop.

Travel:
- Airport.
- Train.
- Bus.
- Rideshare.
- Road trip pickup.
