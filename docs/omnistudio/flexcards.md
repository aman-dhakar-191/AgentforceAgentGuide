---
title: FlexCards and pages
sidebar_position: 6
---

# FlexCards and pages

## 11. FlexCard

[Original lesson 11](https://omnistudio-from-scratch.netlify.app/#lesson-11)

The course tours a sample card built for Orders.

**Build your own:** a card with data source Integration Procedure
`ServiceRequest_GetAccount`, input `AccountId` = `{recordId}`. Set a test
`recordId`, fetch, then add fields such as `{Account.AccountName}`. Add a blank
state, and activate the card.

| Data source setting | Course sample |
| --- | --- |
| Type | Data Mapper (`FetchAccountDetailsFromOrder`) |
| Input Map | `OrderId` = `{recordId}` |
| Test parameter | An Order Id |
| Fields | `{AccountName}`, `{AccountNumber}`, `{Phone}`, `{Industry}` |

Data source types include Integration Procedure, Data Mapper, SOQL, SOSL, Apex,
REST and Streaming.

| Feature | Use |
| --- | --- |
| States | Different layouts by condition, including a blank state |
| Conditional style | For example, red when priority is High |
| Width 1–12 | Grid columns |
| Repeat options | One card per record |
| Event Listener | Refresh after a form saves |

## 12. Put it on the Account page

[Original lesson 12](https://omnistudio-from-scratch.netlify.app/#lesson-12)

1. Add an Action element that launches `ServiceRequest/New/English` with
   `ContextId` = `{recordId}`.
2. Activate the OmniScript and the card.
3. In Lightning App Builder, drag the **Flexcard** component onto the Account page
   and choose your card.
4. Save **and activate** the page.

If the component shows "Insufficient permissions", as in the course's lesson 14
screenshot, check your user's permission sets.

| Activation level | Applies to |
| --- | --- |
| Org Default | All Account pages unless overridden |
| App Default | One app |
| App, Record Type and Profile | The most specific combination |
