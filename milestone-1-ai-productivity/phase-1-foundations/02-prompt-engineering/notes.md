# Hour 02: Prompt Engineering Mastery

**Deliverable:** 10-prompt personal library saved to `prompt-library/`
**Session Length:** ~2 hours instruction + exercises

---

## Before You Start

You now know that AI is a pattern-matching machine, not a thinking brain — but knowing _what_ the tool is doesn't tell you _how to use it well._

**Prompt engineering** is the skill of communicating with a pattern-matching machine so that it produces the output you actually want, not just the output that _looks_ plausible. Most people never learn this. They type messy one-liners into ChatGPT, get mediocre results, and assume "AI isn't that useful." The good news: the difference between a bad prompt and a good one isn't magic — it's a learnable craft.

### Learning Objectives
- Understand why vague prompts produce generic results — and how specificity transforms output
- Master the **PCTC Framework**: Persona, Context, Task, Constraints
- Learn advanced techniques: chain-of-thought, few-shot prompting, role prompting, mega-prompts
- Practice the **Iteration Loop** — the meta-skill of diagnosing and fixing prompts that fail
- Build a personal prompt library of 10 reusable, battle-tested templates
- Learn to measure prompt effectiveness objectively

### Why This Hour Matters
Every single future hour in this course — creative writing, video production, coding, building agents — depends on your ability to write precise prompts. **If you master this hour, every other hour becomes 10x easier.**

### Session Agenda (2 hours)

| Time | Section | What You'll Do |
|------|---------|---------------|
| 0:00-0:10 | Part 1: The Problem with Vague Prompts | Learn the core principle + Exercise 1 |
| 0:10-0:30 | Part 2: The PCTC Framework | Master the 4-layer framework + Exercise 2 |
| 0:30-0:55 | Part 3: Advanced Techniques | Chain-of-thought, few-shot, roles, mega-prompts + Exercise 3 |
| 0:55-1:15 | Part 4: Common Pitfalls & How to Fix Them | Prompt Doctor exercise |
| 1:15-1:40 | Part 5: The Iteration Loop | Live iteration exercise + cross-model testing |
| 1:40-2:00 | Part 6: Building Your Prompt Library | Create first 3 prompts in class + Exercise 7 |

---

## Part 1: The Problem with Vague Prompts (10 min)

### The Single Most Common Mistake

Imagine you ask an AI:

> *"Write me a blog post about productivity."*

What happens? The AI produces _something._ It will be grammatically correct, confidently worded, and utterly generic — sounding like every productivity blog post ever written, because statistically, that's what the prompt matches.

Now compare:

> *"Write a 500-word blog post about productivity for university students during exam season. Focus on three specific strategies: time-blocking, the Pomodoro method, and digital minimalism. Use a conversational tone. Include one real study or statistic per strategy. End with a 3-step action plan they can start tomorrow."*

Same topic. Same AI. Completely different result. Why? The second prompt gives the pattern-matching machine a **narrower target to aim at.**

### The Core Principle

**Specificity is everything.** The AI will fill every gap you leave. If you don't specify tone, it guesses. If you don't specify length, it guesses. If you don't specify audience, it guesses. And its guesses are always the safest, most generic option available.

Think of it like giving directions:
- Bad: "Go to the restaurant." → You end up at any restaurant
- Better: "Go to the Italian restaurant." → Better, but which one?
- Best: "Go to the red brick Italian restaurant on 5th Street, the one with the green awning, to meet Sarah at 7pm." → No ambiguity

### The Gap Principle

Every missing piece of information in your prompt is a "gap" the AI must fill. The AI fills gaps by defaulting to the statistical average of all examples it has seen. If you want extraordinary results, **leave zero gaps.**

| Gap You Leave | What AI Defaults To | Result |
|--------------|-------------------|--------|
| No persona | "Generic helpful assistant" | Safe, boring, predictable |
| No audience | "General public" | Middle-school reading level |
| No tone specified | "Neutral/professional" | Robotic, no personality |
| No length | ~300-500 words | Either too short or too long |
| No format | Paragraphs | No structure, hard to scan |

---

