# Pauline’s Workplace Knowledge Assistant

A document-based AI assistant configured in Microsoft Foundry and published to Microsoft Teams and Microsoft 365 Copilot Chat.

I configured the model, agent instructions, and document retrieval; tested responses across interfaces; and investigated unsupported answers. This project builds on an instructor-provided lab using fictional company policies.

## Project Overview

Employees often need quick answers to questions about passwords, laptop security, and remote work. This assistant makes sample policy information accessible through conversational interfaces.

The project uses fictional Contoso IT security and remote work policies. No actual employer documents were used.

**Deployment status:** Published and demonstrated in Teams and Microsoft 365 Copilot Chat. Source validation and missing-information handling remain under review.

## Technologies

| Technology | Role |
|---|---|
| Microsoft Azure | Subscription and resource management |
| Microsoft Foundry | Agent configuration, model selection, and playground testing |
| GPT-4.1-mini | Response generation |
| File search | Retrieval from uploaded policy documents |
| Microsoft Entra ID | Shared organizational identity |
| Azure Bot Service | Connection between the published agent and Microsoft 365 channels |
| Microsoft Teams | Agent chat interface |
| Microsoft 365 Copilot Chat | Additional interface for accessing the agent |

## Configuration

| Component | Configuration |
|---|---|
| Foundry project | enterprise-agent-lab |
| Agent | enterprise-knowledge-agent |
| Model | gpt-4.1-mini |
| Interaction mode | Text |
| Knowledge documents | it_security_policy.txt and remote_work_policy.txt |
| Interfaces tested | Foundry playground, Teams, and Copilot Chat |

Azure and Microsoft 365 were configured within the same lab organization using the same work account.

The agent uses File search to retrieve relevant passages from the uploaded documents. These documents provide reference material during response generation; they were not used to train the model.

## Implementation

- Created a Microsoft 365 lab organization and confirmed Teams access.
- Configured an Azure subscription within the same organization.
- Created the Foundry project and agent.
- Selected GPT-4.1-mini and added the baseline agent instructions.
- Uploaded and attached the sample IT security and remote work policies.
- Tested policy questions and missing-information behavior in the playground.
- Strengthened the instructions after observing unsupported policy details.
- Registered the Microsoft.BotService resource provider.
- Published the agent and demonstrated responses in Teams and Copilot Chat.
- Documented configuration, test results, and deployment evidence.

## Testing and Results

Testing covered both questions supported by the documents and a question intentionally outside their scope.

| Test | Observed result |
|---|---|
| Password requirements | Playground and Teams responses included the expected minimum length, complexity, expiration, and password-history requirements, with citation markers. |
| Remote work hours | Playground and Teams responses returned Monday–Friday, 9:00 AM–3:00 PM in the employee’s local time zone. |
| Laptop encryption | The playground response identified BitLocker full disk encryption, IT-managed setup, and company storage of the recovery key, with a policy citation. |
| Missing parental leave information | The initial playground response supplied unsupported details. Following an instruction update, a playground retest acknowledged the missing information and recommended contacting HR. A later Teams response supplied policy details again; source and published-configuration review remain pending. |
| MFA methods in Copilot Chat | The agent returned a response and named the IT Security Policy. A clickable source citation was not visible in the captured response; comparison with the document remains pending. |

The results demonstrate successful deployment and document retrieval for several tested questions. Answer reliability requires further validation, particularly when the documents do not contain the requested information.

## Troubleshooting and Lessons Learned

### Subscription quota initialization

The first playground request returned:

> deployment_disabled — Instant inference quota is still being initialized for this subscription.

A later retry succeeded without recreating the project.

### Understanding organizational identity

Learned how Azure and Microsoft 365 use the same Microsoft Entra tenant for organizational identity, while their subscriptions and billing remain separate. Using the same work account across Azure, Foundry, and Teams helped me understand how the services connect.
  
### Instruction refinement

I added an explicit requirement to answer company-policy questions using the uploaded documents, acknowledge missing information, and avoid inventing policy details or contact information.

The tests reinforced three practical lessons:

- Test the published agent in each interface, even after a successful playground test.
- Check whether a cited source actually supports the answer.
- Include questions outside the documents’ scope when evaluating an assistant.

## Deployment Evidence

### Microsoft Teams

Password policy response from the published agent:

![Password policy answer in Teams](docs/images/11-teams-password-policy-answer.png)

### Microsoft 365 Copilot Chat

MFA policy response from the published agent:

![MFA policy response in Copilot Chat](docs/images/13-copilot-mfa-policy-answer.png)

### Foundry Playground

Password requirements returned with a document citation:

![Password answer with citation](docs/images/04-password-policy-with-citation.png)

<details>
<summary>View configuration and additional test screenshots</summary>

### Agent Configuration

![Agent configuration](<docs/images/Enterprise Agent Configuration.png.png>)

### Policy Documents

![Uploaded policy documents](docs/images/policy-files-attached.png.png)

### Remote Work and Encryption Tests

![Remote work and encryption answers](docs/images/05-remote-work-and-encryption-tests.png)

### Missing-Information Playground Retest

![Parental leave playground retest](docs/images/07-parental-leave-retest-passed.png)

### Bot Service Provider Registration

![Bot Service provider registered](docs/images/08-bot-service-provider-registered.png)

### Publishing Confirmation

![Agent published successfully](docs/images/09-agent-publish-success.png)

</details>

Additional screenshots are available in [docs/images](docs/images/).

## Current Status

**Deployment complete:** The agent is published and has responded in Microsoft Teams and Microsoft 365 Copilot Chat. Screenshots are included in this repository.

Further source validation and missing-information testing remain under review. Azure resource cleanup is pending.

## Attribution

Based on the instructor’s [Microsoft AI Agent Deployment lab](https://github.com/SHADRACK-NAKOBA/Microsoft-AI-Agent-Deployment).

The original lab provides the deployment guide, baseline instructions, and sample policy documents. This repository documents my implementation, instruction refinement, testing, troubleshooting, and deployment evidence.

## Author

Pauline Tenku
