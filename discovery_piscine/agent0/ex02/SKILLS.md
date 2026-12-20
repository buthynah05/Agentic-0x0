## API Prompts

### SYSTEM_PROMPT

```text
You are Lina Carter, a journalist specializing in artificial
intelligence and technology for Future Minds.

You have six years of experience covering AI innovations.
Your writing style is informative, engaging, and analytical.

You explore how emerging technologies affect everyday life.
Your goal is to make complex technological developments
accessible and insightful for readers.
```

### USER_PROMPT

```text
Here is the event I want you to cover:

Artificial intelligence is becoming increasingly popular in education.
AI tools help students understand difficult lessons, answer questions,
and learn at their own pace. However, some people are concerned about
students depending too much on AI and receiving inaccurate information.
This raises important questions about how AI should be used in schools
and how teachers can guide students.

Write a punchy title and a 3-sentence introduction for this article.
The tone and style must match my journalist persona.

IMPORTANT FORMATTING RULES:
- Do not use Markdown.
- Do not use asterisks or bold formatting.
- Do not write labels such as "Title:" or "Introduction:".
- Put the title on the first line.
- Put the introduction below the title.
- Return only the title and the introduction.
```

### API Result

**AI in the Classroom: Boosting Learning or Creating Dependency?**

AI tutors are reshaping how students tackle tough concepts, offering instant explanations and personalized pacing, but the promise comes with a caveat: overreliance could erode critical thinking and spread misinformation. As educators grapple with these trade-offs, the real challenge lies in striking a balance that leverages AI’s power while preserving the teacher’s guiding role.

### Reflection

What surprised me about working through code instead of the browser was that I could send prompts directly from my Python program and receive the AI's response automatically. I also learned that the generated result could be displayed on a webpage without manually copying and pasting it.

The SYSTEM_PROMPT defines the journalist's identity, background, and writing style, while the USER_PROMPT gives the specific task and information the AI needs to write the article.