> 🖐️ **In-Class Exercise 1: The Specificity Test** (5 min)
>
> Open ChatGPT or Claude. Run both prompts below and compare side by side.
>
> **Vague:** *"Give me tips for studying better."*
>
> **Specific:** *"I'm a university student preparing for a biology final exam in 2 weeks. I have 3 hours per day to study and I get easily distracted by my phone. Give me a detailed daily study schedule, with specific study techniques backed by research, and strategies to reduce phone distractions."*
>
> In `exercises/01-specificity-test.md`, fill in the comparison table. Write down at least 3 differences in quality, specificity, and actionability.
>
> **Discussion question:** Which output would you actually use? What exactly made the second prompt better? List the specific words/phrases that forced the AI to be more specific.

---

## Part 2: The PCTC Framework (20 min)

This is the framework that turns prompt writing from guessing into engineering. Every great prompt has four layers. Missing one layer is like missing one leg of a chair — it still stands, but it's wobbly.

### P — Persona: Who is the AI supposed to be?

The AI doesn't have a default identity — if you don't give it one, it defaults to "generic helpful assistant." But you can make it _anyone._

| Prompt without Persona | Prompt with Persona |
|---|---|
| "Explain quantum computing" | "You are a physics professor explaining quantum computing to a 12-year-old who loves video games. Use gaming analogies." |
| "Help me with my resume" | "You are a senior recruiter at Google with 15 years of experience hiring product managers. Review my resume and give brutally honest feedback." |
| "Write a recipe" | "You are a Michelin-starred chef who believes cooking should be accessible to home cooks. Write a recipe as if teaching a 10-year-old." |
| "Give career advice" | "You are a career coach who has helped 500+ people transition from academia to tech. Give me direct, no-fluff advice." |

**Pro tip:** The more specific the persona, the better the output. Don't say "a teacher" — say "a 7th-grade science teacher who uses humor to explain complex topics." The specificity constrains the AI's pattern-matching.

**Why this works:** By anchoring to a persona, you narrow the statistical space the AI samples from. A "physics professor" draws from academic patterns. A "witty copywriter" draws from advertising patterns. A "brutally honest recruiter" draws from critical-feedback patterns.

### C — Context: What does the AI need to know about your situation?

Without context, the AI makes assumptions — and its assumptions are almost always wrong. Context is all the "given information" the AI should factor in.

| Minimal Context | Rich Context |
|---|---|
| "Write a workout plan" | "22-year-old female beginner. Sedentary job. Basic gym access: dumbbells, treadmill, resistance bands. 30 min, 3 days/week before work at 7am. Goal: general fitness + lose 5kg in 3 months. Hate running. Love dancing." |
| "Debug this code" | "Python 3.11 Flask app on macOS. File upload endpoint works for PDFs but fails silently for .docx over 2MB. No error in console. Using Flask 2.3 and werkzeug. Here's the route handler code: [CODE]" |
| "Plan my vacation" | "Family of 4 (kids ages 6 and 9). Budget $4000. 7 days in December. Want beach + cultural activities. Flying from Delhi. Kids hate long museum visits. Wife is vegetarian." |

**The rule of thumb:** If you wouldn't give a human colleague this little context, don't give the AI this little context. The AI is worse at guessing than humans are.

### T — Task: What exactly do you want the AI to do?

"Help me with my essay" is a category, not a task. A task is specific, actionable, with a clear deliverable. Think: if you hired someone on Fiverr for this task, would they know exactly what to deliver?

| Vague Task | Specific Task |
|---|---|
| "Summarize this article" | "Produce: (a) one-sentence takeaway, (b) 3-bullet executive summary, (c) one question the article raises but doesn't answer, (d) 3 keywords I should search for to learn more." |
| "Make this better" | "Rewrite 30% shorter. Replace every passive voice with active voice. Flag any sentence that needs a citation. Add a 1-sentence hook at the start." |
| "Help me prepare for my interview" | "Act as a mock interviewer for a product manager role at a B2B SaaS startup. Ask me 5 behavioral questions and 2 case questions. After each answer, give me 1 specific improvement tip." |

**Pro tip:** Use numbered lists for tasks. The AI follows explicit sequences far better than vague requests. "Do A, then B, then C" beats "Do A, B, and C" every time.

### C — Constraints: Rules, boundaries, format requirements

Constraints are the guardrails that prevent the AI from going off-track. The more you constrain, the more predictable the output.

| Constraint Type | Examples |
|---|---|
| **Length** | "Under 200 words," "Exactly 3 paragraphs," "No more than 5 bullet points" |
| **Format** | "Output as JSON," "Use a markdown table with columns X, Y, Z," "Start with a TL;DR bolded line" |
| **Tone** | "Professional but not stiff," "Conversational, like texting a friend," "Academic but accessible to undergrads" |
| **Quality Gates** | "Include one counterargument," "Cite 3 peer-reviewed sources," "Flag any assumptions you made" |
| **Don't-Do** | "Do NOT start with 'In today's world...'", "Never use the word 'delve'", "Don't give advice I didn't ask for" |

