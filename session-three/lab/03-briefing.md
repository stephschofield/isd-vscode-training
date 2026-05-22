# Lab 3 — From Strategy to Executive Story

> **Goal:** In about 60 minutes, turn the Lab 2 themes and recommendation into
> two polished, executive-ready deliverables — a `.docx` overview and a
> `.pptx` deck — that your COO could read in 5 minutes and act on.
> Copilot drafts every section; you steer, push back, and tighten
> until each one reads like something you'd send.

## Before you begin

This lab is about **steering and editing, not handwriting**. The default
reflex with AI is "have it write the thing for me" — and the opposite
reflex ("I'll write it all by hand") is just as wrong. Today you'll do
neither. Copilot will produce every first draft. **You** will read it
out loud, push back, tighten it, and decide whether each sentence
survives. By the end of the session you'll feel where your judgment
mattered and where Copilot earned its keep.

Two things to keep in mind as you go:

- **The briefing is `templates/briefing-template.md`.** That's where
  most prompts below write. Two exceptions: Part 4 writes the timeline
  into `templates/timeline-template.md`, and Part 6 writes the deck
  outline into `templates/deck-outline-template.md`. Keep all three
  tabs handy.
- **Every prompt goes into the Copilot Chat panel in Agent mode.**
  Agent mode is what lets Copilot read your other open files (the
  persona, the options memo, the themes) and edit the template directly
  when you ask it to. If you're in a different mode, the prompts will
  still run — but Copilot won't be able to write into the template for
  you, and you'll have to paste the output in by hand.

You are **advocating for** the recommendation in
`from-previous-session/options-memo.md` — not re-deciding among the three
options. Lab 2 made the call; today you make the case.

The Markdown briefing you author is the **authoring intermediate**. In
Part 6 you'll convert it (plus a one-page slide outline) into a
`final/briefing.docx` and `final/deck.pptx` you can hand to a real exec.

---

## Part 0 — Set up your workspace and Copilot Chat (5 min)

