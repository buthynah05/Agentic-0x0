# Exercise 01 – Format as a Constraint

## Format Tests

### Test A – Labeled Fields

**System Prompt:**

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

**Result:**

PROFILE: Sophie Bernard is a customer support professional with 3 years of experience managing customer support operations and a Bachelor's degree in Business Administration.

STRENGTHS: Strong conflict resolution skills, CRM proficiency, fluent English communication, and practical customer support management experience.

WATCH OUT: Specific achievements, team size managed, and measurable customer satisfaction results are not provided.

### Test B – Bullet List

**System Prompt:**

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

**Result:**

- PROFILE: Sophie Bernard is an experienced customer support manager with 3 years of professional experience and a Bachelor's degree in Business Administration.
- STRENGTHS: Demonstrates strong conflict resolution skills, CRM proficiency, and fluent English communication.
- WATCH OUT: Specific management achievements, team leadership experience, and measurable customer satisfaction results are not provided.

### Test C – One-line Verdict

**System Prompt:**

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**

SHORTLIST: Sophie Bernard is a qualified customer support manager with 3 years of experience, strong conflict resolution skills, CRM proficiency, fluent English, and a Bachelor's degree in Business Administration.

## Recommendation

I recommend Format A (Labeled Fields) because it provides clearly named and consistent fields that ATS software can extract reliably.

It also separates the candidate's profile, strengths, and missing information, making comparisons between candidates easier.