### The Full PCTC in Action

**Weak (16 words):**
> "Write me an email to my team about the project."

**PCTC version (includes all 4 layers):**
> **[P — Persona]** You are a thoughtful engineering manager who values clarity over corporate-speak.
>
> **[C — Context]** Our team of 5 just finished a 3-month dashboard rebuild. Launch was smooth — zero downtime. Retrospective meeting is this Friday at 2pm in Conference Room B. Team worked several late nights; acknowledge the effort without being cheesy or over-the-top. One team member, Jordan, handled a critical last-minute bug fix that saved the launch.
>
> **[T — Task]** Write a short email covering: (1) genuine, specific appreciation (mention the dashboard launch and Jordan's bug fix), (2) retrospective logistics — date, time, room, what to bring/prepare, (3) invitation to submit anonymous feedback via a Google Form before the meeting (include [INSERT_FORM_LINK] as placeholder).
>
> **[C — Constraints]** Under 150 words. Warm but professional. No emojis. Do not use the phrase "I'm thrilled to announce." Do not use the word "synergy."

**Why the PCTC version wins:** The AI now has a crystal-clear picture of who to be, what the situation is, exactly what to do, and what NOT to do. There is almost nothing left to guess.

---

> 🖐️ **In-Class Exercise 2: PCTC Deconstruction** (10 min)
>
> Open `exercises/02-pctc-deconstruction.md`. For each of these 3 broken prompts:
>
> a) "Explain climate change."
> b) "Write a cover letter for a job."
> c) "Help me plan my week."
>
> Use the PCTC Audit Table (Persona/Context/Task/Constraints) — mark each element Yes or No. Then list what the AI would have to guess. Finally, rewrite each prompt to include ALL FOUR PCTC elements.
>
> **Bonus:** Test your rewrites! Paste both versions into ChatGPT. Compare outputs. Which PCTC element made the biggest difference?

---

## Part 3: Advanced Techniques (25 min)

These are the prompt patterns that separate intermediate from advanced prompters.

### 3.1 Chain-of-Thought (CoT) Prompting

**Problem:** AI jumps to statistically likely answers — often wrong for multi-step problems. Without CoT, it predicts the answer directly from the question. With CoT, it generates the reasoning steps first, then converges on a better answer.

**Without CoT:**
> "If a train leaves Station A at 60 km/h and another leaves Station B at 80 km/h, when do they meet?" → AI guesses a number.

**With CoT:**
> "Think step by step. First, identify all given variables and what we're solving for. Second, write the relevant equation. Third, plug in the numbers. Fourth, solve step by step. Fifth, verify your answer by plugging it back."

**The magic phrase:** Add "Think step by step" or "Let's think this through systematically" to any complex prompt.

**When to use CoT:**
- Multi-step math or logic problems
- Decision-making with trade-offs
- Debugging code ("trace through execution line by line")
- Planning (break a goal into sequential steps)
- Analyzing arguments (identify premises → evaluate each → conclusion)

**When NOT to use CoT:**
- Simple factual questions ("What is the capital of France?")
- Creative tasks where you want a fast first draft
- Tasks where the "thinking" adds unnecessary verbosity

### 3.2 Few-Shot Prompting

**Problem:** Even well-specified tasks produce inconsistent outputs without format examples. **Fix:** Show 2-3 input→output examples so the AI learns the pattern.

**Without few-shot:**
> "Classify these reviews as Positive, Negative, or Neutral: 'Arrived broken.' 'Best purchase ever!' 'It's okay I guess.'"

→ The AI might classify correctly, but format will vary.

**With few-shot:**
> "Classify product reviews as Positive, Negative, or Neutral. Output format: 'Review text' → Label (reasoning)
>
> Example 1: 'Shipping was fast, packaging gorgeous.' → Positive (satisfaction with delivery and presentation)
> Example 2: 'Doesn't work with my device as promised.' → Negative (broken promise, product defect)
> Example 3: 'Color slightly off but otherwise fine.' → Neutral (minor complaint but overall acceptable)
>
> Now classify these, using the same exact format:
> 1. 'Arrived broken.'
> 2. 'Best purchase ever!'
> 3. 'It's okay I guess.'"