1. **Open `session-three/` as your workspace folder.** You should be in
   **VS Code Desktop** (the Codespace launch handed off to the desktop
   app). Codespaces opens the whole repo by default — use
   **File → Open Folder…** and pick `session-three/`. Every path in
   this walkthrough is relative to that folder, so the Explorer should
   show `final/`, `from-previous-session/`, `lab/`, `prompts/`, `scripts/`,
   and `templates/` at its root. (Want to run fully locally instead,
   with no Codespace? Clone `https://github.com/stephschofield/isd-vscode-training.git`
   and open the `session-three/` folder in VS Code Desktop. You'll also need to
   install [Pandoc](https://pandoc.org/installing.html) — it's
   pre-installed in the Codespace but required by Step 6b's build script.)
2. Open these files in side-by-side tabs:
   - `templates/exec-persona.md`
   - `templates/briefing-template.md`
   - `from-previous-session/options-memo.md`
3. The lead reads `templates/exec-persona.md` aloud once. Listen — it
   sets the voice you'll write in for the next 60 minutes.
4. Open the **Copilot Chat** panel (the chat bubble icon in the left
   sidebar of VS Code). Set the chat mode dropdown to **Agent** and
   leave it there for the whole lab — Agent mode gives Copilot
   workspace-wide visibility (it can read the persona, template, and
   options memo by name) and lets it edit files when we ask it to.
   If the **Agent** option isn't in the dropdown, or VS Code Desktop
   didn't launch from the Codespace, flag a lead before you start.
5. Open the Markdown preview for `templates/briefing-template.md`
   side-by-side. **On Windows/Linux:** press **Ctrl+K**, release, then
   press **V**. **On macOS:** press **⌘ K**, release ⌘, then press **V**
   (no modifier on the second key).
   (This is *not* the same as Ctrl/Cmd + Shift + V — that opens preview
   in the same pane and hides your draft.) If the keyboard shortcut
   doesn't work, right-click the file in the file explorer and pick
   **Open Preview to the Side**.

You should now have the briefing template open, the persona in your head,
and Copilot Chat ready. Don't write anything yet.

---

## Part 1 — Draft the TL;DR (8 min)

The TL;DR is the only thing Alex will read if they only have 20 seconds.
The target is **three sentences, 60 words or less**: what the
recommendation is, why now, what the ask is.

**Where this lands:** the TL;DR section near the top of
`templates/briefing-template.md` (the blockquote placeholder).

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

### Step 1 — Ask Copilot for a rough first draft

In Copilot Chat, paste this prompt verbatim:

```
Read from-previous-session/options-memo.md and write a 3-sentence
TL;DR (60 words or less) for the briefing in
templates/briefing-template.md. Sentence 1: what we recommend.
Sentence 2: why now. Sentence 3: what we're asking for. Use plain
language, no hedging, no marketing voice. Write the draft directly
into the TL;DR section of templates/briefing-template.md, replacing
the blockquote placeholder.
```

When Copilot proposes an edit to the template, accept it. You now have
an ugly first draft on the page. **Read it aloud.**

### Step 2 — Push back and tighten

The first draft will be either too long, too generic, or both. That's
fine — your job is to steer the second pass. In Copilot Chat, paste:

```
Tighten the TL;DR you just wrote in templates/briefing-template.md to
3 sentences, total 60 words or less. Don't change what I meant. Show
me what you cut and why, then apply the change to the file.
```

The "show me what you cut and why" forces Copilot to surface its
decisions. Read what it cut. **You decide whether each cut is right.**
If it removed something that actually matters, push back in chat:
*"Put back the phrase about the lightning block — that matters. Re-tighten
without losing it."*

Iterate until the TL;DR in the template reads like something you'd send.

---

## Part 2 — Draft the Recommendation (7 min)

Now the Recommendation paragraph. This is where Alex finds out what
decision you're asking for. Hedging here destroys the briefing.

**Critical:** You are advocating for **the recommended option** in
`from-previous-session/options-memo.md`. Don't re-litigate the three
options. Don't introduce alternatives. The Lab 2 memo already made the
call — your job is to make the case for it, in one paragraph, in
Alex's voice.

**Where this lands:** the Recommendation section of
`templates/briefing-template.md`.

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

### Step 1 — Ask Copilot for a first-draft paragraph

In Copilot Chat, paste this prompt verbatim:

```
Read from-previous-session/options-memo.md and write a 75–100 word
Recommendation paragraph for templates/briefing-template.md. Advocate
for the recommended option — do not re-litigate alternatives. Open
with "We recommend…", not "We could consider…". State the decision
plainly. Write the draft directly into the Recommendation section of
templates/briefing-template.md, replacing the placeholder.
```

Accept Copilot's edit when it proposes one. Now you have a first-draft
paragraph in the template. **Read it aloud.**

### Step 2 — Run the hedge-detection prompt

Even when you ask for "no hedging," the first draft will sneak hedges
in: *could, might, potentially, in some cases, appears to.* This second
prompt forces Copilot to find and fix them. Paste into Copilot Chat:

```
Look at the Recommendation paragraph you just wrote in
templates/briefing-template.md. List every word or phrase that hedges,
softens, or qualifies the recommendation. For each one, suggest a
sharper replacement that keeps the meaning. Then apply the sharper
version to the file.
```

Read what Copilot flagged. Some hedges are honest (we really don't
know). Most aren't (we know, we're just being polite). If Copilot
sharpened something that should have stayed soft, push back in chat:
*"Keep 'we expect' in sentence 2 — that one's honest. Re-apply with
that change."*

Iterate until the paragraph in the template reads sharp and direct.

---

## Part 3 — Build the Why-this-program-shape narrative (12 min)

This is the most important section of the briefing — and the most
common one to get wrong. The instinct is to make it a bullet list.
**Don't.** Executives skip bulleted "why" sections because they don't
tell a story. Yours will be **three short paragraphs of prose**,
written one at a time.

**Per-loop budget: ~4 min each** (1 min asking Copilot for bullets,
1 min reviewing the bullets, 1 min for the bullets-to-paragraph round
trip, 1 min reading aloud and assessing fidelity). If you fall behind,
trim the bullet review — but do **not** skip the read-aloud step. That
step is where you learn to edit AI output instead of accepting it.

### Set up the scratch area

**Where this lands:** the bottom of `templates/briefing-template.md`.
You'll work in this scratch area, then move the finished prose **up
into** the "Why this program shape" section of the same file.

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

Ask Copilot to create the scratch area for you. Paste into Copilot Chat:

```
At the bottom of templates/briefing-template.md, add a new heading
"## Scratch (delete before sending)" with three empty subsections under
it: "### Loop 1 bullets — What did the data and stakeholders say?",
"### Loop 2 bullets — Why does this shape serve those signals?", and
"### Loop 3 bullets — What would we learn from running it?". Leave
them empty; I'll fill them with the next prompts.
```

You'll run the same shape three times — once per paragraph. Each loop
is two prompts: Copilot drafts bullets in the scratch area, you review
them, then Copilot converts bullets to a paragraph and you push back.

### Loop 1 — Paragraph 1: What did the data and stakeholders say?

**Prompt 1.1 — Draft the bullets into the scratch area.**
In Copilot Chat, paste:

```
Read from-previous-session/themes.md and from-previous-session/options-memo.md.
Then write 4–6 bullets answering "What did the data and stakeholders
say?" — the signals from the submissions, stakeholder interviews, and
audience survey that point at the recommended program shape. Write the
bullets directly into the "### Loop 1 bullets" subsection of
templates/briefing-template.md. Keep each bullet short and concrete.
Don't editorialize.
```

Accept the edit. **Read the bullets.** If one is wrong or missing the
point, push back in chat: *"Drop bullet 3 — that's not in the data.
Add a bullet about the gap between what speakers proposed and what the
audience asked for. Update the scratch area."*

**Prompt 1.2 — Convert the bullets to a paragraph in the Why section.**
This is the most powerful prompt in the whole series. In Copilot Chat,
paste:

```
Take the bullets you just wrote in the "### Loop 1 bullets" subsection
of templates/briefing-template.md and rewrite them as a single short
paragraph (~60–70 words) that an exec would actually read. Keep the
logic; lose the bullets. Use plain language and short sentences. Don't
add anything that isn't in the bullets. Place the paragraph in the
"Why this program shape" section of the same file as paragraph 1
(replacing the placeholder there). Leave the bullets in the scratch
area for now.
```

Read the paragraph aloud. **Does it actually say more than the
bullets, or does it just sound fancier?** If it's the second, push
back in chat: *"That's flowery. Tighten to 60 words and reuse the same
language the bullets used. Re-apply."*

### Loop 2 — Paragraph 2: Why does this shape serve those signals?

Same two prompts, second subsection of the scratch area.

**Prompt 2.1 — Draft the bullets.** In Copilot Chat, paste:

```
Now write 4–6 bullets answering: "Why does this program shape serve
those signals?" Use the same sources (themes.md and options-memo.md).
Focus on how the three-track + lightning-block shape maps to the
signals from Loop 1 — not on what we'd learn (that's the next loop).
Write directly into the "### Loop 2 bullets" subsection of
templates/briefing-template.md.
```

Review the bullets. Push back the same way: *"Bullet 2 repeats Loop 1
— replace it with a bullet on how the lightning block surfaces
non-obvious speakers."*

**Prompt 2.2 — Convert to paragraph 2 in the Why section.** In Copilot
Chat, paste:

```
Take the bullets in the "### Loop 2 bullets" subsection and rewrite
them as a single short paragraph (~60–70 words) for the "Why this
program shape" section of templates/briefing-template.md. Add it as
paragraph 2 (after paragraph 1, with a blank line between them). Keep
the logic; don't add anything new.
```

Read paragraphs 1 and 2 aloud together. They should flow. If paragraph
2 contradicts or repeats paragraph 1, push back in chat.

### Loop 3 — Paragraph 3: What would we learn from running it?

Same two prompts, third subsection of the scratch area.

**Prompt 3.1 — Draft the bullets.** In Copilot Chat, paste:

```
Now write 3–5 bullets answering: "What would we learn from running
this program shape that we don't already know?" Use the same sources
(themes.md and options-memo.md). Focus on the open questions Year 1
would answer — which themes draw the strongest day-of attendance,
whether the lightning block is the right home for cross-cutting
content, and anything else this shape would teach us. Write directly
into the "### Loop 3 bullets" subsection of
templates/briefing-template.md.
```

Review the bullets. Push back if any of them restate Loop 1 or Loop 2
instead of naming something we'd actually learn.

**Prompt 3.2 — Convert to paragraph 3 in the Why section.** In Copilot
Chat, paste:

```
Take the bullets in the "### Loop 3 bullets" subsection and rewrite
them as a single short paragraph (~60–70 words) for the "Why this
program shape" section of templates/briefing-template.md. Add it as
paragraph 3 (after paragraph 2, with a blank line between them). Keep
the logic; don't add anything new.
```

Read paragraphs 1, 2, and 3 aloud together. They should flow as a
single argument: what we heard, why this shape, what we'd learn. If
paragraph 3 just restates the others, push back in chat.

### Clean up the scratch area

Once all three paragraphs are in the Why section and you're happy
with them, paste into Copilot Chat:

```
Delete the "## Scratch (delete before sending)" heading and all three
of its subsections from templates/briefing-template.md. Leave the
rest of the file untouched.
```

Your Why section is now three paragraphs, ~180–210 words total, with
no scratch leftover.

---

## Part 4 — Themes section + the Timeline (10 min)

You now need to fill the Themes section of the briefing and the
Timeline table. Both pull from
`from-previous-session/theme-session-map.csv` and `themes.md`.

### Themes section

There are 5 themes in `themes.md` but you'll write **4 paragraphs**:
one each for the 3 highest-signal themes (which become your Track A /
B / C headers) and **one combined paragraph** for themes 4 and 5
(which become the lightning block). See `final/briefing.md` for the
shape if you get stuck.

**Where this lands:** the Themes section of
`templates/briefing-template.md` — replace the single blockquote with
four paragraphs in this order: Track A, Track B, Track C, then one
combined paragraph for the lightning-block themes (Developer
Experience + Engineering Leadership).

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

For **each** of the four paragraphs, run this Copilot prompt. Replace
`<theme name>` with the theme you're working on (e.g., "Developer
experience"). For paragraph 4, name **both** themes 4 and 5 in the
prompt and ask for one combined paragraph.

```
Read the entry for "<theme name>" in from-previous-session/themes.md.
Rewrite it for a skeptical COO (Alex — see templates/exec-persona.md)
as a 3-sentence paragraph max. Name the audience the track serves.
No jargon, no marketing voice. Append it to the Themes section of
templates/briefing-template.md as paragraph N (1 = Track A, 2 = Track
B, 3 = Track C, 4 = combined lightning-block paragraph). If the single
blockquote placeholder is still present (it will be on the first run),
replace it with this paragraph. Otherwise append this paragraph below
the last existing one with a blank line between paragraphs.
```

After each paragraph lands in the template, **read it aloud.** Push
back on anything that still sounds like marketing copy or that drops
the audience: *"You lost who this track is for. Re-write naming
audience explicitly — engineering managers leading 5–15 person teams."*

### Timeline

The Timeline is a CSV-lookup task, not a writing task. You'll ask
Copilot to do the lookup and fill the table, then verify what it did.

**Where this lands:** `templates/timeline-template.md` first, then
copied into the **Event timeline** section of
`templates/briefing-template.md`.

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

**Step 1 — Pick the three track themes.** In Copilot Chat, paste:

```
Read from-previous-session/options-memo.md and tell me which three
themes the recommendation names as Track A, Track B, and Track C.
List them as: Track A: <theme>, Track B: <theme>, Track C: <theme>.
Don't change any files yet.
```

Note Copilot's answer. If it picked the wrong themes, point at the
options memo and ask again: *"Re-read the 'Recommended program shape'
section — Track A should be the top-signal theme, not the second."*

**Step 2 — Fill the timeline.** In Copilot Chat, paste:

```
Open templates/timeline-template.md and
from-previous-session/theme-session-map.csv. Do all of the following:

1. Label Track A, Track B, and Track C with the three themes you
   identified in the previous step.
2. For each empty cell in the three track columns, pick a session
   from the CSV whose primary theme matches the track AND whose
   duration_minutes is 45. Fill the cell with "<session_id> <speaker
   name> — <abbreviated title>". Keep session ID and speaker name
   verbatim; abbreviate the title to the shortest form that still
   says what the session is about (see final/timeline.md for the
   style).
3. Add a lightning block row before the closing recap row:
   | 16:00–16:30 | Lightning block (all-hands) — DX & Eng Leadership: [Surname A], [Surname B], [Surname C] (3 × 10 min) | (all-hands) | (all-hands) |
4. Shift the closing recap row to 16:30–17:00 so it follows the new
   lightning block.
5. Pick 3 lightning-block speakers from theme-session-map.csv whose
   primary theme is Developer experience or Engineering leadership
   AND whose duration_minutes is 45. Replace [Surname A/B/C] in the
   row you added in step 3 with their surnames.

Apply all changes to templates/timeline-template.md.
```

**Step 3 — Verify.** Open `templates/timeline-template.md` and skim
the table. Spot-check three things: (a) every track cell has a 45-min
session, not a 30-min one (the six 30-min sessions are S011, S012,
S017, S022, S026, S028 — they should not appear in any track or
lightning row); (b) the closing recap row says `16:30–17:00`, not
`16:00–16:30`; (c) the three lightning-block surnames match speakers
whose theme is Developer experience or Engineering leadership. If
anything is off, push back in chat with the specific row.

**Step 4 — Copy the table into the briefing.** In Copilot Chat, paste:

```
Copy the entire Markdown table from templates/timeline-template.md
into the `## Event timeline at a glance` section of
templates/briefing-template.md, replacing the blockquote placeholder
there. Paste it inline — don't link to it.
```

---

## Part 5 — Risks and "What we need from you" (5 min)

Two short sections. Both are bullets — these are the only sections in
the briefing that should be bullets.

**Where this lands:** the **Risks and tradeoffs** section and the
**What we need from you** section of `templates/briefing-template.md`.

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

### Step 1 — Draft Risks and tradeoffs

In Copilot Chat, paste:

```
Read from-previous-session/options-memo.md (especially the "Risks"
and "What we're trading off" sections) and write 3–5 bullets for the
"Risks and tradeoffs" section of templates/briefing-template.md.
Cover: what we considered and rejected, what could still go wrong,
and what we'd accept losing if we had to. Be honest — no hand-waving.
Write the bullets directly into the section, replacing the
placeholder.
```

Read the bullets aloud. Hand-wavy risks make Alex distrust the whole
briefing. If a bullet is vague (*"adoption could be slow"*), push back
in chat: *"Bullet 2 is too vague. Rewrite as a concrete risk — e.g.,
'If Track C audience is below 20, we'll cut it mid-day and re-flow
those attendees to A and B' — and update the file."*

### Step 2 — Draft What we need from you

In Copilot Chat, paste:

```
Read the "What we need to decide" list at the bottom of
from-previous-session/options-memo.md and convert it into 2–3 bullets
for the "What we need from you" section of templates/briefing-template.md.
Each bullet must start with a decision verb — Approve, Assign, Confirm,
or Greenlight. These are decisions, not "support." Write the bullets
directly into the section, replacing the placeholder.
```

Read the bullets aloud. If any bullet starts with a soft verb
(*"consider," "review," "think about"*), push back in chat: *"Bullet 1
starts with 'consider' — that's not a decision. Rewrite starting with
Approve or Greenlight and re-apply."*

You're done with the Markdown briefing. Time to convert it.

---

## Part 6 — Build the deliverables, read aloud, reflect (15 min)

You now have a complete Markdown briefing. Time to turn it into the two
files an exec actually opens — a Word doc and a PowerPoint deck — then
land the lesson.

**Step 6a — Build the deck outline (5 min).** Open
`templates/deck-outline-template.md` side-by-side with your filled
`templates/briefing-template.md`.

**Where this lands:** the 7 slide placeholders in
`templates/deck-outline-template.md`.

**Where you'll prompt:** the Copilot Chat panel, in Agent mode.

In Copilot Chat, paste:

```
Read templates/briefing-template.md (the briefing you just finished)
and map it into the 7-slide outline in
templates/deck-outline-template.md. Each slide already has an H1
heading that IS the slide title — leave every "#" heading exactly as
written. For each slide, replace only the "> [Replace…]" blockquote
beneath the heading; do not add, remove, or rewrite the H1 title.
For slides 2–7, replace the blockquote with 3–5 short bullets pulled
from the matching section of the briefing — one short line each, no
content that isn't in the briefing. **Special case — slide 1 (the
cover slide "Meridian Innovation Summit — Program Recommendation"):**
its blockquote asks for three lines, not bullets. Replace it with
exactly three lines — your name + role, today's date, and the
sentence "Decision requested" — not a bulleted list. Don't add or
remove any "#" headings — the deck has 7 slides by design. Don't add
"##" headings inside a slide — Pandoc reads them as new slide
breaks. Apply all changes to templates/deck-outline-template.md.
```

Open `templates/deck-outline-template.md` and skim the result. If a
slide's bullets don't match its title (e.g., slide 4 is titled
"Timeline" but the bullets are about risks), push back in chat:
*"Slide 4 bullets are wrong — they're about risks, not the timeline.
Re-pull the timeline content from the Event timeline section of the
briefing and re-apply."*

**Step 6b — Run the conversion (3 min).** Open the integrated terminal
<!-- markdownlint-disable-next-line MD037 -->
in VS Code: **Ctrl/Cmd + backtick** (`` ` ``). Run:

