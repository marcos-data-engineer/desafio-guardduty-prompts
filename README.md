# DIO Creative Challenge: From Alert to Response — Structured Prompt for Amazon GuardDuty Investigation

## Investigation Goal
This project demonstrates a structured prompt engineering approach to investigate an **Amazon GuardDuty** security finding (**Policy:IAMUser/RootCredentialUsage**) in a production AWS account. The prompt guides an AI assistant to separate confirmed facts from hypotheses, map exact AWS log sources, distinguish reversible from irreversible containment actions, and avoid fabricating environment details.

## Scenario & Controls Summary
- **Finding Type:** `Policy:IAMUser/RootCredentialUsage` (Severity: `8.0 — High`)
- **Target Resource:** Root user credential of a production AWS account hosting a data pipeline and customer S3 buckets
- **Target Audience:** Platform Engineer responsible for the AWS account (strong in IaC and data pipelines, without daily incident-response routine)
- **Confirmed Controls:** Root MFA enabled, multi-region AWS CloudTrail logging to a central security S3 bucket, AWS Config monitoring IAM changes, routine access via AWS IAM Identity Center (SSO) over corporate VPN
- **Decision Objective:** Determine whether to trigger immediate account containment or validate a potential unannounced break-glass emergency first

## Repository Structure
```
desafio-guardduty-prompts/
├── README.md                        # This file
└── desafio_guardduty_prompts.md     # Complete documented prompt (Steps 1–3 + Final Prompt)
```

## How to Use
1. Open [desafio_guardduty_prompts.md](./desafio_guardduty_prompts.md) to view the complete prompt.
2. Copy the **Prompt Final Consolidado** code block.
3. Paste it into your preferred AI assistant and replace the finding/environment fields with your real Amazon GuardDuty alert details.
4. Validate every hypothesis against the named AWS services (CloudTrail Event History, IAM Credential Report, AWS Config) before taking containment actions.
