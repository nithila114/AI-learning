# Exercise 6: Cross-Model Testing

**Time:** 10 minutes  
**Skills:** Model comparison, prompt portability, output evaluation

---

## What You're Doing

Running the EXACT same prompt in ChatGPT and Claude to understand how different AI models respond differently to the same input. This trains your ability to write model-aware prompts.

---

## Setup

1. Open **ChatGPT** (chat.openai.com) in one tab/window
2. Open **Claude** (claude.ai) in another tab/window
3. Use your best prompt from Exercise 5 (or any well-crafted PCTC prompt you have)

---

## Step 1: Run the Same Prompt in Both Models

Paste your EXACT prompt into both ChatGPT and Claude. Do not modify anything between the two.

**Your prompt (paste it here):**

```
You are a [life coach]. I will provide [topics that I want to study/learn and my avalible timings]. Your task is to produce [a study session plan including techniques, breaks, and tesing] following these steps:

1. First, find research on the best type of study methos to use 
2. Then, Use my avaliable times and create study blocks and incorportate study tecnhniques into them
3. Finally, make sure to give a day by day study plan structure that is organized and easy to read

Context:
- Use research to choose the most effective methods
- create a timetable
- include periods where I get to test my knowledge
- make sure all of my study time is within the avaliable times
- disperse my study time throuhgout the day because I study for one long period of time, I dont retain information well
- account for dailt activities like hanging out with friends in the evening as well as meals

Constraints:
- Format: A detailed schedule with specific times
- Length: no more than 500 words
- Tone: professional and motivational
- Do NOT: use vague descrptionss - tell me exactly what I would do 
```

---

## Step 2: Compare the Outputs

Fill in this comparison table:

| Criteria | ChatGPT Output | Claude Output |
|----------|---------------|---------------|
| **Which output is BETTER overall?** Why? |not chat because it was very vague with what to study in the time period | Claude was more targeted and easier to understand |
| **Tone:** Formal vs casual, personality |formal | more personalitu|
| **Depth:** Surface-level or thorough? | surface level| thorough|
| **Accuracy:** Any factual errors? Hallucinations? | None | None |
| **Format:** Did each follow your format instructions? | Not in the way I was expecting | Not in the way I was expecting|
| **Creativity:** Which one surprised you (in a good way)? |Chat | |
| **Conciseness:** Which one respected word limits better? | | Claude|
| **Missing Elements:** What did one model include that the other missed? | | |

---

## Step 3: Model-Specific Adjustments

Based on your comparison, how would you rewrite the prompt for EACH model?

### Prompt optimized for ChatGPT:

```
You are a [life coach]. I will provide [topics that I want to study/learn and my avalible timings]. Your task is to produce [a study session plan including techniques, breaks, and tesing] following these steps:

1. First, find research on the best type of study methos to use 
2. Then, Use my avaliable times and create study blocks and incorportate study tecnhniques into them
3. Finally, make sure to give a day by day study plan structure that is organized and easy to read
4. Create a section for each day of the week 
5. The row should be labeled time of the day and the colums should be days of the weeek

Context:
- Use research to choose the most effective methods
- create a timetable using my format
- include periods where I get to test my knowledge
- make sure all of my study time is within the avaliable times
- disperse my study time throuhgout the day because I study for one long period of time, I dont retain information well
- account for dailt activities like hanging out with friends in the evening as well as meals

Constraints:
- Format: A detailed schedule with specific times, with an array of times 
- Length: no more than 500 words (this is important)
- Tone: professional and motivational
- Do NOT: use vague descrptionss - tell me exactly what I would do for each time period of the day, if it is an hour block then dont tell me what to study in that hour but exactly how I though use the time, 
```

**What did you change and why?**

(Ans) ChatGPT tends to be vauge so instead of saying be more specific, I explained how it could be more specific. I also remphasized the format and the word count. 

### Prompt optimized for Claude:

```
You are a [life coach]. I will provide [topics that I want to study/learn and my avalible timings]. Your task is to produce [a study session plan including techniques, breaks, and tesing] following these steps:

1. First, find research on the best type of study methos to use 
2. Then, Use my avaliable times and create study blocks and incorportate study tecnhniques into them
3. Finally, make sure to give a day by day study plan structure that is organized and easy to read
5. Create a section for each day of the week 
6. The row should be labeled time of the day and the colums should be days of the weeek

Context:
- Use research to choose the most effective methods
- create a timetable
- include periods where I get to test my knowledge
- make sure all of my study time is within the avaliable times
- disperse my study time throuhgout the day because I study for one long period of time, I dont retain information well
- account for dailt activities like hanging out with friends in the evening as well as meals

Constraints:
- Format: A detailed schedule with specific times
- Length: no more than 500 words
- Tone: professional and motivational
- Do NOT: use vague descrptionss - tell me exactly what I would do 
```

**What did you change and why?**

(Ans) I explained the format because that was the only thing I didnt like about the claude answe

---

## Key Observations

1. Which model performed better for YOUR specific use case? Why do you think that is?
- (Ans) Claude because it is more specific and tend to understand the prompt better even if I miss out on some details in my prompt

2. What's a "personality" difference you noticed between ChatGPT and Claude?
- (Ans) Chat is a lot more fluffier, it uses a lot more words than needed and sometimes has trouble listening to the prompt, where as claude is more concise

3. If you could only use one model for this type of prompt forever, which would you pick?

---

## Pro Tip: The Model-Specific Prompt Strategy

Advanced prompters don't write "one prompt to rule them all" — they maintain slight variations optimized for each model:

- **ChatGPT tendencies:** More creative/verbose, better at brainstorming, sometimes over-eager
- **Claude tendencies:** More precise/conservative, better at following complex instructions, less likely to hallucinate

Save your model-specific prompts in your library with a note: "Optimized for ChatGPT" or "Optimized for Claude"
