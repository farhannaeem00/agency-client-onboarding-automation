# Security Policy

## Scope

AgencyFlow is a portfolio workflow-automation project. Do not use the exported workflows with real client data until you have reviewed the configuration, access controls, and privacy requirements of your own n8n, Supabase, Notion, and email environments.

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the repository maintainer through GitHub's private vulnerability reporting feature, if enabled, or by contacting the maintainer through their public GitHub profile. Avoid publishing credentials, personal data, or exploit details in public issues.

## Safe configuration

- Store SMTP, Supabase, and Notion credentials in n8n's credential manager.
- Do not commit API keys, passwords, access tokens, real client records, or private form URLs.
- Replace all example email addresses and configuration placeholders before activation.
- Use least-privilege credentials and a separate test workspace.
- Restrict access to n8n forms and execution logs; they may contain submitted client information.
- Review data retention, deletion, and consent requirements before handling personal information.

## Project status

The committed workflow exports are inactive templates. Security guidance does not imply that the workflows have undergone an independent security audit or production deployment.
