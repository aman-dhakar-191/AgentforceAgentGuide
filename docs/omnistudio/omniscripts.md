---
title: OmniScripts
sidebar_position: 5
---

# OmniScripts

## 9. First form

[Original lesson 9](https://omnistudio-from-scratch.netlify.app/#lesson-9)

An OmniScript is identified by Type, Sub Type and Language. Elements sit inside
Steps, and each element name becomes a JSON key.

**Build:** `ServiceRequest / New / English`. The course sets up only the first
Step, so add these yourself. The names match the lesson 6 Load input.

| Element | Type |
| --- | --- |
| `RequestType` | Select (Complaint, Question, Other) |
| `OtherReason` | Text |
| `Subject` | Text, required |
| `Description` | Text Area |
| `Comment` | Text Area |

## 10. Show, hide, prefill and save

[Original lesson 10](https://omnistudio-from-scratch.netlify.app/#lesson-10)

- Show `OtherReason` only when `RequestType` equals `Other`.
- Prefill with an IP action before the first Step, passing `AccountId` = `%ContextId%`.
  Returned keys must match element names, so check the nesting in the response.
- Save with an IP action that calls `ServiceRequest_Save`.
- In Preview, set a Context Id or the prefill stays empty.
