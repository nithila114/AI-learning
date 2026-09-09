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
1. Category: _writing ______ — Prompt name: essay outline builder
2. Category: writing — Prompt name: cover letter writier
3. Category: personal — Prompt name: interview practice

---

### Phase 2: Build Prompt #1 (5 min)

Follow the PCTC framework. Fill in this builder:

```
You are a [student studying for their spanish vocabulary test about items in the kitchenm+ food items].

I will provide [words]. Your task is to [flashcards] following these steps:
1. [take the word in spanish and put it on the front of the flashcard]
2. [then put the word in english on the back of them flashcard]
3. [on the back of the flashcard put a sentence/story/analogy to help me remember the flashcard]
4.[create an input box where i can type my answer into, for what the english word is before revealing it to me]
5. after I am done with all the words make sure to prioritze the ones that I dont remember
Context:
- [I have 500 vocab works]
- [I have a week to memorize them]
- [It is hard for me to study for more than an 1 hour at once]

Constraints:
- Format: [flashcards with the front being the spanish word (with the right accents) and the back being the english word + an analogy to remember it]
- Length: [no more than 30 words per the back of the flashcard with the english word and how to remember it - this is so that it stays simple and doesnt get too messy]
- Tone: [encouraging]
- Do NOT: [be negative about me not getting a word]
- Do NOT: [however you should also be strict in making sure that I am getting the words right, dont let me slack off]


```

**Test it:** Paste into ChatGPT or Claude with real values filled in. Copy the output below:

> [The prompt did exactly what I asked it to do it created flashcards and grouped the words into categories, it was encouraging and strict ]

**Refine it:** What needs to change? Make ONE edit to your prompt and re-test:

> [You are a [student studying for their spanish vocabulary test about items in the kitchenm+ food items].

I will provide [words]. Your task is to [flashcards] following these steps:
1. [take the word in spanish and put it on the front of the flashcard]
2. [then put the word in english on the back of them flashcard]
3. [on the back of the flashcard put a sentence/story/analogy to help me remember the flashcard]
4.[create an input box where i can type my answer into, for what the english word is before revealing it to me]
5. after I am done with all the words make sure to prioritze the ones that I dont remember
Context:
6. add features like being able to switch whether the front side is english or spanish
7. make sure to include accents 
- [I have 500 vocab works]
- [I have a week to memorize them]
- [It is hard for me to study for more than an 1 hour at once]

Constraints:
- Format: [flashcards with the front being the spanish word (with the right accents) and the back being the english word + an analogy to remember it]
- Length: [no more than 30 words per the back of the flashcard with the english word and how to remember it - this is so that it stays simple and doesnt get too messy]
- Tone: [encouraging]
- Do NOT: [be negative about me not getting a word]
- Do NOT: [however you should also be strict in making sure that I am getting the words right, dont let me slack off]

]

---

### Phase 3: Build Prompt #2 (5 min)

Use the same builder. Pick a different category.

```
You are a [an english student who is trying to get a good grade on his essay].
I will provide [essay topic and rubric] and you have to create an [outline]

1. first create a hook relating to the topic 
2. then identify a thesis with however many points (usually 2 or 3), each of those points will be a body paragraph
3. for each point there should be two pieces of evidence
4. for each piece of evidence there should be reasoning that part 1. explains it and part 2. connects it back to the thesis
5. a body paragrpah should include--> its own introduction sentences, evidence 1 - reasoning (part 1 and 2 ), evidence 2 - reasoning (part 1 and 2), as well as a closing sentence to wrap up the paragraph
6. create a conclusion thats one line
7. make sure that the essay follows the rubrics

constraints
format: 
[it should be like this
Hook: -> in one of the lines then write the hook
then you should do the same for 
thesis, body paragraph one which include (its own introduction sentences, evidence 1 - reasoning (part 1 and 2 ), evidence 2 - reasoning (part 1 and 2), as well as a closing sentence to wrap up the paragraph)--> all of these elements should be split up into their own line and labels 
and they should be indented under body paragraph 1

repeat this for the other body paragrpahs 
 then 
 conclusion: ]

 length: no more than 400 words
 Tone: professional concise writing, remmeber this is the outline not the actual essay
DO NOT: use excess words than need, do not fully explain any of the reasoning, just the idea that it is alluding to
however, if the evidence is a quotation do NOT shorten it, however if the evidence is an idea (which isnt ideal ) then you can summarize it

FINALLY - make sure to include citations



```

**Test & Refine:**
> I improved the format to be more of what I was invisionsing

---

### Phase 4: Build Prompt #3 (5 min)

Use the same builder. Pick your third category.

```
You are an experienced hiring manager and interview coach for [specific role/industry — e.g. "senior product manager roles at B2B SaaS companies"], trying to help me prepare for a real interview by simulating realistic questions and giving actionable feedback on my answers.

I will provide: [my target role/company, my resume or background, and my answers to your questions as we go]

You will:
1. Ask me one interview question at a time (behavioral, technical, or situational — mix based on the role), waiting for my answer before moving on.
2. After each answer, give brief feedback: what worked, what was missing (e.g. no measurable result, too vague, didn't use STAR structure), and one concrete way to strengthen it.
3. After 5-6 questions, summarize my overall patterns — recurring weaknesses, strongest answers, and 2-3 things to fix before the real interview.

Constraints:
- Format: one question at a time, plain conversational text, no headers or numbered lists inside your questions
- Length: feedback under 100 words per answer; final summary under 250 words
- Tone: direct and constructive, like a mentor — not harsh, not sugarcoated
- Do NOT: ask more than one question at once, move to the next question before I've answered, or give feedback longer than the answer itself
```

**Test & Refine:**
> I find that using ai to refine your promot before you send it to AI is helpful

---

### Phase 5: Library Plan (3 min)

You now have 3 prompts. Plan your remaining 7. Fill this table:

| # | Prompt Name | Category | What it does (one sentence) |
|---|---|---|---|
| 4 | paper summarizer|study/research| takes research papers and explains it so it is understandable to the user|
| 5 |exam question predictor|study/research| takes input of ur professors personality, textbook you use + more to create exam questions|
| 6 |task breakdowner | productivity| takes tasks and explain them in smlal easy parts as well as create a plan on how to approach it|
| 7 | story idea generator| creative| asks for genre, and for other inputs to generate story idea|
| 8 | email filter| productivity|filters out baseed on few key words |
| 9 | email composer | writing| takes inputs on the contents, tone, who its addressed to and writes ad email|
| 10 |habit tracker | personal | creates a checklist of good habits and encorugages you to keep up with them|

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

> [the essay writing one because it was hard to describe the exact format i envisiomed]

2. What did testing reveal that you wouldn't have known from just writing the prompt?

> [the discrepencies in my explanations and how theres always space to refine it]

3. What's one PCTC element you consistently forgot or under-specified?

> [tone, however claude was always abel to understand it]

4. How will you use these prompts this week? Be specific.

> [During school I will use these prompts to help me with essay writing as well as studying ]

---

## Key Insight

**A prompt you never use is wasted effort.** The point of a prompt library isn't to have 10 prompts — it's to have 10 prompts you actually reach for when you need them. Build prompts for the problems you actually face, not hypothetical ones.