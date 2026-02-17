📄 Privacy Notice: n8n Automation & Google Integration
1. Introduction
This notice explains how we handle your data when you interact with our automation workflows powered by n8n. When you authorize our application via Google OAuth, we gain specific, limited access to your Google Drive to perform automated tasks on your behalf (such as moving, renaming, or organizing files).

2. Data We Access (Scopes)
We only request the minimum permissions necessary to run our workflows. These typically include:

Google Drive Access: To identify and move specific files as defined by the workflow logic.

Metadata: We may process file names, sizes, and timestamps to trigger automation rules.

Note: We do not read the content of your private files unless the specific automation (e.g., data extraction) requires it to function.

3. How Your Data is Used
Your data is used strictly for the following purposes:

Task Automation: Executing the "Move File" or "File Organization" steps you have configured.

Error Logging: Temporary storage of execution logs to troubleshoot issues like "Access Token" failures.

4. Data Storage & Security
Self-Hosted Environment: Our n8n instance is self-hosted on [Your Server/Cloud Provider]. This means your OAuth tokens and data do not pass through n8n’s corporate servers; they stay within our controlled environment.

Encryption: All credentials (Client Secrets and Refresh Tokens) are encrypted at rest using industry-standard AES-256 encryption.
