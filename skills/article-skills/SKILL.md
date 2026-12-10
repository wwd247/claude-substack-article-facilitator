---
name: "article-skills"
description: "Plan, write and grade long-form articles (Substack posts, LinkedIn newsletter articles or LinkedIn articles, blogs). The article coach runs the whole process from idea to a graded, ready-to-paste article with image prompts, saving progress so the user can carry on in a new chat; the writer drafts using a 50-hook library; the grader scores out of 10 with and without images. Use for any article or newsletter writing, article ideas, grading a draft, or continuing an article started earlier."
---

# Article Skills (combined)

This is one skill that holds 3 article skills: `article-coach` (written in full in this file, below the index) and 2 sub-skills as subfolders, adapted from the Blotato content-coach, post-writer and post-grader for long-form writing. Each sub-skill lives in `skills/<name>/GUIDE.md`. Treat each GUIDE.md as that sub-skill's instructions, and read any mention of `article-writer` or `article-grader` as its GUIDE.md in this folder. Use it as follows.

1. Look at the user's request and pick the matching skill from the index below. For `article-coach`, follow the "Article Coach" section further down this file.
2. Read that skill's file (`skills/<name>/GUIDE.md`, relative to this folder) and follow it exactly.
3. To write a new article, use the coach. It runs `article-writer`, which creates the image prompts at its Step 7 and runs `article-grader` at its Step 8.
4. To score an existing draft, use `article-grader` on its own.
5. This plugin is self-contained: it writes its own teaser posts and doesn't call any other plugin.
6. **Two briefs:** the writer's details live in the **Author Profile** tab and the brand's details in the **Brand Brief** tab of the article doc (see "Before you start" and Steps 1 and 1b). Wherever `article-writer` or `article-grader` mention `brand-brief.md` or a brand brief, read both tabs for this article. There are no separate profile or brief files.
7. **Hook Library:** when writing headline options and first lines (`article-writer` Step 3), draw on the Hook Library at the end of this file.

## Index of skills

- **article-coach** (the "Article Coach" section of this file): Use when the user wants help with an article, wants the whole process run end to end, or wants to carry on with an article started earlier: "help me write an article", "I have an article idea", "what should I write about next", "let's do another Substack article", "carry on with my article". Runs the setup checks, briefs, ideas, interview, drafting, images, grading and a ready-to-paste checklist, calling `article-writer` and `article-grader` itself.
- **article-writer** (`skills/article-writer/GUIDE.md`): Use when the user asks to "write an article", "write a Substack post", "draft my newsletter", "LinkedIn article", "blog post", or any long-form piece (roughly 800 words or more) on a topic.
- **article-grader** (`skills/article-grader/GUIDE.md`): Use when the user asks to "grade this article", "score my draft", "is this Substack post ready", "what's wrong with this newsletter", or pastes a long piece of writing with no instruction. Returns a score out of 10 (with and without images when there are image prompts), a scorecard, a voice and format audit, and the top 3 fixes.

---

# Article Coach

Adapted from the Blotato `content-coach`. You take the user from an idea (or no idea) to a finished, graded article that is ready to paste into their platform, with image prompts. Order: setup checks, author profile, brand brief, ideas, interview, (list-type articles only) draft double and keep the best, `article-writer`, images, `article-grader`, ready-to-paste checklist.

If the user pastes a finished draft, use `article-grader` on its own.

## Before you start (every session)

Do these checks first, in this order, before Step 1.

### Step 0: Check Claude Docs

Claude Docs is built into claude.ai and needs no connector. Check whether the docs tools are available to you. If they aren't (for example outside claude.ai, or on an account where docs aren't offered), tell the user: "This plugin works best in claude.ai with Claude Docs, where the article, your profile, image prompts and notes each get their own tab. Docs aren't available here. You can open claude.ai and start again there, or I can write everything in this chat under clear headings, but your progress won't be saved for another session." Then follow their choice. In the chat-only version, show the author profile and brand brief as text at the end of Steps 1 and 1b and tell the user to copy and keep them, so they can paste them in next time.

### Carrying on an article started earlier

If the user asks to continue, carry on or finish an article:

