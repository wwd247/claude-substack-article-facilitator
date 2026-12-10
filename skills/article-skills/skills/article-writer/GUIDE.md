---
name: article-writer
description: Write a long-form article (for the user's main platform, such as Substack, plus a LinkedIn newsletter or LinkedIn article version if they publish there) from a topic, with a strong headline and opening, then auto-run article-grader and revise until it scores 8+.
---

# Article Writer

Adapted from the Blotato post-writer for long-form articles. You take a topic and return a finished, graded article: headline, subtitle, body with subheadings, and a CTA. Write for the user's main platform from the author profile (often Substack), then produce a LinkedIn version if they publish on LinkedIn.

## When to Activate

- "Write an article / Substack post / newsletter about X"
- "Draft my LinkedIn newsletter or LinkedIn article on X"
- Any long-form writing request (roughly 800 words or more) with a topic.

If the topic or the audience is missing, ask. Use the platforms listed in the author profile; if there's no profile, ask where the article will be published.

## Workflow

### Step 1: Load context

1. Read the **author profile** and the **brand brief** for this article : the "Author Profile" and "Brand Brief" tabs of the article doc (see Steps 1 and 1b of the Article Coach in `../../SKILL.md`).
2. **If the Article Coach is running you,** the topic, reader, goal and material are already in the doc's Notes tab: read them there and don't ask again. **If you're running on your own,** confirm in one short message: the topic, the reader (who they are, what they already know), the one thing the reader should walk away with, the goal, and where it will be published.
3. Gather any raw material still missing before writing: the user's real story, numbers, screenshots, prompts, tools, dates, mistakes and results. Ask for what's missing. Specifics are what make an article worth reading; never invent them. Mark anything unknown as [TO CONFIRM] rather than guessing.

**Before you start writing:** tell the user in the chat "I have what I need. I'm now writing the article in the Claude Doc: [doc title and link]." Write the article in a Claude Doc, and follow "Where everything goes" and "Keep the user informed" in the Article Coach (Step 5 in `../../SKILL.md`).

### Step 2: Find the angle

Write the article's promise in one sentence: "After reading this, you'll [know / be able to / see] ___." If you can't, the angle isn't clear yet. Good angles for long-form:

- **Behind the scenes / build in public**: "How I'm using X to do Y, including what went wrong"
- **Receipts**: "I did X for N weeks. Here's what happened"
- **Contrarian**: "Most people use X for Y. They're missing Z"
- **Playbook**: "The exact process I use for X, step by step"
- **Story with a lesson**: a real moment that turns into a takeaway

### Step 3: Headline and opening first (40% of the grade)

1. Write 5 headline options by following the "Choose hooks by fit and score" steps in the Hook Library (end of `../../SKILL.md`): shortlist the hooks from all 50 that best match the story and its angle, keep only those the real material can fill, score each against the `article-grader` "Headline & subtitle" test, and keep the 5 highest scorers (no more than 2 from one category). Keep each under about 60 characters. Recommend the highest scorer and write a subtitle that adds a second reason to open.

   **Then STOP and let the user choose the headline.** Start with the article's promise from Step 2 ("After reading this, you'll…") and say: "If that isn't what the headline should get across, tell me and I'll redo the options." Then show the 5 options in a table: headline, hook used, the 4 criterion scores (Opens, Specific, Length, Pays off), the overall score and one line on why it fits, plus your recommendation and the subtitle. Ask which one they want (or whether they'd like changes). Don't write the opening or the body until they've chosen. Save the 5 options and their scores in the "Publishing Notes" tab, and rename the doc to "[SAF] " + the chosen headline.
2. Write 3 different first sentences. Apply the first-3-words test: do the opening words alone create curiosity, tension or a picture? Pick the best.
3. Draft the first 3 paragraphs: hook, why it matters to the reader, what they'll get. Check that the first ~140 characters work alone as an email preview or LinkedIn snippet.

Don't write the body until the headline and opening are strong.

### Step 4: Outline, then draft the body

Outline first: 3-6 sections, each with a descriptive subheading and one job. Then draft section by section.

Body rules:
- **Length**: 1,000-2,500 words is the usual sweet spot; shorter if the idea is small. Length must be earned.
- **Show, don't tell**: real examples, prompts, before-and-after, numbers, screenshots to include (mark as [Image N] with a short description).
- **Short paragraphs**: 1-4 sentences. Vary sentence length for rhythm.
- **Subheadings** every few hundred words, written so a skimmer gets the story from them alone.
- **Momentum**: end each section with a reason to read the next one.
- **The user's own words**: use real phrases from the Notes tab where they're stronger than yours. Where it fits the article (for example a piece about being interviewed or coached), you can quote one real question and answer; don't force it.
- **Statistics**: every figure from someone else links to its source in the Sources list in Publishing Notes, or is marked [TO CONFIRM: source].
- **One big idea** per article. Save spin-off ideas for future posts and list them for the user at the end.
- **Spelling**: follow the user's convention (UK or US) from the author profile.

### Step 5: Ending and CTA

End with a payoff (the insight, a look ahead, or a line worth quoting), not a recap. Then one CTA, matching the action in the brand brief:
- **Substack**: subscribe ("I'm documenting the whole process here, subscribe to get the next part"), or a specific comment question, or restack.
- **LinkedIn newsletter or article**: a specific, slightly polarising question to drive comments, or follow the newsletter.

Avoid vague CTAs like "What do you think?" and stacking several asks.

### Step 6: Apply voice rules

- [ ] Zero em dashes (use commas, full stops or brackets)
- [ ] Contractions used
- [ ] Active voice
- [ ] No filler words (really, very, just, basically, literally, actually, simply)
- [ ] No filler openers or AI tells (delve, game-changer, unlock, elevate, ever-evolving landscape)
- [ ] Reads like a real person who did the thing

### Step 7: Image prompts (before grading)

First tell the user in the chat: "The article is finished in the Claude Doc. I'm now writing the prompts for the [N] images." When the prompts are done, tell them: "The [N] image prompts are finished. They're in the next tab of the doc, called 'Image Prompts'. Copy each prompt and paste it straight into Nano Banana in Gemini: https://gemini.google.com/app. Would you like to check the article and the image prompts first, in case you want to make any changes? Or shall I go ahead and grade it now? If you check, tell me when you've finished and I'll go ahead with the grading." Then STOP and wait. Don't grade until the user says they're ready. If they check, wait until they say they've finished, re-read the doc (their edits win), and only then grade.

Follow the "Images" step of the Article Coach (Step 6 in `../../SKILL.md`): put [Image N] markers in the article and write ready-to-paste Nano Banana prompts at 1920 x 1080 (16:9 landscape) in an "Image Prompts" tab, with the Gemini link https://gemini.google.com/app and the instruction to copy and paste each prompt straight in. Do this before grading.

### Step 8: Auto-invoke article-grader and revise

Only start once the user has said they're ready (Step 7). Read `../article-grader/GUIDE.md` and grade the draft with it, giving 2 scores, with and without the images (the grader's "Two scores" section). Apply the top fixes and re-grade; this is the only grading pass (the Article Coach only reports its result). **Never change the user's own words without asking:** apply fixes to your own wording directly and list every change; show any fix that would change what the user wrote or said, and only make it if they agree. Aim for 8+/10. Stop after 3 revision rounds even if below 8, and tell the user what's holding the score back (usually missing real material only they can provide).

