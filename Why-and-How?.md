## Why?

### Motivation

* Less YAML = More Good.
* Want to make build pipelines testable and debuggable.
* To make build pipelines portable and platform agnostic.
* Make pipelines more approachable for developers without a DevOps speciality. 

### Problems with existing solutions

* Too opinionated.
* Declarative build order makes it difficult to figure out which order things run in.
* Not easily testable/mockable.
* Too many required dependencies.
* Pipelines aren't very reusable/composable.
* Doesn't provide live logging.

## How?

### Design Principles

* Leverage existing .NET conventions to provide a familiar developer experience.
  * `ILogger`
  * Dependency injection
  * HostBuilder
  * `IConfiguration`/Options pattern
* Don't alienate people used to existing build systems (Azure Pipelines, GitHub Actions, etc.)
* Provide a flexible, unopinionated library that can be customised.
* Allow pipelines to be tested using traditional software testing methods (unit testing, mocking, etc.).
* Allow pipeline steps to be reused/recomposed through loose coupling.
