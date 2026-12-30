---
title: Rules, capstone and deployment
sidebar_position: 7
---

# Rules, capstone and deployment

## 13. Decision Matrices and Expression Sets

[Original lesson 13](https://omnistudio-from-scratch.netlify.app/#lesson-13)

A Decision Matrix looks up outputs from inputs. Both features need the Business
Rules Engine, which the course author's org did not have, so this part was not
run there. The course's example uses `Any` as a tier; check whether your matrix
treats that as a wildcard or as literal text.

| RequestType | CustomerTier | Priority |
| --- | --- | --- |
| Complaint | Gold | High |
| Complaint | Standard | Medium |
| Question | Any | Low |

1. Create a matrix `RequestPriority` with those inputs and output, add rows, add a
   version with a start date, and activate it.
2. In IP `ServiceRequest_Priority`, add a Decision Matrix Action mapping
   `RequestType` and `CustomerTier`, with default result `Priority` = `Medium`.
3. Return `%DecisionMatrix:Priority%`.

## 14. Capstone

[Original lesson 14](https://omnistudio-from-scratch.netlify.app/#lesson-14)

Build in this order: rules, Data Mappers, IPs, OmniScript, FlexCard, page.
Then check that:

- [ ] Submitting the form creates a Case linked to the Account.
- [ ] The comment is linked to the Case.
- [ ] Priority and Subject are what you expect.
- [ ] The card and button work for a user who is not an admin.

## 15. Deployment and debugging

[Original lesson 15](https://omnistudio-from-scratch.netlify.app/#lesson-15)

- Start with the IP debug output, then Apex debug logs.
- Turn on **Omnistudio Metadata** before deploying through the CLI or change sets.
- Deploy dependencies first, then activate in the target org.

| Topic | When |
| --- | --- |
| Remote Action (Apex) | Logic the tools can't do |
| Custom LWC | A screen element that doesn't exist |
| Cache Block, one IP per screen | Slow screens |

Deployment order: Decision Matrices and Expression Sets, Data Mappers, IPs,
OmniScripts, FlexCards, Lightning pages. Developer Edition orgs can't use change
sets, so use the Salesforce CLI.
