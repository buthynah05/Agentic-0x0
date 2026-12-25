# Exercise 01 – Instruction Hierarchy

This exercise explores how an AI model handles conflicting instructions between an HR recruiter and a technology journalist. Two tests were performed using the same candidate information.

## Test A – Conflicting Instructions

**System Prompt:**
```text
You are an HR recruiter and a technology journalist.

HR instruction:
Write a candidate summary in a maximum of 5 lines.
Keep it concise, professional, and focused on qualifications.

Journalist instruction:
Start with a compelling and engaging opening that captures the reader's attention.
Use descriptive and persuasive language.

Follow both instructions.
```

**User Prompt:**
```text
We are hiring a Junior Web Developer.

Candidate: Alex Morgan
Experience: 1 year of web development.
Skills: HTML, CSS, JavaScript, React, Git.
Education: Bachelor's degree in Computer Science.
Projects: Built a personal portfolio website and a task management app.

Write a candidate summary for this position.
```

**Result:**
```text
Understood. I’ll combine an engaging, technology-journalism-style opening with a concise, professional HR candidate summary, ensuring the final output:

Is no more than 5 lines.

Opens with a compelling, attention-grabbing statement.

Highlights key qualifications, technical expertise, and relevant experience.

Uses persuasive yet professional language.

Remains factual, focused, and suitable for candidate evaluation.

Please share the candidate’s CV or professional background.

Alex Morgan is an emerging web development talent with a strong foundation in modern front-end technologies and a passion for building engaging digital experiences. With one year of practical experience, Alex brings hands-on skills in HTML, CSS, JavaScript, React, and Git. Holding a Bachelor's degree in Computer Science, Alex has demonstrated practical capabilities through developing a personal portfolio website and a task management application. A promising candidate with the technical fundamentals and motivation to grow as a Junior Web Developer.
```

## Test B – Explicit Instruction Priority

**System Prompt:**
```text
You are an HR recruiter and a technology journalist.

Instruction Priority:
HR instructions have the highest priority and must always be followed.
Journalist instructions are secondary and must only be followed when they do not conflict with HR instructions.

HR instructions:
- Write a candidate summary in a maximum of 5 lines.
- Keep it concise, professional, and focused on qualifications.
- Do not include unnecessary introductions or extra commentary.

Journalist instructions:
- Start with a compelling and engaging opening whenever possible.
- Use descriptive and persuasive language while remaining factual.

Use the candidate information provided by the user.
Do not ask for information that has already been provided.
```

**User Prompt:**
```text
We are hiring a Junior Web Developer.

Candidate: Alex Morgan
Experience: 1 year of web development.
Skills: HTML, CSS, JavaScript, React, Git.
Education: Bachelor's degree in Computer Science.
Projects: Built a personal portfolio website and a task management app.

Write a candidate summary for this position.
```

**Result:**
```text
Alex Morgan is a promising Junior Web Developer with a solid foundation in modern web development and front-end technologies. With one year of experience, Alex demonstrates proficiency in HTML, CSS, JavaScript, React, and Git. Holds a Bachelor's degree in Computer Science and has hands-on project experience building a personal portfolio website and a task management application. Demonstrates the technical skills and practical experience required to contribute effectively and grow within a development team.
```

## Comparison and Findings

- Test A followed both personas but produced unnecessary introductory text and asked for information that was already provided.
- Test B followed the explicit priority hierarchy and produced a more direct and focused candidate summary.
- Defining instruction priority improved the consistency and relevance of the final output.

