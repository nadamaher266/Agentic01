## Chosen Approach

The system prompt changed the output by giving the AI fixed instructions about its role, writing style, length, and format. Instead of deciding how to structure each response independently, the AI followed the same rules and produced a concise, structured summary. This matters when processing many candidate profiles because it helps maintain consistency and makes the results easier to compare.


###Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose Format A because its consistent labeled fields make candidate summaries easier for ATS software to parse, extract, and compare.
