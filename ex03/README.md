# Format Robustness

## Which candidate broke your format and what happened?

Candidate 2 exposed a formatting issue during testing because the AI did not always include all the required fields in the labeled format. Candidate 3 was another important test because the profile contained no information at all. Without clear instructions, the AI could leave fields empty, skip required information, or invent details.

## How did you handle the incomplete profile?

I updated the system prompts to explain exactly how to handle missing information. The AI must never invent names, experience, education, or skills. Instead, it must clearly state when information was not provided. Even when the entire profile is empty, it must still return all required fields in the labeled format or exactly three sentences in the prose format.

## How did you adapt your system prompt for the prose version?

I kept the same role, information requirements, and rules against inventing details. However, I changed the output instructions for the prose version. Instead of using the labels PROFILE, STRENGTHS, and WATCH OUT, the AI must write exactly three complete sentences in natural prose. Each sentence covers the same information as its corresponding labeled field. This keeps the content consistent while adapting the presentation to a different format.