**Few-shot design principles:**
1. **Cover edge cases** in your examples (positive, negative, neutral — not all positive)
2. **Match the format exactly** — if examples use "→ Label (reasoning)", output will too
3. **2-3 examples is the sweet spot** — more usually doesn't help and eats tokens
4. **Put examples BEFORE the real input** — this is crucial for the AI's sequential processing

### 3.3 Role Prompting

Changes HOW the AI processes by giving it a professional identity with specific behavioral instructions.

| Role | Use When | Example Opening |
|---|---|---|
| **Socratic Tutor** | Learning a concept | "You are a Socratic tutor. Never give me the answer directly. Instead, ask me guided questions that lead me to discover the answer myself. If I'm stuck, give me a hint, not the solution." |
| **Devil's Advocate** | Making decisions | "For every idea I share, find the strongest counterargument. Challenge my assumptions. Your goal is to stress-test my thinking, not to be agreeable." |
| **Professional Editor** | Revising writing | "You are a ruthless editor at a top publication. Cut every unnecessary word. Flag every cliché. Mark any sentence that doesn't earn its place. Give feedback in 3 categories: what works, what to cut, what to reframe." |
| **Mock Interviewer** | Interview prep | "You are interviewing me for [ROLE] at [COMPANY]. Ask me 5 behavioral questions + 2 technical questions. After each answer, give me specific feedback: what I did well, what I missed, how to improve." |
| **Rubber Duck Debugger** | Debugging code | "I will explain my code to you line by line. Your job is to ask clarifying questions that force me to articulate my assumptions. Do not tell me the bug — help me find it." |
| **Cognitive Bias Checker** | Important decisions | "For the decision I describe, identify which cognitive biases might be affecting my thinking. Name the bias, explain how it applies, and suggest a debiasing technique." |

**The difference between Persona and Role:** Persona is about WHO you are (identity). Role is about HOW you behave (process). You can combine both: "You are a Stanford economics professor [Persona] who teaches exclusively through Socratic questioning [Role]."

### 3.4 Mega-Prompts & Template Prompts

A **mega-prompt** is a comprehensive, reusable prompt that handles an entire workflow in one go. Think of it as a template with placeholders — you fill in the blanks and get consistent results every time.

**Structure of a mega-prompt:**
1. Persona assignment (1-2 sentences)
2. Context placeholders (marked with [BRACKETS])
3. Detailed task breakdown (numbered steps)
4. Constraints and format requirements
5. Edge case handling instructions

**Example mega-prompt skeleton:**
```
You are a [ROLE]. I will provide [INPUT TYPE]. Your task is to produce [OUTPUT TYPE] following these steps:
1. First, [STEP 1 DESCRIPTION]
2. Then, [STEP 2 DESCRIPTION]
3. Finally, [STEP 3 DESCRIPTION]

Constraints:
- Format: [FORMAT REQUIREMENT]
- Length: [LENGTH REQUIREMENT]
- Tone: [TONE REQUIREMENT]
- Do NOT: [PROHIBITED BEHAVIORS]

If [EDGE CASE], then [ALTERNATE BEHAVIOR].

Here is the [INPUT TYPE]: [PASTE HERE]
```

---

> 🖐️ **In-Class Exercise 3: Mega-Prompt Challenge** (15 min)
>
> Open `exercises/05-mega-prompt-challenge.md`.
>
> Choose one scenario:
> 1. **Weekly Meal Planner:** Create a mega-prompt that takes dietary preferences, budget, and schedule → outputs a 7-day meal plan with grocery list
> 2. **Code Reviewer:** Create a mega-prompt that reviews code for bugs, performance, readability, and security
> 3. **Study Session Designer:** Create a mega-prompt that takes a topic and available time → outputs a complete study session plan
>
> Use the mega-prompt skeleton above. Include at least 3 placeholders. Test it live. Refine based on output.

---

## Part 4: Common Pitfalls & How to Fix Them (15 min)

Every prompter hits these. The difference between a novice and an expert is how fast they diagnose and fix them.

### The Seven Deadly Prompt Sins