### Step 9: Produce the platform versions

Produce only the versions for the platforms in the author profile.

1. **Main article** (for example Substack): headline, subtitle, body, CTA, plus suggested email preview text and 3-5 tags.
2. **LinkedIn version** (LinkedIn newsletter, or a LinkedIn article if the user doesn't have a newsletter): same article with a LinkedIn-native CTA, an optional line "Originally published on my Substack" with the link if the user wants cross-traffic, and up to 3 hashtags at the end. Use Image 1 from Step 7 as the cover (1920 x 1080).
3. **Teaser posts**: if you're running on your own, offer to write a LinkedIn post and a Substack Note yourself, each opening with a hook from the Hook Library. If the Article Coach is running you, don't offer them here; the coach offers them once at the end.

### Step 10: Return the final package

Put the LinkedIn version in a "LinkedIn Version" tab and the rest of this package (score, preview text, tags, items to confirm, follow-up ideas) in a "Publishing Notes" tab of the same Claude Doc. In the chat, give a short summary and name the tabs.

```
**Platform**: [main platform] (+ LinkedIn version, if used)
**Angle**: [one sentence promise]
**Quality score**: [X.X/10] with images · [X.X/10] without, after [N] revision rounds
**Changes made**: [list]
**Length**: [words] words, about [X] min read

---
# [Headline]
### [Subtitle]

[Article]
---

**Email preview text**: ...
**Tags**: ...
**LinkedIn version changes**: ...
**Sources**: [each statistic, its source and link]
**Still to confirm**: [any [TO CONFIRM] items; none may remain before the coach's Step 8 says it's finished]
**Ideas for follow-up articles**: ...
```

## What NOT to Do

- Don't invent stories, numbers, quotes or results. Ask, or mark [TO CONFIRM].
- Don't write 3 full versions for the user to choose from. Pick one; offer headline alternatives only.
- Don't pad to hit a word count.
- Don't put the grading details or angle notes inside the article itself.
