## Chosen Approach

The system prompt changed the output by giving the AI fixed instructions about its role, writing style, length, and format. Instead of deciding how to structure each response independently, the AI followed the same rules and produced a concise, structured summary. This matters when processing many candidate profiles because it helps maintain consistency and makes the results easier to compare.


###Chosen Format

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]

STRENGTHS: [one sentence]

WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

I chose Format A because its consistent labeled fields make candidate summaries easier for ATS software to parse, extract, and compare.

##First Card Prompts

###SYSEM_PROMPT

You are a professional HR recruiter.
Create clear, concise, and professional candidate profile cards.

Rules:

Use only the information provided.

Never invent missing information.

Include the candidate's name and current or last role.

Include a maximum of 3 relevant skills as bullet points.

Write exactly one sentence as a recruiter verdict.

Use professional and simple English.

Follow the requested output format.

Do not add introductions or explanations.

##USER_PROMPT_TEMPLATE

Create a candidate profile card using this candidate information:

{candidate_profile}

Follow this exact format:

Name: [Candidate name]
Role: [Current or last role]

Skills:

[Skill 1]

[Skill 2]

[Skill 3]

Recruiter Verdict: [One sentence recruiter evaluation.]

#Without the System Prompt

Without the system prompt, the AI might produce inconsistent candidate cards with different formats and unnecessary details.

It might also invent missing information, include too many skills, or add information that was not provided in the candidate profile.


##Robustness Rules

Define the expected output clearly. When writing a system prompt, specify the exact format the AI must follow, including required fields, sentence limits, and whether headings or bullet points are allowed. Clear instructions help the AI produce consistent results across different inputs.

Explain how to handle missing information. Always tell the AI to use only the information provided and never invent details. If a candidate's experience, skills, or other information is missing, the AI should clearly mention that instead of guessing or leaving the required fields incomplete.

Test the prompt with different types of input. Do not test only with complete profiles. Include detailed, incomplete, and completely empty profiles. A robust system prompt should handle all of them gracefully while keeping the required output format consistent.
