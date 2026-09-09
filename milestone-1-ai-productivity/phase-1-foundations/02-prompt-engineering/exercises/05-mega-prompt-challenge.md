# Exercise 5: Mega-Prompt Challenge

**Time:** 15 minutes  
**Skills:** Prompt structure, placeholder design, PCTC integration, reusability

---

## What You're Building

A **mega-prompt** is a comprehensive, reusable prompt template that handles an entire workflow in one go. Think of it like a function in programming — you define it once with parameters, then call it with different inputs to get consistent results.

---

## Choose Your Scenario

Pick ONE of the three scenarios below:

### Scenario A: Weekly Meal Planner

Build a mega-prompt that takes dietary preferences, budget, and schedule → outputs a complete 7-day meal plan with grocery list and prep tips.

**Required placeholders:** `[DIETARY_PREFERENCES]`, `[WEEKLY_BUDGET]`, `[COOKING_TIME_PER_DAY]`, `[NUMBER_OF_PEOPLE]`

### Scenario B: Code Reviewer

Build a mega-prompt that takes a code snippet → outputs a structured code review covering bugs, performance, readability, and security.

**Required placeholders:** `[PROGRAMMING_LANGUAGE]`, `[CODE_SNIPPET]`, `[PROJECT_CONTEXT]`

### Scenario C: Study Session Designer

Build a mega-prompt that takes a topic and available time → outputs a complete, research-backed study session plan including techniques, breaks, and self-testing.

**Required placeholders:** `[TOPIC]`, `[AVAILABLE_TIME]`, `[CURRENT_KNOWLEDGE_LEVEL]`, `[LEARNING_STYLE_PREFERENCE]`

---

## Your Mega-Prompt Structure

Use this skeleton (fill in all `[...]` parts):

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

## Quality Checklist

Before you finish, verify your mega-prompt:

- ☐ Includes all 4 PCTC elements (Persona, Context, Task, Constraints)
- ☐ Has at least 3 placeholder variables in [BRACKETS]
- ☐ Includes numbered, sequential steps for the task
- ☐ Specifies output format explicitly (markdown table, JSON, bullet list, etc.)
- ☐ Has at least 2 "Do NOT" constraints
- ☐ Handles at least one edge case ("If [X], then [Y]")
- ☐ I've tested it live and refined based on the output

---

## Test & Refine

1. **Test v1:** Fill in your placeholders with real values and run the prompt in ChatGPT or Claude
2. **Diagnose:** What worked? What didn't? Where did the AI go wrong?
3. **Refine:** Update your mega-prompt based on the test output
4. **Test v2:** Run the refined version with different placeholder values

---

## Reflection

After testing, answer:

1. What was the hardest part of building a reusable mega-prompt?
- (Ans) The hardest part was helping the AI go through the thought process. Some prompts (like the one I did) are simple, so it is hard guiding the AI through a process that seems so simple.

2. What did you learn from testing with different placeholder values?
- (Ans) Placeholders are helpful when creating a template that you can use again. Depending on the prompt placeholders can be either specific, vague, or have multiple options

3. How would you improve this mega-prompt after using it 10 times?
- (Ans) I would ask it to make each day more detailed, it gives a rough schedule with vague details instead of explanining what I should do at each time and why

4. What other workflows in your life would benefit from a mega-prompt?
- (Ans) drafting an email

---

## Save Your Mega-Prompt

Save your final version in `prompt-library/` using the standard template:

```markdown
# [Prompt Name]
**Category:** [Study / Writing / Productivity / Creative / Personal]
**Use Case:** [When to use this]
**Persona:** [Role the AI plays]
**PCTC Score:** 4/4
**Last Tested:** [Date]

## The Prompt
[Full mega-prompt with placeholders]

## Notes
- **What it does well:** [Strengths]
- **What to watch out for:** [Issues]
- **Variations I've tried:** [What you changed]
- **Best model for this:** [ChatGPT / Claude / either]
```
