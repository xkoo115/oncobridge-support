# OncoBridge privacy policy

Last updated December 12, 2026.

OncoBridge supports research coordination using de-identified clinical traits. Use nonproduction Jira issues for testing. Keep patient names, phone numbers, private email addresses, dates of birth, record numbers and similar identifiers out of Jira fields used by OncoBridge and out of Rovo conversations.

## Data used by the app

- The Jira issue panel and its Rovo action read the issue summary and description as the invoking user. The app extracts only the documented structured clinical fields. The case directory searches only issues with the OncoBridge label in a project selected by the user and visible to that user. It returns parsed traits and workflow status. The app does not write to Jira issues. The discussion link opens Jira under its own project and issue permissions.
- The trial lookup sends cancer condition, biomarker and city or country to ClinicalTrials.gov. Age, disease stage, therapy history, ECOG, case IDs and Jira issue identifiers stay out of that lookup. The PubMed action sends the research query to NCBI. Common identifier patterns are blocked, but the checks cannot establish that every input has been de-identified.
- Forge KVS stores snapshots of public registry and literature records. Snapshots may contain professional contact details published by study teams and the names of publication authors. A snapshot remains available until the next successful refresh. Case records and workflow status remain in Jira. The app does not store Jira account IDs, case profiles or user-entered search terms in KVS.
- Rovo runs in Atlassian. Atlassian's privacy and product terms apply to its conversations and to Jira, Forge, Confluence, and the Atlassian-hosted MCP endpoint. MCP offers public-source actions only and uses Atlassian authentication. [Atlassian privacy policy](https://www.atlassian.com/legal/privacy-policy)
- An inquiry draft and its optional de-identified question are held in the browser. The user can copy the draft or open it in Rovo for translation review. That action passes the displayed draft to Atlassian. OncoBridge does not deliver email or contact study staff.
- The browser remembers the selected display language locally. OncoBridge does not use third-party analytics or advertising.

Site administrators can remove the app in Atlassian Administration. Use the support link on the Forge installation page for questions about the app or this policy. Keep case details and personal information out of public support requests.
