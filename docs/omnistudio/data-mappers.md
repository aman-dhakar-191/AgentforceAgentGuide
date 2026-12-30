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

**Create:** Interface Type `Extract`, Input and Output `JSON`.

**Extract tab**

| Path | Object | Filter |
| --- | --- | --- |
| `Account` | Account | `Id` Equals `AccountId` |
| `Contact` | Contact | `AccountId` Equals `Account:Id` |
| `Case` | Case | `AccountId` Equals `Account:Id` AND `Status` Not Equal To `'Closed'` |

**Formula tab**

| Result path | Formula |
| --- | --- |
| `AccountLabel` | `CONCAT(Account:Name, " (", Account:Industry, ")")` |
| `OpenCaseCount` | `LISTSIZE(Case)` |
| `CaseHealth` | `IF(LISTSIZE(Case) > 1, "Needs attention", "OK")` |
| `PhoneStatus` | `IF(ISBLANK(Account:Phone), "No phone on file", "Phone on file")` |
| `ExtractedOn` | `TODAY()` |

**Mapping tab (15 fields)**

| Source | Output path |
| --- | --- |
| `Account:Id` | `AccountId` |
| `Account:Name` | `AccountName` |
| `Account:Industry` | `Industry` |
| `Account:Phone` | `Phone` |
| `Contact:Name` | `Contacts:Name` |
| `Contact:Email` | `Contacts:Email` |
| `Contact:Phone` | `Contacts:Phone` |
| `Case:CaseNumber` | `Cases:CaseNumber` |
| `Case:Subject` | `Cases:Subject` |
| `Case:Status` | `Cases:Status` |
| `AccountLabel` | `AccountLabel` |
| `OpenCaseCount` | `OpenCaseCount` (type Integer, default `0`) |
| `CaseHealth` | `CaseHealth` |
| `PhoneStatus` | `PhoneStatus` |
| `ExtractedOn` | `ExtractedOn` |

**Test:** Preview with `{"AccountId": "<your Account Id>"}`. If results are empty, read the query in the Debug Log.

**Filter values**

| You type | Meaning |
| --- | --- |
| `AccountId` | Input key |
| `Account:Id` | Result of an earlier step |
| `'Closed'` | Fixed text |
| `5` | Fixed number |
| `"$Vlocity.TODAY"` | Environment variable, in double quotes |

Filter rows can also use `OR`, `LIMIT`, `OFFSET` and `ORDER BY`.

**Environment variables** (case-sensitive)

| Variable | Value |
| --- | --- |
| `$Vlocity.TODAY`, `$Vlocity.TOMORROW`, `$Vlocity.NOW` | Date, next date, date and time |
| `$Vlocity.N_DAYS_AGO:30`, `$Vlocity.N_DAYS_FROM_NOW:7` | Relative dates |
| `$Vlocity.UserId` | Running user |
| `$Vlocity.TRUE`, `$Vlocity.FALSE`, `$Vlocity.NULL` | Constants |
| `$Vlocity.StandardPricebookId` | Standard price book |

**Options:** cache time, cache type, field-level security check (keep on), include null values.

## 5. Turbo Extract

[Original lesson 5](https://omnistudio-from-scratch.netlify.app/#lesson-5)

**Build:** `DMTurboOpenCases`. Return the open Cases for one `AccountId`, with
`Account.Name` from the parent. It can't rename keys, run formulas or return child lists.

| Setting | Value |
| --- | --- |
| Extraction Object and path | `Case` |
| Filter 1 | `AccountId` Equals `AccountId` |
| Filter 2 (AND) | `Status` Not Equal To `'Closed'` |
| Fields | `CaseNumber`, `Subject`, `Status`, `Priority` (`Id` is automatic) |
| Related object | `Case.Account`, field `Name` |

The result is a list under `Case`.

Operators include Equals, Not Equal To, Less/Greater Than (and "or equal"), Like,
Not Like, Contains, Does Not Contain, In and Is Null. Where several statuses mean
closed, filter `IsClosed` Equals `false`.

## 6. Load

[Original lesson 6](https://omnistudio-from-scratch.netlify.app/#lesson-6)

**Build:** `DMLoadServiceRequest`. Create a Case, then a Case Comment linked by
`CaseComment.ParentId` = the new Case `Id`. Preview writes real records.

**Input**

```json
{ "AccountId": "<Id>", "RequestType": "Complaint", "Subject": "Generator making noise",
  "Description": "Test request", "Comment": "Customer called" }
```

**Objects:** 1 `Case`, 2 `CaseComment` (link `ParentId` = Case `Id`).

| Formula result | Formula |
| --- | --- |
| `PriorityFinal` | `IF(ISBLANK(Priority), "Medium", Priority)` |
| `FullSubject` | `CONCAT("[", RequestType, "] ", Subject)` |

| Input path | Target field |
| --- | --- |
| `AccountId` | Case.AccountId |
| `FullSubject` | Case.Subject |
| `Description` | Case.Description |
| `PriorityFinal` | Case.Priority |
| `Origin` | Case.Origin (default `Web`) |
| `Comment` | CaseComment.CommentBody |

| Option | Effect |
| --- | --- |
| Upsert Key (on a mapping) | Update if the key exists, otherwise create |
| Is Required For Upsert | Save only when the value is present |
| Is Lookup | Find a related record by a value |
| Rollback On Error | All or nothing |
| Ignore Errors | Continue after a failed record |
| Use Assignment Rules | Run Case or Lead assignment |

## 7. Transform

[Original lesson 7](https://omnistudio-from-scratch.netlify.app/#lesson-7)

**Build:** `DMTransformCustomer`. Use it to try formulas. The course reports that
`UPPER`, `LOWER` and `CONTAINS` fail as unknown functions.

**Input**

```json
{ "first": "Priya", "last": "Shah", "email": "PRIYA.SHAH@ACME.COM", "birthDate": "1990-05-15",
  "street": "12 MG Road", "city": "Hyderabad", "tags": "gold;vip;north",
  "orders": [ {"amount": 120.5}, {"amount": 80}, {"amount": 300} ] }
```

| Formula | Result path | Output path |
| --- | --- | --- |
| `CONCAT(first, " ", last)` | `FullName` | `Customer:Name` |
| `SUBSTRING(first, 0, 1)` | `FirstInitial` | `Customer:Initial` |
| `AGE(birthDate)` | `Age` | `Customer:Age` |
| `IF(SUM(orders:amount) > 400, "Gold", "Silver")` | `Tier` | `Customer:Tier` |
| `ISNOTBLANK(tags)` | `HasTags` | `Customer:HasTags` |
| `SPLIT(tags, ";")` | `TagList` | `Customer:Tags` |
| `CONCAT(street, ", ", city)` | `FullAddress` | `Customer:Address:Full` |
| `SUM(orders:amount)` | `OrderTotal` | `Orders:Total` |
| `AVG(orders:amount)` | `OrderAverage` | `Orders:Average` |
| `ROUND(AVG(orders:amount), 1)` | `OrderAverageRounded` | `Orders:AverageRounded` |
| `MAX(orders:amount)` | `LargestOrder` | `Orders:Largest` |
| `MIN(orders:amount)` | `SmallestOrder` | `Orders:Smallest` |
| `LISTSIZE(orders)` | `OrderCount` | `Orders:Count` |
| `NOW()` (UTC) | `ProcessedAt` | `Meta:ProcessedAt` |

Also map `email` to `Customer:Email` and `city` to `Customer:Address:City`.
