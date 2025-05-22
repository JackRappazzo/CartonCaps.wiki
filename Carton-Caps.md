# Overview

Welcome to CartonCaps! This project's mission is help schools by allowing our users to purchase every day items with some of the proceeds going to the schools of their choice.

This API service is focused on enabling users to refer their friends to our service. For endpoint specs see [https://github.com/JackRappazzo/CartonCaps](https://github.com/JackRappazzo/CartonCaps)

## Infrastructure
This is a REST API built on dotnet 8. See: [https://learn.microsoft.com/en-us/dotnet/](https://learn.microsoft.com/en-us/dotnet/). This is a mock project with mock data stores. It is easily deployed as part of a distributed environment or locally.

### Database
I anticipate a project like this would be running in a relational database such as MySQL, Postgres, MSSQL. Depending on volume we may move some things into a NoSQL server (such as detailed purchase histories, certain kinds of logs).

### Authentication
There is no authentication as part of this sample project.

**If this were real:**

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

(See: [UserReferralProcessor.cs](http://github.com/JackRappazzo/CartonCaps/blob/main/CartonCaps.ReferralAudit.Core/Services/UserReferralProcessor.cs))

## Testing
There are two test projects included. Integrations and UnitTests. Both of these projects use [LeapingGorilla's BDD testing library](https://github.com/LeapingGorillaLTD/Testing).

BDD (or [Behavior-Driven Development](https://en.wikipedia.org/wiki/Behavior-driven_development)) is a methodology in testing that focuses testing on desired behavior and natural language. I've found that it makes tests easier to read after the fact, easier to reason about while writing, and easier to define what needs to be tested.

I won't give a full tutorial here, but the basic format of it is a series of "Given", "When", and "Then" statements. For example, 
- Given the user has a pending referral, 
- When the referral service's Get Referrals method is called, 
- Then it should return the pending referral.

You'll also see a lot of "WhenTestingWith" named classes. These build up the tests, removing a lot of repetition in mocking dependencies etc. In the end, a good set of BDD tests should be readable without having to dig into test cases. Developers can also determine how a class works and what its purpose is just from reading these tests.

### Unit Tests
These tests are what you would expect. Testing multiple scenarios for each class. Sometimes a test is named "GivenHappyPath". This is just my shorthand for a test that is testing the main route, often when there are not that many possible scenarios.

### Integration Tests
The integration test project builds a mock web service in the background and runs against the actual controllers. The purpose of these tests is to test controllers specifically, so they make generous assumptions about the services in those controllers. The services are covered by the unit tests and do not need their logic re-tested here.

There are no persistence layer tests in this project. If there was a _real_ persistence layer then another set of integration tests would exist, testing against a real database.

## Omissions
These are the main things I have omitted due to the nature of a mock project that would not be omitted in a real project:

#### Caching
I wanted to focus on the fundamentals of this project and decided to omit caching. In a real world scenario we would likely have a cache in front of some of these retrievals. Most notably when fetching the referred users (short TTL cache) and resolving deferred deep links (longer TTL cache)


#### Metrics gathering 
Each endpoint and service would require metrics to be gathered so we can evaluate both usage and the health of our application. Grafana is a good tool for viewing this data. Alarm thresholds are also important so we can be actively told when something is amiss. For example if we start failing each of our calls to resolve a deferred link we should be notified.

#### Audit processing job
My plan for mitigating referral abuse involves a background job. I implemented the workers for this job but nothing else.
The general strategy would be a task runner (Hangfire, hell even windows scheduler can do it in a windows environment) would start an orchestrator program. Something serverless (Lambda or the Azure equivalent) is acceptable for this.

The orchestrators job is to queue messages for workers to process. In our case each message would contain the user Guid of a user who has pending referrals. These queued messages (likely in a queueing service such as AWS SQS) would then be handled by our worker ([UserReferralProcessor.cs](http://github.com/JackRappazzo/CartonCaps/blob/main/CartonCaps.ReferralAudit.Core/Services/UserReferralProcessor.cs)). Again, serverless for the worker is a good idea. Lambda especially since scaling is easy.

The advantage here is as the user base grows we can meet the scale of how many referrals need to be processed in a day. We can have just one worker going one at a time, or we can have many workers scaling with the queue size. Since referrals are a one-to-many relationship (Each user can have many referrals but can only be referred once) we have little chance of data contention