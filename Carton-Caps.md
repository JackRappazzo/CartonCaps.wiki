# Overview

Welcome to CartonCaps! This project's mission is help schools by allowing our users to purchase every day items with some of the proceeds going to the schools of their choice.

This API service is focused on enabling users to refer their friends to our service. For endpoint specs see [https://github.com/JackRappazzo/CartonCaps](https://github.com/JackRappazzo/CartonCaps)

## Infrastructure
This is a REST API built on dotnet 8. See: [https://learn.microsoft.com/en-us/dotnet/](https://learn.microsoft.com/en-us/dotnet/). This is a mock project with mock data stores. It is easily deployed as part of a distributed environment or locally.

### Database
I anticipate a project like this would be running in a relational database such as MySQL, Postgres, MSSQL. Depending on volume we may move some things into a NoSQL server (such as detailed purchase histories, certain kinds of logs).

### Authentication
There is no authentication as part of this sample project.
If this were real:

Authenticated endpoints rely on a JWT supplied through the bearer header. [[https://jwt.io/introduction]]

```
Authorization: Bearer <jwt-here>
```

The [[login]] endpoint, as part of its response will return a JWT and a `RefreshToken`. When the JWT is expired the `RefreshToken` can be used to generate a new JWT by accessing the [[refresh]] endpoint. The `RefreshToken` is returned and transmitted as a secure, http-only cookie value.

## Referral Audit
Since referrals need to be protected from abuse we have implemented a semi-automated process for clearing and auditing

### Criteria to be marked "Complete"
Referrals that meet the following criteria will be marked complete
- Referred user has logged in at least once after at least one day has passed
- Referred user has spent at least 10 USD

### Criteria to be marked "NeedsAudit"
- Referred user and at least two other referred users registered on the same IP Address as the referring user
- Referred user and at least two other referred users registered during the same session as the referring user

### Process
Once daily an automated job will start, queuing one message for each user that has pending referrals. **NOT IMPLEMENTED**

A worker will process this message by retrieving the user and its referrals. It will then:
- Evaluate and filter out referrals that NeedsAudit.
- Evaluate and mark complete referrals that meet the acceptance criteria
- Update the NeedsAudit referral states
- Update any Completed referral states

All criteria are configurable

(See: [UserReferralProcessor.cs](http://github.com/JackRappazzo/CartonCaps/blob/main/CartonCaps.ReferralAudit.Core/Services/UserReferralProcessor.cs)

## Omissions
There are two things that would normally be part of a project like this that I have omitted for time:

- Caching
- Audit processing job

I omitted caching so I could just focus on the fundamentals of this project. In a full deployment with a production load I anticipate caching things such as deferred link lookup responses and referral states.

My plan for mitigating referral abuse involves a background job. I implemented the workers for this job but nothing else.