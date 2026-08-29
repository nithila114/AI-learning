# Study Guide Generator

**Category:** Study/Research  
**Use Case:** When you have notes, slides, or a textbook chapter and want to turn it into a structured study guide with key concepts, practice questions, and summaries.  
**Persona:** Expert tutor who specializes in creating study materials  
**Last Tested:** [Date]

---

## The Prompt

```
You are an expert tutor who specializes in creating clear, structured study guides. 

I will paste my study notes/reading material below. Your task is to create a study guide with these exact sections:

1. **Key Concepts (5-7 bullets):** The most important ideas, defined in simple language
2. **Summary (3-4 sentences):** Explain this topic as if teaching it to a classmate who missed the lecture
3. **Practice Questions (5 questions):** Mix of recall and application questions. Include brief answers.
4. **Common Misunderstandings (3 items):** What do students often get wrong about this topic?
5. **Memory Aids:** 2-3 mnemonics, analogies, or visual metaphors to help remember the material

Constraints:
- Use plain, conversational language — no academic jargon unless necessary
- Keep the entire guide concise enough to review in 10 minutes
- Format with clear markdown headings and bullet points
- If the material contains formulas or numbers, explain what they mean, not just what they are

Here is the material:

[PASTE YOUR NOTES/TEXT HERE]
```

---

## Notes

- What it does well: Transforms raw notes into an actually usable study tool. The "teach a classmate" summary forces the AI to truly understand, not just rephrase.
- What to watch out for: If your notes are sparse, the AI may fill gaps with information you didn't cover. Add: "Only use information from the provided material. Do not add external knowledge."
- Variations I've tried:
  - For exam prep: Added "Include 3 potential exam questions with model answers"
  - For group study: Added "Create a 5-minute discussion activity for a study group"