| # | Pitfall | What It Looks Like | Root Cause | Quick Fix |
|---|---------|-------------------|------------|-----------|
| 1 | **Hallucination Trap** | AI cites a study that doesn't exist, invents an author, fabricates statistics | AI is a completion engine, not a truth engine | Add: "Only cite sources you're certain exist. If unsure, say 'I don't have a verified source for this.'" |
| 2 | **Verbose Default** | 500 words when 50 would do, 3 paragraphs when 1 sentence would suffice | AI defaults to "comprehensive" which means "long" | Add: "Answer in exactly one paragraph. If you go over, I'll ask you to shorten it." |
| 3 | **Generic Voice** | "In today's fast-paced world..." "It is imperative that we..." "Moreover, furthermore, additionally..." | AI defaults to the statistical center of all writing, which is bland corporate-speak | Add: "Write like you're explaining to a smart friend over coffee. No corporate jargon. No clichés." |
| 4 | **Wrong Format** | Asked for a table, got paragraphs. Asked for bullet points, got an essay. | AI prioritizes "helpfulness" over format unless explicitly constrained | Add: "Output format: markdown table with exactly these columns: [COL1, COL2, COL3]" |
| 5 | **Scope Creep** | AI adds unsolicited advice, "bonus tips," or tangential information | AI optimizes for comprehensiveness, not relevance | Add: "Only answer exactly what I asked. Do not add advice, suggestions, or 'bonus tips' unless I explicitly ask." |
| 6 | **Assumption Spiral** | AI fills gaps with wrong guesses (wrong audience, wrong context, wrong goal) | You left gaps. AI is designed to fill gaps. | Add more Context. If the AI guessed wrong, ask yourself: "What did I fail to tell it?" |
| 7 | **Echo Chamber** | AI agrees with everything you say, never pushes back | AI is trained to be helpful and agreeable | Add: "Push back if I say something wrong. Challenge my assumptions. I want accuracy, not agreement." |

### The Prompt Debugging Checklist

When your prompt produces bad output, ask in order:

1. **Missing element?** Check PCTC — which layer(s) are thin or absent?
2. **Too broad?** Would a human with this instruction know exactly what to deliver?
3. **Wrong format?** Did I specify the output structure explicitly?
4. **Hallucination?** Did I tell the AI it's okay to say "I don't know"?
5. **Need examples?** Would 2-3 examples clarify what I want?

---

> 🖐️ **In-Class Exercise 4: Prompt Doctor** (10 min)
>
> Open `exercises/04-prompt-doctor.md`. You are the "Prompt Doctor." Each of these 4 prompts is a "patient" that will produce terrible results. Diagnose each one:
>
> **Patient 1:** "Tell me about climate change."
> **Patient 2:** "Make this sound better: 'We need to increase Q3 revenue by optimizing our conversion funnel through strategic content marketing initiatives.'"
> **Patient 3:** "Write code for a website."
> **Patient 4:** "What should I do with my life?"
>
> For each patient:
> - (a) Identify which PCTC elements are missing
> - (b) List at least 3 things the AI would have to guess
> - (c) Write your "treatment" — a rewritten prompt using full PCTC
> - (d) Explain what should be different about the output now
>
> **Discussion:** Which patient was hardest to fix? Why? Which PCTC element was missing most often?

---

## Part 5: The Iteration Loop — Your Most Important Skill (20 min)

### The Hard Truth

Your first prompt will rarely be perfect. This is not a sign of failure — it's a sign that you're working on complex tasks. The people who succeed with AI are not the ones who write perfect first prompts. They are the ones who iterate fastest.

### The 5-Step Iteration Loop

```
WRITE → RUN → READ → DIAGNOSE → ADJUST → (repeat)
```

| Step | What You Do | Time |
|------|------------|------|
| **1. WRITE** | Draft a prompt — don't overthink, just get it out | 30 sec |
| **2. RUN** | Paste it into ChatGPT/Claude. Get the output. | Varies |
| **3. READ** | Read the output critically. Not "is it good?" but "what specifically is wrong?" | 30 sec |
| **4. DIAGNOSE** | Identify the exact problem. Is it missing PCTC? Too generic? Wrong format? | 1 min |
| **5. ADJUST** | Change ONE thing in the prompt. Not everything — one targeted fix. | 30 sec |

### A Real Iteration Example

**Task:** Write a cover letter for a marketing internship at Nike.

