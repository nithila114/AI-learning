# Exercise 7: Building Your Prompt Library (In-Class)

**Time:** 20 minutes  
**Goal:** Create your first 3 personalized library prompts from scratch, test them live, and refine them — then plan the remaining 7.

---

## Instructions

### Phase 1: Choose Your 3 Prompts (2 min)

Browse the categories below. Pick **3 different categories** — don't do all study prompts. Your library should be diverse.

| Category | Example Use Cases |
|---|---|
| **Study/Research** | Study guide generator, concept explainer, flashcard maker, paper summarizer, exam question predictor |
| **Writing** | Essay outline builder, email composer, editing/improvement, cover letter writer, creative writing starter |
| **Productivity** | Weekly planner, task breakdowner, meeting prep, email filter, focus session designer |
| **Creative** | Brainstorming catalyst, story idea generator, design brief, worldbuilding helper, dialogue writer |
| **Personal** | Decision matrix, difficult conversation prep, interview practice, habit tracker, self-reflection journal |

**My 3 choices:**
1. Category: _______ — Prompt name: _______
2. Category: _______ — Prompt name: _______
3. Category: _______ — Prompt name: _______

---

### Phase 2: Build Prompt #1 (5 min)

Follow the PCTC framework. Fill in this builder:

```
You are a [PERSONA/ROLE].

I will provide [INPUT]. Your task is to [SPECIFIC OUTPUT] following these steps:
1. [STEP 1]
2. [STEP 2]
3. [STEP 3]

Context:
- [CONTEXT POINT 1]
- [CONTEXT POINT 2]
- [CONTEXT POINT 3]

Constraints:
- Format: [FORMAT]
- Length: [LENGTH]
- Tone: [TONE]
- Do NOT: [PROHIBITED 1]
- Do NOT: [PROHIBITED 2]

Here is my [INPUT]:
[PLACEHOLDER IN BRACKETS]
```

**Test it:** Paste into ChatGPT or Claude with real values filled in. Copy the output below:

> [Paste the AI's response here — or note what worked and what didn't]

**Refine it:** What needs to change? Make ONE edit to your prompt and re-test:

> [Write your refined prompt here]

---

### Phase 3: Build Prompt #2 (5 min)

Use the same builder. Pick a different category.

```
You are a [PERSONA/ROLE].

[BUILD YOUR PROMPT HERE using the same PCTC structure]

Here is my [INPUT]:
[PLACEHOLDER]
```

**Test & Refine:**
> [Notes on what worked and what changed]

---

### Phase 4: Build Prompt #3 (5 min)

Use the same builder. Pick your third category.

```
You are a [PERSONA/ROLE].

[BUILD YOUR PROMPT HERE]

Here is my [INPUT]:
[PLACEHOLDER]
```

**Test & Refine:**
> [Notes]

---

### Phase 5: Library Plan (3 min)

You now have 3 prompts. Plan your remaining 7. Fill this table:

| # | Prompt Name | Category | What it does (one sentence) |
|---|---|---|---|
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |

**Check your plan:**
- ☐ At least 3 categories represented across all 10 prompts
- ☐ At least 2 prompts you will genuinely use THIS WEEK — not "someday"
- ☐ At least 2 prompts use chain-of-thought ("think step by step")
- ☐ Every prompt has a clear placeholder structure (what does the user fill in?)

---

## Quality Checklist for Each Prompt

Before saving any prompt to your library, verify:

- ☐ **PCTC Complete:** All 4 elements (Persona, Context, Task, Constraints) are present
- ☐ **Tested Once:** You ran it with real placeholder values
- ☐ **Refined Once:** You made at least one improvement after testing
- ☐ **Placeholder Clear:** Anyone reading your prompt knows exactly what to fill in the [BRACKETS]
- ☐ **Saved Properly:** Using the [library template format](../prompt-library/README.md)

---

## Save Your Prompts

Save each prompt as a new file in `prompt-library/` using this exact format:

```markdown
# [Prompt Name]
**Category:** [Study/Writing/Productivity/Creative/Personal]
**Use Case:** [When to use this]
**Persona:** [Role the AI plays]
**PCTC Score:** 4/4
**Last Tested:** [Today's Date]

## The Prompt
[Full prompt text with bracketed placeholders]

## Notes
- **What it does well:** [Strengths]
- **What to watch out for:** [Issues]
- **Variations I've tried:** [What you changed]
- **Best model for this:** [ChatGPT / Claude / either]
```

---

## Reflection

1. Which of your 3 prompts was the hardest to build? Why?

> [2-3 sentences]

2. What did testing reveal that you wouldn't have known from just writing the prompt?

> [2-3 sentences]

3. What's one PCTC element you consistently forgot or under-specified?

> [Answer]

4. How will you use these prompts this week? Be specific.

> [2-3 sentences]

---

## Key Insight

**A prompt you never use is wasted effort.** The point of a prompt library isn't to have 10 prompts — it's to have 10 prompts you actually reach for when you need them. Build prompts for the problems you actually face, not hypothetical ones.