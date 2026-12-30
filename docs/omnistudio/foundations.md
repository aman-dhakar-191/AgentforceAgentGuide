---
title: Foundations
sidebar_position: 2
---

# Foundations

## 1. What OmniStudio is

[Original lesson 1](https://omnistudio-from-scratch.netlify.app/#lesson-1)

A configure-first toolset for forms, cards and server logic. For a short, internal
screen with no outside systems, Screen Flow is usually enough.

## 2. JSON

[Original lesson 2](https://omnistudio-from-scratch.netlify.app/#lesson-2)

Every tool passes JSON. Paths use colons, and keys are case-sensitive.

```json
{ "Customer": { "Address": { "City": "Pune" }, "Tags": ["gold", "vip"] } }
```

The path to the city is `Customer:Address:City`. Merge fields are written
`%Path%` in IPs and OmniScripts, and `{Field}` in FlexCards.

## 3. Practice org

[Original lesson 3](https://omnistudio-from-scratch.netlify.app/#lesson-3)

1. Get an org with OmniStudio installed.
2. Assign the OmniStudio permission set license, then the **Omnistudio Admin** permission set.
3. Open Setup → Omnistudio Settings to confirm which runtime you have.
4. Prepare one Account with a few Contacts and at least two open Cases.