- **macOS / Linux:** `bash scripts/build-deliverables.sh`
- **Windows:** `powershell -ExecutionPolicy Bypass -File scripts\build-deliverables.ps1`

Two files appear in `final/`: `final/briefing.docx` and
`final/deck.pptx`. These overwrite the pre-baked canonical copies of
those two files in your local clone — that's expected. The Markdown
reference files in `final/` (`briefing.md`, `timeline.md`,
`deck-outline.md`) are untouched. Run
`git restore final/briefing.docx final/deck.pptx` later if you want
the canonical PowerPoint and Word back. If you see
`error: pandoc is not on PATH`, install Pandoc from
<https://pandoc.org/installing.html> and re-run.

**Step 6c — Open and confirm (5 min).** In the VS Code file explorer,
right-click `final/deck.pptx` → **Reveal in File Explorer** (Windows) /
**Reveal in Finder** (macOS) → double-click to open in PowerPoint.
Same for `final/briefing.docx` in Word. Skim both. Note **one thing**
you'd polish in PowerPoint after the session — that's your take-away
follow-up.

Read the briefing out loud at a normal pace. Time yourself. **Target:
under 5 minutes.** If you ran over, paste into Copilot Chat:

```
The briefing in templates/briefing-template.md is too long — I read
it aloud and went over 5 minutes. Cut it by ~30% without losing any
section. Tell me what you cut and why, then apply the cuts to the
file.
```

