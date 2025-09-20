# Caught Ya
## Email Analysis Tool For 0365
This tool was designed to target a specific mail folder for targeted users. By scanning a user’s mailbox folder for specified keywords in email headers, body, senders, and recipients. Helps identify emails that may indicate risky content or potential data exfiltration based on keyword matches.
## Integration/Setup
- Create an Azure Function App and upload the script. Ensure you have the required imports in the requirements.txt document.
- Create an adaptive card via https://adaptivecards.io/designer/
- Create a logic app.
  - Wait for a keyword in a teams channel.
  - Initalise variables for domain_wordlist and body_subject_wordlist.
  - Pass the emails provided via the adaptive card posted to the teams channel.
  - Post the script response to a Sharepoint location.