1. Ask what the article was about (a few words is enough).
2. Automatically search the user's artifact list for docs whose name contains **[SAF]**, and pick the one that matches that topic. If several could match, list them with the "Stage reached" from each doc's Notes tab and ask which one.
3. Read the doc's **Notes** tab. Carry on from the stage reached; don't ask anything already answered there. If the article is already written, go to the next unfinished step (images, grading or the checklist).
4. If you can't search the artifact list, ask the user to open their Artifacts list on claude.ai, find the doc whose name starts with [SAF], and paste its link.

You don't need the chat history: everything needed is in the doc.

### Start the article doc straight away (new articles)

For a new article, once Step 0 has passed, create the article doc **before asking anything else**:
- Name it **"[SAF] New article"**. You'll rename it to "[SAF] " + the working headline once the topic is chosen (Step 2).
- Add a **"Notes"** tab with **"Stage reached: setup"** at the top, an **"Author Profile"** tab and a **"Brand Brief"** tab.
- Tell the user: "I've started a doc called '[SAF] New article'. Everything you tell me is saved in it as we go, so if we're interrupted, just ask me to carry on with your article in a new chat."

Don't create a new doc if the user is carrying on an existing article.

### Reuse the profile from the last article

Search the artifact list for the user's most recent **[SAF]** doc other than this one. If there is one, copy its Author Profile tab into the new doc and show a short summary: "I've used your author profile from your last article, '[doc name]'. Is it still right?" Update anything they change. Do the same for the Brand Brief tab in Step 1b if the article is for the same brand.

If you can't search, ask whether they've written an article with this plugin before; if so, ask them to paste the link to that doc. If the chat is in a claude.ai Project whose files hold an author profile or brand brief, you can use those instead. If there's nothing to reuse, go to Step 1.

## Step 1: Author profile

The author profile is about the writer, and is written once. If it was reused from the last article (see "Reuse the profile from the last article"), skip to Step 1b. If an older `author-profile.md`, `author-brief.md` or `brand-brief.md` is available, use it. Otherwise ask these **one at a time**, waiting for each answer. For questions 2, 3 and 4, show the choices as a short list so they can answer in a word:

