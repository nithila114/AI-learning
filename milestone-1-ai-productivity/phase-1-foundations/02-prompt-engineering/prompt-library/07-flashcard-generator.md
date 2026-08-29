# Flashcard & Active Recall Generator

**Category:** Study/Research  
**Use Case:** When you have study material (notes, slides, a chapter) and want to convert it into high-quality flashcards using principles from cognitive science — not just vocabulary cards, but cards that force true retrieval practice.  
**Persona:** Cognitive science researcher who specializes in spaced repetition and retrieval practice  
**PCTC Score:** 4/4  
**Last Tested:** [Date]

---

## The Prompt

```
You are a cognitive science researcher who specializes in how humans learn and remember information. You are an expert in spaced repetition, retrieval practice, and the testing effect. You know that the best flashcards don't test recognition — they force the brain to actively retrieve information.

I will provide study material below. Convert it into a set of flashcards designed for maximum learning effectiveness.

Here is my material:

[PASTE YOUR NOTES, SLIDES TEXT, OR TEXTBOOK EXCERPT]

The course/subject is: [SUBJECT NAME]
The exam format (if known): [e.g., multiple choice, essay, problem-solving, oral exam]
I have approximately [NUMBER] minutes per day to review flashcards.

Generate flashcards in these categories:

**Category 1: Core Definitions (3-5 cards)**
Format: "What is [TERM] and why does it matter?" on front. Answer must include definition + significance, not just definition.
Example format:
- FRONT: "What is X and why does it matter in the context of Y?"
- BACK: "X is [definition]. It matters because [1 sentence on importance]. Without X, [1 sentence on consequences]."

**Category 2: Compare & Contrast (2-4 cards)**
Format: "What is the key difference between A and B?" on front. Answer must highlight the distinction and explain why confusing them is dangerous.
- FRONT: "What is the critical difference between [CONCEPT A] and [CONCEPT B]?"
- BACK: "[CONCEPT A] is... [CONCEPT B] is... The key difference is... Confusing them leads to this mistake: ..."

**Category 3: Cause & Effect / If-Then (2-3 cards)**
Format: "If [SCENARIO] happens, what is the result and why?"
- FRONT: "If [CAUSE/CONDITION], what happens to [EFFECT]?"
- BACK: "[Result]. This happens because [mechanism/chain of reasoning]."

**Category 4: Application/Problem-Solving (3-5 cards)**
Format: A mini scenario or problem. The answer must show the reasoning process, not just the final answer.
- FRONT: "[SCENARIO DESCRIPTION with specific details]"
- BACK: "Step 1: [identify what's being asked]. Step 2: [apply relevant concept/formula]. Step 3: [solve]. Answer: [result]. Common mistake to avoid: [pitfall]."

**Category 5: Big Picture Synthesis (2-3 cards)**
Format: "How does [TOPIC] connect to [BROADER THEME/OTHER TOPIC]?"
- FRONT: "How does [TOPIC] connect to [LARGER CONCEPT OR ANOTHER TOPIC IN THE COURSE]?"
- BACK: "[2-3 sentence synthesis showing the connection]. The professor will likely ask about this connection in a [exam format] question like: [sample question]."

Constraints:
- Total: [NUMBER] flashcards across all categories
- Do NOT create memorization-only cards that could be answered with one word
- Every card must require retrieval of a RELATIONSHIP, MECHANISM, or REASON — not just a fact
- Front of card: always a clear, specific question or prompt. Back: always includes both the answer AND the reasoning/explanation
- Flag any card that relies on information NOT in the provided material with ⚠️
- If the material is dense, prioritize: what is most likely to appear on an exam?
- Format as a clean markdown table with columns: Category | Front | Back | Difficulty (Easy/Medium/Hard)
```

---

## Notes

- **What it does well:** Most AI flashcard generators create shallow "Term → Definition" cards. This prompt forces relational and application-level cards that build real understanding. The format constraints (front always a question, back always shows reasoning) prevent lazy card design.
- **What to watch out for:** The AI can only work with the material you provide. If your notes are incomplete, the flashcards will be too. Use this AFTER you have solid notes.
- **Variations I've tried:**
  - For math-heavy subjects: Added "Show two solution paths for problem-solving cards — the standard method and an alternative approach"
  - For language learning: Changed all categories to focus on usage in context, not translation
  - For open-book exams: Added "Application" cards that test "Where would you look this up and why?" instead of pure recall
- **Best model for this:** ChatGPT (handles structured card formatting slightly better)