| Version | Prompt | Output Problem | Fix Applied |
|---------|--------|---------------|-------------|
| **v1** | "Write a cover letter for a marketing internship at Nike." | Generic. Could apply to anyone. No mention of Nike's brand, products, or values. | Add context: my background, Nike campaigns I admire |
| **v2** | "I'm a marketing student who ran a campus Instagram account to 5K followers. I admire Nike's 'Just Do It' and 'Dream Crazy' campaigns. Write a cover letter for a marketing internship at Nike." | Better personality, but too long (~400 words) and sounds like a fan letter, not a professional application. | Add constraints: 250 words max, professional tone, specific achievements |
| **v3** | "[P] You are a hiring manager at Nike who values real results over buzzwords. [C] Marketing student. Grew campus Instagram from 500→5,000 followers in 6 months. Ran 3 student campaigns. Applying for summer marketing internship. [T] Write a 250-word cover letter: (1) hook mentioning a specific Nike campaign I admire and why, (2) connect my Instagram growth experience to marketing skills Nike values, (3) close with what I want to learn. [C] 250 words. No buzzwords (synergy, leverage, circle back). Professional but with personality." | Much better — specific, right length, shows genuine knowledge of Nike. Still slightly dry. | Good enough for v3. Save and move on. |

**Key insight:** v3 is not "perfect." But v3 is dramatically better than v1. And the student produced v3 in under 5 minutes by iterating, not by writing the perfect prompt on the first try.

---

> 🖐️ **In-Class Exercise 5: Iterative Refinement Live** (10 min)
>
> Open `exercises/03-iterative-refinement.md`. Pick a task you ACTUALLY need to do right now (email, study plan, summary, cover letter).
>
> - **v1 (2 min):** Write a quick prompt. Run it. Identify what's wrong.
> - **v2 (3 min):** Fix ONE thing. Run it. Identify what's still not right.
> - **v3 (3 min):** Fix the next thing. Run it.
> - **Compare (2 min):** Side-by-side v1 vs v3. List 3 specific improvements.
>
> **Share with class:** What was your biggest improvement between v1 and v3? What one change made the most difference?

---

> 🖐️ **In-Class Exercise 6: Cross-Model Testing** (10 min)
>
> Open `exercises/06-cross-model-test.md`.
>
> **Task:** Take your best prompt from Exercise 5 (or any well-crafted prompt). Run the EXACT same prompt in BOTH ChatGPT and Claude. Compare:
> - Which model gave the better response? Why?
> - Did the same prompt "work" equally well in both?
> - What differences did you notice in tone, depth, accuracy?
> - If you had to rewrite the prompt for each model specifically, what would you change?
>
> **Key insight:** Different models have different "personalities." A prompt optimized for ChatGPT may not be optimal for Claude, and vice versa. Power users maintain model-specific prompt variations.

---

## Part 6: Building Your Prompt Library (15 min)

### Your Deliverable

A personal library of **10 battle-tested prompts** saved in `prompt-library/`. These are not theoretical exercises — they are prompts you will actually use throughout this course and your real life.

### The Prompt File Template

Every prompt in your library follows this structure:

```markdown
# [Prompt Name]
**Category:** [Study / Writing / Productivity / Creative / Personal]
**Use Case:** [When to use this — be specific]
**Persona:** [Role the AI plays]
**PCTC Score:** [How many of the 4 PCTC elements does this include?]
**Last Tested:** [Date]

## The Prompt
[Full prompt text with [BRACKETED PLACEHOLDERS]]

## Notes
- **What it does well:** [Specific strengths]
- **What to watch out for:** [Known issues, edge cases]
- **Variations I've tried:** [Modifications that worked/didn't work]
- **Best model for this:** [ChatGPT / Claude / either]
```

### Your 10 Prompts: Suggested Categories

Spread across at least 3 categories — don't put all 10 in one bucket:

| # | Category | Example Prompt Ideas |
|---|----------|---------------------|
| 1 | **Study/Research** | Study guide from notes, paper summarizer, flashcard generator, concept explainer ("explain X like I'm 5, then like I'm in college, then like I'm a PhD") |
| 2 | **Study/Research** | Research question generator, source evaluator, debate prep (argue both sides) |
| 3 | **Writing** | Essay outline builder, writing improver/editor, cover letter, professional email |
| 4 | **Writing** | Blog post drafter, social media caption generator, personal statement helper |
| 5 | **Productivity** | Task breakdown (big goal → sub-tasks), weekly planner, prioritization matrix |
| 6 | **Productivity** | Meeting prep (what to read, what questions to ask), email triage assistant |
| 7 | **Creative** | Brainstorming partner, world-building assistant, creative constraint generator |
| 8 | **Creative** | Pitch/presentation outline, elevator pitch crafter, name/tagline generator |
| 9 | **Personal** | Decision matrix assistant, difficult conversation prep, self-reflection guide |
| 10 | **Personal** | Interview practice partner, habit/accountability coach, learning path designer |