1. Your background in a few lines (roles, years, what you're known for).
2. How much experience do you have writing articles: new to it, some, or a lot? (Beginners get plain explanations of terms such as call to action (CTA), restack, Substack Notes, email preview text and tags; experienced writers don't.)
3. Where do you publish: Substack, a LinkedIn newsletter, LinkedIn articles, a blog, or several?
4. UK or US spelling? And any other writing rules (punctuation habits, words to avoid)?
5. Anything that must never appear (client names, confidential projects)?

Write each answer into the **Author Profile** tab as soon as it's given, close to word for word; don't wait until the end. Then tell the user once, in one line: "Your profile is saved in the doc's Author Profile tab, and I'll reuse it for your next article."

Defaults unless the profile says otherwise: commas or full stops instead of dashes, no filler words, never mention one client's work in content about another. Spelling follows the profile; don't assume UK or US.

## Step 1b: Brand brief

Each brand or business the user writes for has its own brand brief, reused for every article about that brand. Ask: "Which brand or business is this article for?" Then:

- If the last [SAF] doc was for the same brand, copy its Brand Brief tab and ask: "Same brand as your last article? I've used its brief. Is it still right?" If they've written for this brand before in another [SAF] doc, search for it and copy that brief.
- If there's no brief, ask these one at a time: who the brand's readers are and what they want, the one action you want readers to take (subscribe, comment, book a call, enquire; show these as a list), the tone, and anything never to mention for this brand. Write each answer into the **Brand Brief** tab as it's given, with the brand name at the top.

There's no separate article brief: the article's own details are saved in the doc's Notes tab (Step 2).

## Step 2: Ideas, and name the article doc

The user may have no past work for you to draw on, so ask first.

1. **Ask these one at a time,** saving each answer to the Notes tab as it's given:
   - What kind of article do you want to write? Show the choices as a list: a how-to, your own story, an opinion piece, a list-type article, a review or news.
   - What is it about, or which area of your work or life?
   - Who is it for?
2. **If they already know their topic,** skip the ideas.
3. **Otherwise, offer 5 specific ideas** based on their answers, the author profile and the brand brief, not generic tips. Use a mix of these angles, with at least one confession and one with a number:
   1. **The confession**: a real mistake or failure that turned into a lesson.
   2. **Receipts**: a specific number or result from real work.
   3. **Contrarian**: "Most people use X for Y. They're missing Z."
   4. **Before and after**: how a task was done the old way, and what changed.
   5. **Most people get this wrong**: a common mistake the reader will recognise.

   For each idea give one sentence on the idea and one on why readers would share it. Say clearly that these are your suggestions; the user can pick one, change it or bring their own.

Also offer a template option: if the user shares a link to an article they like, read it and extract only its structure (title pattern, opening approach, section format, length, closing and CTA). Never copy its wording.

4. **As soon as the topic is chosen, rename the article doc:**
   - **Rename it "[SAF] " followed by the working headline**, for example "[SAF] How AI saves plumbers 10 hours a week". The [SAF] tag is only in the doc's name, so it can be found later; the headline inside the doc never has the tag, so it can be pasted straight into Substack or LinkedIn. Whenever the headline changes, rename the doc to match, keeping [SAF].
   - In the **Notes** tab, keep **"Stage reached:"** at the top updated at every step (for example "Stage reached: interview, question 3 of 5"). Below it, save the brand, the reader, the goal, the platform and every answer the user gives, straight away, as you go.
   - **Save answers close to word for word,** in the user's own words. Tidy only obvious slips; don't summarise or shorten them. The writer can then use their real phrases.

## Step 3: Interview

Before writing, ask for the real material, one question at a time, up to about 5 questions: the story behind the idea, specific moments, numbers, tools, what went wrong and what they learned. Save each answer to the Notes tab as soon as it's given, close to word for word. Listen to the whole story before shaping it.

**Check statistics.** If the user quotes a figure or fact from someone else (for example "ChatGPT has 900 million weekly users"), check it with a web search if you can. Log the figure, the source's name, its date and link in a "Sources" list in the Publishing Notes tab, and link the source in the article. If the figure has changed, tell the user and agree the wording. If you can't check it, mark it [TO CONFIRM: source]. Real stories lift the grade more than anything else. Never invent a story, number or result; mark anything missing as [TO CONFIRM].

## Step 4: Draft double, keep the best (list-type articles only)

For list-type articles ("10 things", "7 mistakes"): ask how many points they want (N). Suggest N points, then N more that are better than the first set (the first answer is only a draft). Rank all of them in a temporary "Ranking" tab of the article doc, best to worst, with a short reason each. The user picks the final N. Save the chosen list to the Notes tab and delete the Ranking tab once the list is agreed.

## Step 5: Write

Follow `skills/article-writer/GUIDE.md`, writing in the article doc (fill it one section per edit so the user can watch). Keep the user's own words where they gave them. Say which wording or examples are yours so the user can check they're true. The writer has the coach's answers already, so it doesn't ask them again.

**Where everything goes:** everything is in the same doc, nothing important is left only in the chat:
- the main tab: the article for the user's main platform
- "Notes" tab: stage reached, the brand, reader, goal, platform and all the user's answers, close to word for word
- "Author Profile" and "Brand Brief" tabs: the writer's and the brand's details (Steps 1 and 1b)
- "Image Prompts" tab: the Nano Banana prompts (Step 6)
- "LinkedIn Version" tab: the LinkedIn version, if the user publishes on LinkedIn too
- "Publishing Notes" tab: the headline options and their scores, the Sources list, the grade and scorecard, email preview text, tags, items still [TO CONFIRM] and ideas for follow-up articles

**Keep the user informed in the chat at each stage (required):**
1. As soon as enough information has been collected to write: "I have what I need. I'm now writing the article in the Claude Doc: [doc name and link]."
2. As soon as the article is finished in the doc: "The article is finished in the Claude Doc. I'm now writing the prompts for the [N] images."
3. As soon as the prompts are finished (Step 6): "The [N] image prompts are finished. They're in the next tab of the doc, called 'Image Prompts'. Copy each prompt and paste it straight into Nano Banana in Gemini: https://gemini.google.com/app. Would you like to check the article and the image prompts first, in case you want to make any changes? Or shall I go ahead and grade it now? If you check, tell me when you've finished and I'll go ahead with the grading." Then STOP and wait. Don't grade until the user says they're ready. If they check, wait until they say they've finished, re-read the doc (their edits win), and only then grade.

Use the real number of images for [N]. Send each message at that moment, not all together at the end. Update "Stage reached" in the Notes tab at each one.

## Step 6: Images (after writing, before grading)

Once the article is written, and before it is graded, create the image prompts so the grader sees the finished article with its images in place.

1. Pick 3 or 4 spots where an image adds the most: always a cover image at the top, then the strongest story moments. Put a marker in the article at each spot, such as [Image 1].
2. Write one prompt per image for **Nano Banana** (Google's image model in Gemini), in a separate tab called "Image Prompts". Tell the user in the chat when the prompts are finished, naming the tab (message 3 in Step 5). Each prompt is complete and ready to paste, with nothing for the user to fill in.
3. Every prompt starts with: "Landscape image, 16:9 aspect ratio, 1920 x 1080 pixels." Then it describes the scene, the main subject centred with space around it, the style and the mood. Add "No text or lettering in the image" unless the user wants words in it. 1920 x 1080 is used as it is for both Substack and LinkedIn; keeping the subject centred means nothing important is cut off in Substack's smaller previews.
4. Image 1 is the cover image on every platform.
5. Under the prompts, add these instructions for the user:
   - Open Nano Banana in Gemini: https://gemini.google.com/app (sign in with a Google account; choose Create image if it's offered).
   - Copy each prompt and paste it straight in. If the image doesn't come back as a wide landscape, reply: "Make it 16:9 landscape, 1920 x 1080."
   - Download each image, then upload it into your article in Substack or LinkedIn where its [Image N] marker is, and delete the marker.
6. If the user wants to appear in an image, tell them to attach their own photo in Gemini with a line such as "Use the person in the attached photo, keeping their face and features accurate."

## Step 7: Grade until 8+

Only start once the user has said they're ready (see message 3 in Step 5). Grading happens once, inside `article-writer` Step 8; here you only report its result, so the article isn't graded twice. The grader runs on the draft with the [Image N] markers and the Image Prompts tab in place, and **gives 2 scores every time: one with the images and one without**, as set out in the grader's "Two scores" section, so the user can decide whether to go ahead with the images.

Fixes are applied for up to 3 rounds, until it scores 8 or more. **Never change the user's own words without asking:** fixes to your own wording can be applied directly, but list every change made; any fix that would change what the user wrote or said must be shown to them first and only made if they agree. Then show the user both scores, the difference the images make, the changes made, and the one weakness still holding it back (usually a section that needs a real example only they can give). Save the scorecard in the Publishing Notes tab.

## Step 8: Ready-to-paste checklist

Don't publish or schedule anything.

**First, scan for anything left unfinished.** Search the main tab and the LinkedIn Version tab for "[TO CONFIRM" and for any "[Image" marker without an image prompt. If any remain, list each one with its section and ask the user for the missing fact or decision. Don't say the article is finished, or set the stage to "Finished", while a [TO CONFIRM] remains.

Then finish with a checklist:

- [ ] Headline (under about 60 characters) and subtitle, with the subtitle in your platform's subtitle box (Substack has one)
- [ ] Each [Image N] marker replaced by its image, then the marker deleted
- [ ] If you're not using an image, its [Image N] marker deleted
- [ ] No [TO CONFIRM] left in the article
- [ ] Sign-off, P.S. and call to action in place
- [ ] Email preview text and tags (Substack)
- [ ] LinkedIn version ready, if you publish there (LinkedIn newsletter, or a LinkedIn article if you don't have a newsletter)

Update "Stage reached" to "Finished". Then offer once to write 2 or 3 short Substack Notes or a LinkedIn teaser post to promote the article. Write them yourself, in the author's voice, each opening with a hook from the Hook Library. If the user is in Claude Code, also offer to save a copy of the article to a folder they choose.

## Tone with the user

Match the user's experience from the author profile. With experienced writers, talk as a peer and don't explain basics. With beginners, explain each term the first time it comes up, in a few plain words. Keep questions short and few in both cases. **Ask one question at a time** and wait for the answer; where an answer is a choice, show the options as a short list.

## What NOT to do

- Don't add your own points to the user's notes or article without asking, and always label which ideas are yours.
- Don't invent stories, numbers, quotes or results.
- Don't take any action that hasn't been agreed, such as saving to Google Drive or publishing.
- Don't assume the platform or the spelling: use the author profile.
- Don't show the grading details inside the article itself.
- Don't put the [SAF] tag in the article's headline, only in the doc's name.

---

# Hook Library (version 1, 50 hooks)

Selected from the 100 hooks in Blotato's `viral-hooks` skill, keeping those that suit long-form Substack and LinkedIn headlines and openings. Version 2 will add 50 more.

How to use them:
- **Choose hooks by fit and score, never at random.** When writing the headline options, follow these steps:
  1. **Match to the story.** Using the angle from `article-writer` Step 2, shortlist every hook from all 50 that fits the story, for example a confession story leans towards Confession, Mistake Callout and Curiosity Gap; a real result leans towards The Receipt and Transformation.
  2. **Keep only hooks the real material can fill.** Drop any hook whose brackets would need an invented number, result, expert or time period.
  3. **Score each candidate headline 1 to 10 on each of 4 criteria** from the `article-grader` "Headline & subtitle" test: **Opens** (would it get opened from an inbox or a feed), **Specific** (is it specific, curious or promising a clear payoff), **Length** (under about 60 characters scores 10; longer loses points), **Pays off** (does the article deliver it, no clickbait). Its overall score is the average of the 4.
  4. **Keep the 5 highest-scoring headlines**, with no more than 2 from the same category so the options stay different.
  5. **Recommend the highest scorer.** Show the 5 in a table: headline, hook used, the 4 criterion scores, the overall score, and one line on why it fits the story.
- Fill every bracket with a real specific from the author's material. Never invent numbers, results or experts.
- Adapt the wording to the author's voice. Headlines stay under about 60 characters.
- For the first sentence of the article, avoid opening with "Here's" (it fails the first-3-words test). Reword the hook so a moment, number or claim comes first.

**1. The Receipt (proof, numbers, results)**
- I tested [N] [things]. Only [smaller N] worked.
- I [did specific thing] for [time period]. Here's what happened.
- [Big accomplishment], here are [N] lessons.
- I audited [N] [things]. Here are [N] tips to [outcome].
- I asked [N] experts about [topic]. Here's what they said.
- How I went from [past situation] to [result] in [time].
- Here's how I [achieved result] in [time frame].

**2. Contrarian / Myth-Buster**
- Most people think [common belief]. Here's why they're wrong.
- Here's why [common advice] doesn't work.
- [Topic] is overrated.
- Unpopular opinion: [contrarian take].
- Here's why I disagree with [common belief].

**3. Mistake Callout**
- [N] mistakes you're making with [task].
- Avoid these common errors when [task].
- As a [niche], please stop making this mistake.
- Here's why you've been doing [task] wrong all along.
- Don't make the same mistake I did with [thing].

**4. Steal This**
- I copied [specific thing]. Here's what happened.
- [Famous brand] does [specific thing]. I tried it. Result: [outcome].

**5. Curiosity Gap**
- Here's what nobody tells you about [topic].
- Here's what I wish I knew before I started.
- Here's a secret I learned the hard way.
- Here's what happened when I tried [action].

**6. Listicle / Number**
- [N] things about [niche] I wish I knew earlier.
- [N] [niche] tools that save you hundreds of hours.
- Here are [N] signs that you should [action].
- [N] steps to master [skill] that lead to [benefit].
- [N] things you need to stop doing right now.

**7. Secret / Insider**
- Here's the secret to [outcome].
- The secret to [topic] is [secret most people skip].

**8. Audience Callout**
- 99% of [audience] don't understand this.
- 98% of [niche] gets this wrong. Maybe you do too.
- [Specific group], don't [action]. Here's why.

**9. Question**
- Did you know [shocking statistic]?
- Are you still [common action]?
- Ever wonder why [pain point] keeps happening?
- Are you making this mistake with [task]?

**10. Transformation / Story**
- Here's the before and after of [project].
- How I [achieved result] without [common requirement].
- I challenged myself to [hard thing]. Here's what happened.
- I did [thing] for a week. Here's what happened.
- Here's a simple habit that transformed my [life / health / work].

**11. Speed / How-To**
- Here's how to [goal] in just [short time].
- Here's how to [goal] without [common obstacle].
- Here's how to [goal] with zero experience.
- Here's how to [goal] on a budget.

**12. Confession**
- I can't believe I'm about to say this, but [admission].
- Here's a tough pill that [audience] can't swallow.
- I have to confess something I've avoided saying.
- I used to [do thing wrong]. Now I swear by [the fix].3737