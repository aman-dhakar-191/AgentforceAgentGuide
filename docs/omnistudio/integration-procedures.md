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