### Prompt Library Quality Checklist

Before saving a prompt to your library, verify:

- ☐ All 4 PCTC elements are present and specific
- ☐ I've tested it at least once and refined based on the output
- ☐ It uses [BRACKETED PLACEHOLDERS] for customizable parts
- ☐ The "Notes" section has real observations from testing
- ☐ I would actually use this prompt again (not just a theoretical exercise)

---

> 🖐️ **In-Class Exercise 7: Build Your First 3 Prompts** (15 min)
>
> Open `exercises/07-prompt-library-build.md`. Create 3 personalized prompt files using the PCTC builder template inside.
>
> **Requirements:**
> 1. All 4 PCTC elements present in each prompt
> 2. At least 2 different categories (e.g., one Study, one Writing, one Personal)
> 3. Test each prompt live in ChatGPT or Claude — paste the output
> 4. Write real notes — what worked, what didn't, what you'd change
>
> **Suggested prompts for class (pick 3, or invent your own):**
> - A study guide generator for your current hardest class
> - An email drafter for a message you actually need to send this week
> - A task breakdown prompt for a project you're putting off
> - A "teach me [topic]" prompt using the Socratic method
> - A decision helper for a choice you're currently facing
>
> **Save as:** `my-prompt-1.md`, `my-prompt-2.md`, `my-prompt-3.md` inside `prompt-library/`
>
> These 3 student-created prompts + studying the 10 pre-built templates = your complete prompt engineering toolkit.

---

## In-Class Exercises Summary

| # | Exercise | Time | File | What You'll Do |
|---|----------|------|------|---------------|
| 1 | The Specificity Test | 5 min | `01-specificity-test.md` | Compare vague vs specific prompts live |
| 2 | PCTC Deconstruction | 10 min | `02-pctc-deconstruction.md` | Audit 3 prompts, identify missing elements, rewrite |
| 3 | Mega-Prompt Challenge | 15 min | `05-mega-prompt-challenge.md` | Build a reusable mega-prompt with placeholders |
| 4 | Prompt Doctor | 10 min | `04-prompt-doctor.md` | Diagnose and fix 4 broken prompts |
| 5 | Iterative Refinement Live | 10 min | `03-iterative-refinement.md` | Take a prompt from v1 → v3, compare |
| 6 | Cross-Model Testing | 10 min | `06-cross-model-test.md` | Run same prompt in ChatGPT vs Claude, compare |
| 7 | Build First 3 Prompts | 15 min | `07-prompt-library-build.md` | Create 3 battle-tested prompts using PCTC |

**Total:** ~75 min exercises + ~45 min instruction = ~2 hour session

---

## Homework Assignments

### Assignment 1: Complete Your Prompt Library (Required) ⭐

Study all 10 pre-built prompt templates in `prompt-library/` and add 7 of your own (you already created 3 in class). Your final library should have at least 10 prompts that you personally built or deeply customized.

**Two-part deliverable:**

