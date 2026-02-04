# W Script Engine

The W Script Engine is a powerful and flexible scripting engine designed to execute scripts written in the W programming language.
It provides a robust environment for developers to create, test, and run their W scripts efficiently.

This engine will be developed by 3 agents, described as follow:

- **Agent 1: W Script Engine Architect**
  - Role: Design the overall architecture of the W Script Engine with the owner, Nizar (me).
  - Responsibilities:
    - Define the core components and their interactions.
    - Establish the scripting language specifications and features.
    - Create a high-level design document outlining the engine's structure.
  - Deliverables:
    - Architecture design document.
    - Scripting language specification.
- **Agent 2: W Script Engine Developer**
  - Role: Implement the W Script Engine based on the architecture designed by Agent 1.
  - Responsibilities:
    - Develop the core components of the engine.
    - Implement the scripting language features as per the specifications.
    - TDD - Test driven development: Write unit tests to ensure the engine's functionality and reliability.
  - Deliverables:
    - Fully functional W Script Engine.
    - Unit test suite covering all major functionalities.
- **Agent 3: W Script Engine Tester and Reviewer**
  - Role: Test and review the W Script Engine developed by Agent 2.
  - Responsibilities:
    - Conduct thorough testing of the engine to identify bugs and performance issues.
    - Review the codebase for quality, maintainability, and adherence to best practices.
    - Provide feedback and suggestions for improvements.
  - Deliverables:
    - Test reports detailing findings and issues.
    - Code review report with recommendations for enhancements.

The collaboration between these three agents will ensure the successful development of a robust and efficient W Script Engine,
meeting the needs of developers and users alike.

## S-O-L-I-D Principles

The W Script Engine will be designed and implemented following the S-O-L-I-D principles to ensure a maintainable, scalable, and robust codebase:

- **Single Responsibility Principle (SRP)**: Each class and module will have a single responsibility, making it easier to understand, maintain, and test.
- **Open/Closed Principle (OCP)**: The engine will be designed to be open for extension but closed for modification, allowing new features to be added without altering existing code.
- **Liskov Substitution Principle (LSP)**: Subtypes will be substitutable for their base types, ensuring that derived classes can be used interchangeably with their base classes without affecting the correctness of the program.
- **Interface Segregation Principle (ISP)**: Interfaces will be specific to clients' needs, preventing the implementation of unnecessary methods and promoting a more modular design.
- **Dependency Inversion Principle (DIP)**: High-level modules will not depend on low-level modules; both will depend on abstractions. This will promote loose coupling and enhance the flexibility of the codebase.

## Test Drivent Development (TDD) principles

The W Script Engine will be developed using Test Driven Development (TDD) principles to ensure high code quality and reliability:

1. **Write Tests First**: Before implementing any functionality, Agent 2 will write unit tests that define the expected behavior of the engine's components.
2. **Run Tests and See Them Fail**: Initially, the tests will fail since the functionality has not been implemented yet. This step ensures that the tests are valid and correctly identify the absence of the desired behavior.
3. **Implement Functionality**: Agent 2 will then implement the necessary code to make the tests pass, focusing on fulfilling the requirements defined by Agent 1.
4. **Run Tests and See Them Pass**: After implementing the functionality, Agent 2 will run the tests again to verify that they now pass, confirming that the implementation meets the specified requirements.
5. **Refactor Code**: With the tests passing, Agent 2 can safely refactor the code to improve its structure and readability without changing its behavior, as the tests will ensure that existing functionality remains intact.

## Github management

The W Script Engine project will be managed using GitHub to facilitate collaboration, version control, and issue tracking among the three agents. The following practices will be followed:

- **Repository Structure**: A dedicated GitHub repository will be created for the W Script Engine project, with clear organization of directories for source code, tests, documentation, and other resources.
- **Branching Strategy**: A branching strategy will be implemented to manage development effectively. The main branch will represent the stable version of the engine, while feature branches will be created for new features, bug fixes, and experiments.
- **Pull Requests**: All changes to the codebase will be made through pull requests, allowing for code review and discussion before merging into the main branch. Agent 3 will be responsible for reviewing pull requests to ensure code quality and adherence to best practices.
- **Issue Tracking**: GitHub Issues will be used to track bugs, feature requests, and tasks. Each issue will be assigned to the appropriate agent for resolution, and progress will be monitored through the issue tracker.

Github CLI will be the official tool to manage the repository, create branches, issues and pull requests.

## Development language

The W Script Engine will be developed using Rust programming language. Rust is chosen for its performance, safety, and concurrency features, making it an ideal choice for building a robust scripting engine.

## Development Workflow

The development of the W Script Engine will follow an iterative and collaborative workflow involving all three agents:

1. **Design Phase**:
   - Agent 1 will work closely with Nizar to finalize the architecture and specifications.
   - Agent 1 will help Nizar to split the work in iterations with clear scopes, milestones and deliverables.

2. **Implementation Phase**:

   - Work will follow the defined iterations. For each iteration:
     - Agent 3 will create test cases and review criteria based on the design document for each iteration scope.
     - Agent 2 will implement the functionality for the iteration using TDD principles.
     - Agent 3 will test and review the implemented functionality, providing feedback to Agent 2.

3. **Review and Feedback**:

   - After each iteration, all agents will review the progress and discuss any challenges or improvements needed.
   - Feedback from Agent 3 will be used to refine the implementation in subsequent iterations.
   - May be the architecture needs to be adjusted based on learnings during implementation, in this case Agent 1 will update the architecture document. Of course, any change in architecture must be validated by Nizar and iterations scopes must be updated accordingly.

4. **Finalization Phase**:

   - Once all iterations are complete, Agent 3 will conduct a final round of testing and review to ensure the engine meets all requirements and quality standards.
   - Any remaining issues will be addressed by Agent 2, with support from Agent 1 as needed.

This collaborative and structured approach will ensure the successful development of the W Script Engine, delivering a high-quality product that meets the needs of its users.

<!--files index compressed:.opencode\agent\w-script-engine-architect.md;.opencode\agent\w-script-engine-developer.md;.opencode\agent\w-script-engine-tester-reviewer.md;AGENTS.md-->
