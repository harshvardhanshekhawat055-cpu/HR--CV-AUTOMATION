# HR--CV-AUTOMATION

This n8n workflow automates screening job applications submitted as PDF CVs.

What It Does

Collects a candidate's Name, Email, and PDF CV through an n8n form.

Saves the uploaded CV to Google Drive with the submission date in the filename.

Extracts text from the PDF and uses OpenAI (gpt-4o-mini) to pull out personal details, education, job history, and technical skills.

Summarizes the candidate's profile and scores their fit (1–10) with a short explanation against the target job description.

Logs all details, the summary, the score, and the AI feedback into Google Sheets.

Setup

Import the workflow JSON into n8n (Workflows → Import from File).

Add your own OpenAI, Google Drive, and Google Sheets credentials.

Select your own Drive folder and Google Sheet, then edit the Profile Wanted node to match your open role.

Double-check the Google Sheets column mappings (Name/Nome and PHONE/TELEFONO) before activating the workflow.