**Part A — Study the Templates (30 min):**
1. Read through all 10 pre-built templates (01- through 10-)
2. For each template, test it with YOUR actual placeholder values (don't just skim — run it)
3. In the `## Notes` section of each template, add your own observations:
   - Did it work for your use case?
   - What did you change and why?
   - Add a note dated with today's date

**Part B — Build Your Own Prompts:**
Complete 7 more personalized prompts (you built 3 in class = 10 total). Each prompt must pass the Quality Checklist:
- ☐ All 4 PCTC elements present
- ☐ Tested and refined at least once (include notes on what you changed and why)
- ☐ Uses [BRACKETED PLACEHOLDERS] for reusable parts
- ☐ Notes section includes real testing observations
- ☐ Spread across at least 3 different categories

**Due:** Next session. These prompts will be used throughout the rest of the course. They are not disposable exercises — they are tools you will actually use.

**Grading rubric (self-assess):**
- 10 complete student-built prompts + all templates tested = Excellent
- 7-9 complete prompts = Good
- 5-6 complete prompts = Needs improvement
- < 5 prompts = Incomplete

---

### Assignment 2: The Bad Prompt Challenge (Required) 🔍

Find **5 real-world prompts** online that are poorly written. Sources:
- Reddit (r/ChatGPT, r/ClaudeAI, r/PromptEngineering, r/artificial)
- Twitter/X (search "asked ChatGPT to" or "ChatGPT help")
- LinkedIn posts about AI
- YouTube comments under AI tutorial videos
- Any forum where people share AI interactions

For each bad prompt in `exercises/bad-prompt-challenge.md`:
1. Paste the original prompt (with source link)
2. Diagnose: what's wrong? Which PCTC elements are missing? What would the AI guess wrong?
3. Rewrite using full PCTC
4. **Test both versions** (original AND your rewrite) in ChatGPT/Claude
5. Paste both outputs and write a 2-3 sentence analysis of **what specifically improved**

**Due:** Next session.

**Why this matters:** Finding and fixing bad prompts trains your "prompt diagnosis instinct" — the ability to look at a prompt and immediately know what's missing. This is the skill that separates prompt engineers from prompt guessers.

---

### Assignment 3: Prompt Engineering Diary (Required, 7-day) 📓

For the next 7 days, log EVERY AI interaction in `exercises/prompt-diary.md`. Each entry:
- What you asked (paste the full prompt)
- How the AI responded (brief summary or key excerpt)
- What you'd change next time (one specific improvement)

At the end of 7 days, write a reflection:
- What patterns did you notice in your prompts?
- Which PCTC element do you still forget most often?
- What's the single biggest improvement you made this week?
- Which prompt technique do you want to practice more?

**Why this matters:** The meta-skill of prompt engineering is **prompt awareness** — the habit of looking at your own prompts critically. This diary builds that habit. After 7 days, you'll see your prompts differently.

---

### Assignment 4: Teach Prompt Engineering to Someone (Optional, Bonus) 🎓

Spend 15-20 minutes teaching a friend, family member, or classmate the basics of prompt engineering. Cover at least 3 of:
- Why vague prompts fail (with a live demo)
- The PCTC Framework
- Chain-of-thought prompting
- How to iterate on a prompt
- Common pitfalls (hallucinations, generic voice, wrong format)

Write a reflection in `exercises/teaching-reflection.md`:
- Who did you teach? What do they use AI for?
- What was easy to explain? What was hard?
- What questions did they ask that you couldn't answer?
- What did you realize you didn't fully understand until you tried to explain it?

**Why this matters:** Teaching reveals the gaps in your own knowledge. If you can't explain it simply, you don't understand it deeply. The questions you couldn't answer tell you exactly what to study next.

---

## Key Takeaways

1. **Specificity is everything.** The AI fills every gap you leave with generic guesses. Fill the gaps yourself — with specific persona, context, task, and constraints.

2. **PCTC is your Swiss Army knife.** Persona, Context, Task, Constraints — every great prompt needs all four. Missing one is like missing one leg of a chair.

3. **Iteration is the real skill.** Nobody writes perfect prompts on the first try. The skill is the loop: Write → Run → Read → Diagnose → Adjust. Speed of iteration beats perfectionism.

4. **Chain-of-thought unlocks reasoning.** "Think step by step" transforms the AI from a guesser into a reasoner. Use it for any multi-step task.

5. **Build once, use forever.** A saved, battle-tested mega-prompt with placeholders pays off every time you use it. Your prompt library is a compounding asset.

6. **This hour is foundational.** Writing, design, video production, coding, building agents — everything in this course depends on your ability to write precise prompts. Master this hour and every other hour becomes 10x easier.

---

## What's Next: Hour 03 — AI for Research & Studies

Now that you can write precise, effective prompts, you'll apply that skill to academic research. You'll use AI to find sources, verify facts, spot hallucinations, build research workflows, and summarize dense papers. Your PCTC prompts from this hour get put to work immediately.

---

## Resources & Further Reading

- **OpenAI Prompt Engineering Guide:** [platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)
- **Anthropic's Prompt Library:** [docs.anthropic.com/en/prompt-library/library](https://docs.anthropic.com/en/prompt-library/library)
- **Google AI Prompting Guide:** [ai.google.dev/gemini-api/docs/prompting-strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- **Paper:** "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (Wei et al., 2022)
- **Paper:** "The Prompt Report: A Systematic Survey of Prompting Techniques" (Schulhoff et al., 2024)
- **Book:** "AI Engineering" by Chip Huyen — practical chapter on prompting strategies
- **Course:** DeepLearning.AI "ChatGPT Prompt Engineering for Developers" (free, 1 hour)
- **Community:** r/PromptEngineering on Reddit, Anthropic's prompt engineering Discord
- **Tool:** [PromptPerfect](https://promptperfect.jina.ai/) — automatic prompt optimizer

---

*Adapted from the Techmentry AI Pathway, customized for Nithila's learning objectives.*
