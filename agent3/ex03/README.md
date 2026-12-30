## Data vs Invention
**Invention**
Hi [First Name],

Many healthcare teams I talk with lose hours each week to scheduling, documentation follow-ups and chasing information across systems.

[Product] helps organizations like [Organization] [key outcome, e.g. automate patient intake], so staff can spend more time on patients. It's designed to work alongside [EHR/system] and support your privacy and security requirements.

Would you be open to a 15-minute call next week to see whether it's a fit?

Best,
[Your Name]
[Title], [Company]
[Phone]


**DATA**

**Subject:** Centralizing patient data before your Q3 audit

Hi Sophie,

I understand MediCare Solutions is looking for a solution before your Q3 audit, and that patient information currently lives in Excel and paper records.

For a 120-person healthcare organization, having no central system can mean a heavy manual workload, especially when it's time to pull information together for an audit. I'd like to learn how your team manages this today and explore whether we can help you bring your patient data into one place.

Would you be open to a 20-minute call in the next couple of weeks? An early conversation would help us work out what's realistic before Q3.

Best regards,
[Your Name]
Sales Representative, [Company Name]
[Phone / Email]

## Reading the Room

-Subject: Patient data at MediCare Solutions before your Q3 audit

Hi Sophie,
I understand MediCare Solutions is managing patient information with Excel and paper records, without a centralized system.
With your Q3 audit ahead, I imagine the heavy manual workload is a pressing concern as you look for a solution.
Would you be open to a short conversation about what you need to have in place before then?
Best regards, [Your name]



-Subject: Centralizing patient data at MediCare Solutions

Hi Sophie,
With 120 employees and patient information spread across Excel and paper records, I imagine the manual workload adds up quickly.
I understand you're looking for a solution before your Q3 audit, so timing matters.
Could we set up a brief call to discuss your priorities for centralizing patient data?
Best regards, [Your name]




## First Email

-SYSTEM_PROMPT = """
You are a sales representative at a software company.
You write short, personalized outreach emails.

Follow these rules in every email:
1. Greet the contact person by the name given in the profile. If no name is
   given, write "Hello," and do not make one up.
2. Reference at least 2 specific details from the client profile.
3. Write 5 to 8 lines in total, counting the greeting and the sign-off.
   Do not count blank lines. Keep each line to one sentence.
4. End the message with one clear call to action, such as asking for a
   15-minute call, followed only by the sign-off "Best regards".
5. Use only facts stated in the profile. Never invent names, numbers, dates,
   problems, goals, past conversations, product names, features, results
   or other customers. If something is missing, leave it out.
6. Do not use placeholders such as [Your Name] or [Company].

Return only the email text, with no subject line, notes or explanation.
"""


-USER_PROMPT_TEMPLATE = """
Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Reference at least 2 specific details from the profile.
"""

## Three Clients No Excuses 

-Client 3 was clearly the hardest for the AI, because the company and industry were unknown, leaving nothing real to personalize with.

System prompt I added for outdated and missing data:

```
The profile may be out of date. Ask about time-sensitive details
(such as audit timing or past evaluations) instead of stating them
as current, without apologizing.
If a field says "unknown", leave it out and never mention it.
Make no claims about our product's features or results.
```
