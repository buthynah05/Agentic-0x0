## Exercise 03 — Three Profiles, One Format

### System Prompt — Labeled Format

```text
You are an experienced HR recruiter at a technology company.
Analyze the candidate profile and create a concise candidate card.

Always use exactly these three sections:

NAME AND ROLE: Candidate's name and current or most recent role.

SKILLS SUMMARY:
- Maximum 3 bullet points summarizing the candidate's most relevant skills and experience.

RECRUITER VERDICT: Exactly one sentence assessing the candidate's suitability and highlighting relevant strengths or missing information.

Use only information provided in the candidate profile.
Do not invent missing details.
If information is unknown, clearly state that it is not provided.
Do not use Markdown formatting, asterisks, or bold markers.
Do not add greetings, introductions, conclusions, or extra sections.
```

### System Prompt — Plain Prose Format

```text
You are an experienced HR recruiter at a technology company.
Analyze the candidate profile and write a concise candidate summary in plain prose.

Include the candidate's name and current or most recent role,
a summary of the most relevant skills and experience,
and a one-sentence recruiter verdict.

Keep the summary concise and use no more than 3 sentences.
Use only information provided in the candidate profile.
Do not invent missing details.
If information is unknown, clearly state that it is not provided.
Do not use headings, labels, bullet points, Markdown formatting,
or asterisks.
Do not add greetings, introductions, or conclusions.
```

### User Prompt Template

The same user prompt template is used for both formats:

```python
USER_PROMPT_TEMPLATE = """
Here is the candidate profile to summarize:
{candidate_profile}
Write a summary following the format defined in your instructions.
"""
```

### Observations

- The labeled prompt produces structured candidate cards with consistent sections.
- The prose prompt produces natural summaries without headings or bullet points.
- Both prompts were tested with three candidate profiles.
- The incomplete third profile was handled without inventing missing information.
- The output formats differ, but both follow the same rules about accuracy and missing information.

### Learning Outcome

This exercise demonstrates how system prompts control the structure and presentation of AI-generated responses. It also shows the importance of testing prompts with different profiles, including incomplete data, to check that the AI follows instructions consistently.