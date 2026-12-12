# The AI Workflow Guide

*Four prompting techniques that make AI answers clearer, faster to understand, and easier to act on — plus the step-by-step workflow that ties them together.*

Inspired by techniques shared by Andrej Karpathy. Written to be used, not just read: every technique comes with a copy-paste prompt you can drop into any AI assistant.

---

## The mindset shift

AI makes building things cheap. Code, documents, tools, explanations — all of it can be generated in minutes. So the valuable skill is no longer *making* the thing by hand. The skill is:

1. **Directing** — telling the AI exactly what outcome you want.
2. **Reviewing** — checking the result, catching what is wrong, and asking for the fix.

Think of every output as a **custom, disposable tool**: made for one job, used, and thrown away or kept only if it earns its place. You are the director. The AI is the crew.

---

## Technique 1 — Simplified Technical English

**What it is:** ASD-STE100 is the writing standard used in aerospace manuals, where a misunderstood sentence can cost lives. Its rules force clarity: short sentences, one idea per sentence, simple words, active voice, no idioms. Applying about 80% of those rules to AI answers makes them much clearer while keeping a natural tone.

**When to use it:** explanations, instructions, study notes, documentation, anything you need to understand on the first read.

**Copy-paste prompt:**

```text
Explain [TOPIC] using Simplified Technical English (ASD-STE100 style):
- Short sentences. One idea per sentence.
- Simple, common words. No idioms, no slang.
- Active voice.
- Define each technical term the first time you use it.
- Keep a natural, friendly tone.
```

**Why it works:** AI models default to long, dense paragraphs. The STE rules act like a filter — the same knowledge comes out in small, checkable pieces.

---

## Technique 2 — Diagrams over text walls

**What it is:** Instead of reading ten paragraphs about how a system works, ask for a diagram. A picture shows structure, order, and relationships at a glance.

**When to use it:** systems, processes, networks, timelines, anything with parts that connect.

**Copy-paste prompts:**

```text
Draw a diagram of [SYSTEM / PROCESS]. Show each part as a labeled box
and draw arrows for how data or steps flow between them.
Use Mermaid syntax so I can render it anywhere.
```

```text
Make a table comparing [A] vs [B]: what each one does, when to use it,
one strength, one weakness.
```

**Why it works:** your eyes process structure faster than sentences. A diagram also exposes gaps — if the AI cannot draw it cleanly, the explanation was probably fuzzy too.

---

## Technique 3 — Interactive HTML pages (disposable tools)

**What it is:** Instead of asking the AI to *describe* a calculator, a planner, or a tracker, ask it to *build* one as a single HTML page you can open in a browser. Sliders, buttons, inputs — a real tool, made in one prompt, for exactly your situation.

**When to use it:** calculators, checklists, planners, comparisons, study flashcards, dashboards, anything you would otherwise do by hand or in a spreadsheet.

**Copy-paste prompt:**

```text
Build a single self-contained HTML page that [DOES THE JOB].
- All CSS and JavaScript inline, no external files.
- Inputs for [VALUES I WILL CHANGE].
- Show the result updating live as I change the inputs.
- Clean, readable design that works on a phone.
Give me the complete file, ready to save and open.
```

**Why it works:** this is the disposable-tool idea in action. The page does not need to be perfect or permanent. It needs to answer your question today. If it proves useful, keep it and improve it. If not, delete it and build a better one tomorrow.

---

## Technique 4 — Custom explainer videos

**What it is:** Instead of searching for a video that almost covers your topic, generate a short explainer made for exactly your question, your level, and your examples.

**When to use it:** learning a new concept, reviewing before an exam, understanding a process that is easier to watch than to read.

**Copy-paste prompt (script first):**

```text
Write a 2-minute explainer video script about [TOPIC] for a beginner.
- One idea per scene. Number the scenes.
- For each scene: the narration line, and what should be on screen.
- Use one everyday analogy that runs through the whole video.
- End with a one-sentence summary I can memorize.
```

Then feed the script to a video tool, or read it aloud over slides. Script first, visuals second — never the other way around.

**Why it works:** a generic video teaches a generic audience. A custom one teaches *you*, with your analogy, at your pace.

---

## The step-by-step workflow

Put the four techniques together and you get a repeatable loop:

### Step 1 — Define the outcome
Before you prompt, write one sentence: *"When this is done, I will have ___ and I will use it to ___."* If you cannot finish that sentence, you are not ready to prompt.

### Step 2 — Prompt in Simplified English
State the job with the Technique 1 rules. Short sentences. One idea per sentence. Name the format you want back: list, table, diagram, page, script.

### Step 3 — Ask for the picture
For anything with structure, request the diagram or table (Technique 2) before the long explanation. See the shape first, then read the details.

### Step 4 — Build the disposable tool
If you will repeat the task or change the numbers, do not settle for a text answer. Ask for the interactive page (Technique 3). One prompt, one file, working tool.

### Step 5 — Review like a director
Check the result against your Step 1 sentence. Test the tool with numbers you already know. Read the explanation looking for the one sentence that does not make sense. Your job is not to fix it by hand — your job is to *name* what is wrong and send it back.

### Step 6 — Iterate in small steps
One correction per message. "The total is wrong when shipping is free — fix only that." Small, named fixes keep the AI from breaking what already works.

### Step 7 — Save what earns its place
Keep the prompts that worked. Keep the tools you reuse. Delete the rest without guilt — they were disposable by design. Over time, your saved prompts become your personal playbook.

---

## Cheat sheet

| Situation | Technique | Ask for |
|---|---|---|
| "I don't understand this" | 1 — Simplified English | Short sentences, defined terms |
| "How does this system fit together?" | 2 — Diagram | Labeled boxes and arrows |
| "I keep calculating this by hand" | 3 — Disposable tool | One HTML page, live inputs |
| "I learn better by watching" | 4 — Explainer video | Numbered scenes, one analogy |
| "The answer is almost right" | Review loop | One named fix per message |

---

## Golden rules

1. **Outcome first.** One sentence before every prompt.
2. **Format is part of the request.** List, table, diagram, page, script — say which.
3. **Small fixes.** One correction at a time.
4. **Verify with known answers.** Test tools with numbers you can check.
5. **Disposable by default.** Keep only what earns its place.
6. **You direct, AI builds.** Never accept the first draft as final — review it.
