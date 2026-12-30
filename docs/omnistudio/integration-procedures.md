---
title: Integration Procedures
sidebar_position: 4
---

# Integration Procedures

## 8. First Integration Procedure

[Original lesson 8](https://omnistudio-from-scratch.netlify.app/#lesson-8)

**Build:** `ServiceRequest_GetAccount`.

1. Data Mapper Extract Action `GetAccountDetails`, input `AccountId`.
2. Data Mapper Turbo Action `GetOpenCases`, input `AccountId`.
3. Response Action with `Account` = `%GetAccountDetails%` and
   `OpenCases` = `%GetOpenCases:Case%`.

A step's result is stored under its element name. A green tick in Preview means
the step ran, not that it found data. Activate before calling the IP.

**Also build:** `ServiceRequest_Save`, which runs `DMLoadServiceRequest` with a
Data Mapper Post Action. Lessons 10 and 12 rely on it, and the course leaves it
as an exercise.

**Create:** Name `Service Request Get Account`, Type `ServiceRequest`, Sub Type `GetAccount`.

| Step | Key settings |
| --- | --- |
| `GetAccountDetails` | Data Mapper `DMExtractAccountDetails`; Data Source `AccountId`, Filter Value `AccountId` |
| `GetOpenCases` | Data Mapper `DMTurboOpenCases`; same input |
| Response | Additional Output `Account` and `OpenCases` as above |

**Elements available**

| Group | Elements |
| --- | --- |
| Blocks | Cache, Conditional, Loop, Try-Catch |
| Data Mapper | Extract, Turbo, Post (Load), Transform |
| Logic | Set Values, Assert, Decision Matrix, Expression Set, List |
| Outside | HTTP, Remote (Apex), Email, DocuSign, Chatter |
| Flow | Integration Procedure, Delete, Response |

| Step setting | Use |
| --- | --- |
| Execution Conditional Formula | Run only when true |
| Failure Conditional Formula | Treat as failed when true |
| Terminate when step fails | Stop the IP |
| Chain On Step | New transaction, for governor limits |
| Send / Response JSON Path and Node | Trim or rename data going in and out |
| Rollback On Error (procedure) | Undo saves if a later step fails |

**Debug:** Debug Response shows the full data JSON; Response shows what callers get.
