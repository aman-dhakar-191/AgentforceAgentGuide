---
title: Data Mappers
sidebar_position: 3
---

# Data Mappers

| Type | Use it to |
| --- | --- |
| Extract | Read and join objects, rename keys, run formulas |
| Turbo Extract | Read one object and its parent fields, quickly |
| Load | Create, update or upsert records |
| Transform | Reshape JSON without touching the database |

## 4. Extract

[Original lesson 4](https://omnistudio-from-scratch.netlify.app/#lesson-4)

**Build:** `DMExtractAccountDetails`. Input `AccountId`; return the Account, its
Contacts and its open Cases.

- An unquoted filter value (`AccountId`) is an input key or an earlier result
  (`Account:Id`). A quoted value (`'Closed'`) is fixed text.
- A step that uses another step's result must sit below it.
- Only mapped fields are returned.

## 5. Turbo Extract

[Original lesson 5](https://omnistudio-from-scratch.netlify.app/#lesson-5)

**Build:** `DMTurboOpenCases`. Return the open Cases for one `AccountId`, with
`Account.Name` from the parent. It can't rename keys, run formulas or return child lists.

## 6. Load

[Original lesson 6](https://omnistudio-from-scratch.netlify.app/#lesson-6)

**Build:** `DMLoadServiceRequest`. Create a Case, then a Case Comment linked by
`CaseComment.ParentId` = the new Case `Id`. Preview writes real records.

## 7. Transform

[Original lesson 7](https://omnistudio-from-scratch.netlify.app/#lesson-7)

**Build:** `DMTransformCustomer`. Use it to try formulas. The course reports that
`UPPER`, `LOWER` and `CONTAINS` fail as unknown functions.
