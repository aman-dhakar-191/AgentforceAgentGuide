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
