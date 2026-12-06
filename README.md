# Pauline’s Workplace Knowledge Assistant

A Microsoft Foundry knowledge assistant configured with sample company policies and published to Microsoft Teams and Microsoft 365 Copilot Chat.

This project documents my implementation of an instructor-led lab, including configuration, testing, publishing, and troubleshooting.

## Purpose

Help employees find answers to common workplace policy questions through a conversational interface.

The lab uses fictional Contoso documents covering IT security and remote work. No actual employer documents were used.

## Technologies

- Microsoft Azure
- Microsoft Foundry
- GPT-4.1-mini
- File search with uploaded policy documents
- Microsoft Entra ID
- Azure Bot Service
- Microsoft Teams
- Microsoft 365 Copilot Chat

## Configuration

| Component | Configuration |
|---|---|
| Foundry project | enterprise-agent-lab |
| Agent | enterprise-knowledge-agent |
| Model | gpt-4.1-mini |
| Knowledge files | it_security_policy.txt and remote_work_policy.txt |
| Interaction | Text |
| Interfaces tested | Foundry playground, Teams, and Copilot Chat |

Azure and Microsoft 365 were configured within the same lab organization using the same work account.

File search supplies relevant document content to the agent when answering questions. The uploaded documents were used for retrieval, not model training.

## Work Completed

- Created a Microsoft 365 lab organization and confirmed Teams access.
- Configured an Azure subscription in the same organization.
- Created the Foundry project and agent.
- Added instructions and attached the two sample policy documents.
- Tested policy questions in the Foundry playground.
- Registered the Microsoft.BotService resource provider.
- Published the agent to Teams and Microsoft 365.
- Verified responses in Teams and Microsoft 365 Copilot Chat.

## Testing and Observations

| Test | Observation |
|---|---|
| Password requirements | Playground and Teams responses matched the instructor’s expected requirements and displayed citation markers. |
| Remote work core hours | Playground and Teams responses returned Monday–Friday, 9:00 AM–3:00 PM local time. |
| Laptop encryption | Playground response identified BitLocker and displayed a policy citation. |
| Missing parental leave information | The initial playground response supplied unsupported details. After strengthening the instructions, a playground retest correctly acknowledged missing information. The Teams response later supplied policy details again; source and published-configuration review remain pending. |
| MFA methods in Copilot Chat | The agent responded and named the IT Security Policy. A clickable source citation was not visible in the captured response, so document-level verification remains pending. |

These observations demonstrate working deployment and retrieval for several questions. They do not establish that every answer is accurate or supported.

## Troubleshooting

### Subscription quota initialization

The first playground request returned:

“deployment_disabled — Instant inference quota is still being initialized for this subscription.”

A later retry succeeded without recreating the project.

### Handling missing information

The parental leave test showed why testing must include questions that the source documents cannot answer.

I strengthened the instructions to require answers supported by the uploaded documents and to prohibit invented policy details or contact information. The different playground and Teams results remain an investigation item.

## Screenshots

Project evidence will be stored in `docs/images/`, including:

- Agent configuration and uploaded documents
- Playground tests
- Bot Service provider registration
- Publishing confirmation
- Teams responses
- Copilot Chat response

Public screenshots are reviewed to remove account details, tenant identifiers, subscription IDs, and secrets.

## Current Status

The agent has been published and has responded in Teams and Microsoft 365 Copilot Chat.

Pending work:
- Review the Teams parental leave response and its cited source.
- Verify the Copilot MFA response against the uploaded policy.
- Add screenshots and configuration files to this repository.
- Complete resource cleanup and record the outcome.

## Attribution

Based on the instructor’s
[Microsoft AI Agent Deployment lab](https://github.com/SHADRACK-NAKOBA/Microsoft-AI-Agent-Deployment).

The original lab provides the deployment guide, baseline instructions, and sample policy documents. This repository records my configuration, instruction refinement, testing, and deployment evidence.

## Author

Pauline Tenku
