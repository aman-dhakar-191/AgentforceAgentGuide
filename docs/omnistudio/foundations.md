---
title: Foundations
sidebar_position: 2
---

# Foundations

## 1. What OmniStudio is

[Original lesson 1](https://omnistudio-from-scratch.netlify.app/#lesson-1)

A configure-first toolset for forms, cards and server logic. For a short, internal
screen with no outside systems, Screen Flow is usually enough.

| Tool | User sees it? | Covered in |
| --- | --- | --- |
| Data Mapper | No | Lessons 4–7 |
| Integration Procedure | No, runs on the server | Lesson 8 |
| OmniScript | Yes | Lessons 9–10 |
| FlexCard | Yes | Lessons 11–12 |
| Decision Matrix / Expression Set | No | Lesson 13 |

**Try:** preview any sample OmniScript and find `type`, `subType` and `userName` in the Data JSON panel.

## 2. JSON

[Original lesson 2](https://omnistudio-from-scratch.netlify.app/#lesson-2)

Every tool passes JSON. Paths use colons, and keys are case-sensitive.

```json
{ "Customer": { "Address": { "City": "Pune" }, "Tags": ["gold", "vip"] } }
```

The path to the city is `Customer:Address:City`. Merge fields are written
`%Path%` in IPs and OmniScripts, and `{Field}` in FlexCards.

| Type | Example | Watch out for |
| --- | --- | --- |
| String | `"Energy"` | Straight double quotes only |
| Number | `120.5` | No quotes |
| Boolean | `true` | `"true"` is text |
| Null | `null` | Means no value |
| Object | `{"City": "Pune"}` | Keys are quoted |
| Array | `["gold", "vip"]` | No trailing comma |

| Merge syntax | Used in |
| --- | --- |
| `%AccountId%` | IPs and OmniScripts |
| `%Step:Field%` | A field inside an OmniScript step |
| `%Contacts\|1:Name%` | First item of a list |
| `{recordId}` | FlexCards |

## 3. Practice org

[Original lesson 3](https://omnistudio-from-scratch.netlify.app/#lesson-3)

1. Get an org with OmniStudio installed.
2. Assign the OmniStudio permission set license, then the **Omnistudio Admin** permission set.
3. Open Setup → Omnistudio Settings to confirm which runtime you have.
4. Prepare one Account with a few Contacts and at least two open Cases.

| Omnistudio Settings toggle | Course org | Meaning |
| --- | --- | --- |
| Omnistudio Metadata | On | Allows deployment; can't be turned off again |
| Clean Metadata Deployment | Off | SFDX and package deployment mode |
| Enhanced Runtime Performance | Off | Bypasses Apex; test in a sandbox first |
| Data Mapper Versioning | Off | Versions of Data Mappers; can't be turned off again |

End users who only run forms and cards get **Omnistudio User** instead of Admin.