Read what Copilot says it cut. If it removed something you actually
needed (a specific risk, the lightning-block rationale, a named
audience), push back in chat: *"Put back the bullet about the
lightning-block audience size — that matters. Re-tighten without it."*

Then re-run `scripts/build-deliverables.{sh,ps1}` if you want the
shortened version reflected in the `.docx` and `.pptx`.

**Step 6d — Reflection (2 min).** Close all your tabs except this one.
The lead will pose a reflection question and ask you to sit in silence
for 30 seconds before anyone shares. The question is:

> *Where in your real job could you use this exact loop next week?*

Don't put it in Copilot. Don't even type it. Just have the answer ready
when the lead invites the room to share.

---

## You're done.

You have a polished `final/briefing.docx` and `final/deck.pptx` on
your machine — two files you could plausibly walk into your real
leadership meeting with. The Markdown source lives in `templates/`;
the canonical "what good looks like" reference lives in `final/`
(`final/briefing.md`, `final/timeline.md`, `final/deck-outline.md`,
`final/briefing.docx`, `final/deck.pptx`) for self-review after the
session. Step 6b overwrote `final/briefing.docx` and `final/deck.pptx`
with your work — run
`git restore final/briefing.docx final/deck.pptx` if you want the
canonical examples back.

That's the whole series: **clean → synthesize → communicate.**

Pick the one Copilot prompt you used today that surprised you the most.
That's the one you'll use tomorrow.
