This page provides a development guide and describes the main concepts used in the project.

## Git Flow

Git Flow is a branching model for Git designed to manage feature development, releases, and hotfixes in a collaborative software development environment. It provides a structured and organized approach to version control, making it easier for teams to work concurrently and manage different stages of the software lifecycle.

The core branches in the Git Flow model are:

* main (or master): This branch represents the production-ready state of the codebase. Only tagged release versions are merged into this branch.
* develop: This is the main integration branch for ongoing development. Feature branches are merged into develop, and it serves as the basis for future releases.
* feature branches: These are short-lived branches branched off from develop used to develop new features. Once a feature is complete, it is merged back into develop.
* release branches: These branches are branched off from develop when preparing for a new release. They allow for final bug fixes and metadata adjustments before the release is merged into both main (and tagged with a version number) and back into develop.
* hotfix branches: These branches are branched off from main to quickly address critical bugs in the production version. Once the hotfix is complete, it is merged into both main (and tagged with a new version) and back into develop.

Git Flow provides a clear workflow for managing different types of changes and releases, promoting better collaboration and a more predictable release cycle. While it can add some complexity compared to simpler workflows, it can be particularly beneficial for projects with scheduled releases and the need to maintain stable production versions while actively developing new features.

## TDD

Test-Driven Development (TDD) is a software development methodology in which automated tests are written before the implementation of the production code. The process follows a short, repetitive cycle, often called "Red-Green-Refactor":

1. Red: Write a new test that describes a small piece of functionality you want to implement. Initially, this test should fail (turn "red") because the corresponding production code does not yet exist.
1. Green: Write the minimum amount of production code needed to make the test pass (turn "green"). The focus at this stage is simply to get the test working, even if the implementation is not perfect.
1. Refactor: Improve the newly written production code, removing duplication and optimizing the structure, while ensuring all tests continue to pass. This step ensures the code is clean and well-organized.

This cycle is repeated for each new feature or bug fix.

The main benefits of TDD include:

* Better Design: Writing tests first forces you to think about the API and behavior of the code before implementation, leading to a clearer and more cohesive design.
* Higher Test Coverage: Since tests are written before the code, a higher percentage of the code is more likely to be covered by automated tests.
* Reduced Bugs: Automated tests help identify and fix bugs earlier in the development cycle, resulting in more reliable software.
* Cleaner Code: The refactoring step encourages writing simpler, more readable, and maintainable code.
* Confidence in Code: A comprehensive test suite provides confidence to make changes to the code in the future, knowing that the tests will help detect regressions.

In summary, TDD is a development approach that emphasizes writing automated tests before production code, leading to higher quality software with better design and easier maintenance.


## Clean Architecture

Clean Architecture is a software design philosophy that aims to separate system concerns into independent layers.

In the classic Clean Architecture diagram, dependencies point inwards. The inner layers (Entities and Use Cases) know nothing about the outer layers (Controllers, Gateways, Presenters, UI, Database). This inversion of dependencies is a key principle for achieving the benefits mentioned.

![image](https://github.com/user-attachments/assets/a157ccd9-d7ec-4fd9-ba77-a35d51291c56)


In short, Clean Architecture seeks to create robust, maintainable and adaptable systems, focusing on the clear separation of responsibilities and the independence of software layers.

### Folder hierarchy in this project, based on Clean Architecture

- DOMAIN *
  - MODEL *
  - REPOSITORY *
  - SERVICE
- APPLICATION *
  - USECASE *
  - DTO*
- INFRA
  - CONFIG *
  - CONTROLLER *
  - PERSISTENCE *
  - MAPPER *
  - PRESENTER
  - EXTERNAL

\* Mandatory