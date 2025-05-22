# Carton Caps

Welcome to CartonCaps! This project's mission is help schools by allowing our users to purchase every day items with some of the proceeds going to the schools of their choice.

This API service is focused on enabling users to refer their friends to our service

## Infrastructure
This is a REST API built on dotnet 8 [[https://learn.microsoft.com/en-us/dotnet/|See: Documentation]]. This is a mock project with mock data stores. It is easily deployed as part of a distributed environment or locally.

### Omissions
There are two things that would normally be part of a project like this that I have omitted for time:

- Caching
- Audit processing job

I omitted caching so I could just focus on the fundamentals of this project. In a full deployment with a production load I anticipate caching things such as deferred link lookup responses and referral states.

My plan for mitigating referral abuse involves a background job. I implemented the workers for this job but nothing else.

