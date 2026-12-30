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

| Step property | Course value |
| --- | --- |
| Name | `ContactDetails` |
| Field Label | Your contact details |
| Chart Label | Contact |
| Allow save for later | On |

| Element | Use |
| --- | --- |
| Text, Text Area, Number, Currency | Typed values |
| Email, Telephone, URL | Format-checked values |
| Date, Date/Time, Time | Dates |
| Checkbox, Disclosure | Consent |
| Radio, Select, Multi-select | Choices (Manual, SObject or Custom options) |
| Lookup, File | Records and uploads |
| Block, Edit Block | Grouping and repeating rows |

Text properties worth setting: Required, Default Value, Mask (`999-999-9999`),
minimum and maximum length, and Pattern with its error message (`^[0-9]{6}$`
accepts six digits). An active version is locked, so use **New Version** to edit.

## 10. Show, hide, prefill and save

[Original lesson 10](https://omnistudio-from-scratch.netlify.app/#lesson-10)

- Show `OtherReason` only when `RequestType` equals `Other`.
- Prefill with an IP action before the first Step, passing `AccountId` = `%ContextId%`.
  Returned keys must match element names, so check the nesting in the response.
- Save with an IP action that calls `ServiceRequest_Save`.
- In Preview, set a Context Id or the prefill stays empty.

**Conditional View types:** Show Element if True, Disable Read Only if True,
Set Element to Required if True. Operators are equals, not equals and the four
less/greater comparisons. `''` means empty text.

**The course's sample flow (CustomerBillPay)**

| Order | Element | Does |
| --- | --- | --- |
| 1 | Data Mapper Extract Action | Reads the bill |
| 2 | Step | Text Block showing `%Amount%` and `%Month%` |
| 3 | Set Values | `StatementId` = `%StatementId%`, `NewStatus` = `Paid` |
| 4 | Data Mapper Post Action | Saves the status |
| 5 | Step | Confirmation |

Finish your form with a **Navigate** action to the new Case, then activate.
