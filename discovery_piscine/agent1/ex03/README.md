## Exercise 03 — Three Profiles, One Format

In this exercise, the candidate review system was tested using three different candidate profiles and two different system prompts.

The goal was to compare two output formats:

- **Labeled Format:** Organizes the candidate information into three sections:
  - NAME AND ROLE
  - SKILLS SUMMARY
  - RECRUITER VERDICT

- **Plain Prose Format:** Presents the same information in a concise paragraph without headings, labels, or bullet points.

### Implementation

The program reads all three candidate profiles from `candidates.txt` and sends each profile to the AI twice:

1. Once using `SYSTEM_PROMPT_LABELED`.
2. Once using `SYSTEM_PROMPT_PROSE`.

The `USER_PROMPT_TEMPLATE` is shared by both prompts and inserts the candidate profile using the `{candidate_profile}` placeholder.

This results in six API calls in total.

### Output

The generated `index.html` displays both formats side by side for all three candidates.

The results demonstrate that:

- Both prompts can summarize complete candidate profiles.
- The labeled format makes information easier to scan.
- The prose format provides a more natural paragraph-style summary.
- The system handles incomplete profiles by stating that information is not provided instead of inventing details.

### Conclusion

This exercise demonstrates how different system prompts can produce different output formats from the same candidate data while following the same information constraints.