
###Format Tests

##Format A — Labeled Fields (ATS-friendly)

System Prompt:

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]

STRENGTHS: [one sentence]

WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

User Prompt:

Name: Sophie Bernard

Experience: 3 years as customer support manager

Skills: conflict resolution, CRM tools, English (fluent)

Education: Bachelor in Business Administration

Result:

PROFILE: Sophie Bernard is a customer support manager with three years of experience and a bachelor's degree in business administration.

STRENGTHS: She brings strong conflict resolution skills, proficiency in CRM tools, and fluent English.

WATCH OUT: Specific CRM platforms, team size managed, and measurable performance metrics are missing.

###Format B — Bullet List

System Prompt:

You are an HR recruiter. Always respond with a bullet list only.

No introduction, no conclusion.

Each bullet is one sentence maximum.

User Prompt:

Name: Sophie Bernard

Experience: 3 years as customer support manager

Skills: conflict resolution, CRM tools, English (fluent)

Education: Bachelor in Business Administration

Result:

Sophie Bernard has 3 years of experience as a customer support manager.

She holds a Bachelor in Business Administration.

Her key skills include conflict resolution, CRM tools, and fluent English.

Details regarding specific CRM platforms, team size, and measurable performance metrics are not provided.

###Format C — One-line Verdict

System Prompt:

You are an HR recruiter. Respond with exactly one sentence.

Start with SHORTLIST or PASS followed by your reason.

User Prompt:

Name: Sophie Bernard

Experience: 3 years as customer support manager

Skills: conflict resolution, CRM tools, English (fluent)

Education: Bachelor in Business Administration

Result:

SHORTLIST: Sophie Bernard brings three years of customer support management experience, a relevant bachelor's degree, and strong foundational skills in conflict resolution, CRM tools, and fluent English.

####Recommendation

I recommend Format A because its consistent labeled fields make candidate information easier for Applicant Tracking Systems (ATS) to identify and extract. It also helps recruiters compare candidates consistently and quickly identify missing information.

#USER_PROMPT_TEMPLATE
 uses the {candidate_profile} placeholder, which is automatically replaced with the actual candidate information from candidates.txt, while the USER_PROMPT in article.py contained a specific request for generating an article.

This makes the template reusable for multiple candidates because the same instructions can process different candidate profiles without manually rewriting the prompt each time.
