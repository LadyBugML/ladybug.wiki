# Project Style Guide and SOP

## 1. Branch Naming Convention
- **Naming Structure**: Use the Jira issue code followed by the ticket title, separated by dashes.
- **Example**: For Jira issue [LB-62](https://ladybug-ai.atlassian.net/browse/LB-62) titled “Implement Source Code Preprocessing,” name the branch as `LB-62-Implement-Source-Code-Preprocessing`.
- **Benefits**: This naming convention clarifies what each branch addresses and provides a quick link to the Jira issue for further details.

## 2. Task Management
- **Create Subtasks**: For larger tasks, break them down into manageable subtasks within Jira to track progress and simplify collaboration.
- **File Structure Compliance**: Maintain consistency by keeping files in their designated directories (e.g., `api/` for routes, `services/` for backend logic).
- **Architecture Referencing**: Before making architecture-related inquiries, consult the architecture diagram to check for existing decisions or structures.

## 3. Backend Directory Structure
- **Root Level**:
  - Contains essential files like the README, dependency files, and configuration files that provide project setup and installation details.
- **`app/` (Core Application)**:
  - This is the core application folder, containing modules that initialize and set up the application (such as a Flask setup, if applicable).
- **`api/`**:
  - Contains API route definitions, organizing endpoints that expose backend functionality to other services or applications.
- **`services/`**:
  - Holds core business logic and service functions like filtering and preprocessing. Files here handle essential data processing and service-layer functionality.
- **`utils/`**:
  - Contains utility functions and helper modules, such as common helper functions or reusable components.
  - This folder may also contain subdirectories, such as `stop_words/`, for specialized utilities (e.g., keyword lists or other resources).
- **`tests/`**:
  - Includes test files, organized to cover various modules and functionalities of the application.

## 4. Development Best Practices
- **Modular Design**: Keep functions and classes specific to their purpose, ensuring reusability.
- **Documentation**: Include docstrings for complex functions and ensure comments are added where necessary, particularly for architecture decisions.
- **Consistent Naming**: Follow camelCase for variables, PascalCase for classes, and snake_case for filenames.

## 5. Code Review and Approval Process
- **Code Review**: Submit a pull request (PR) for code review. Tag relevant team members and include links to related Jira tickets.
- **Testing**: Ensure all related tests are run and passed before submitting a PR.

---

# Example Workflow

## Step 1: Create a Subtask under a User Story in Jira
1. **Locate the User Story**: In Jira, find the relevant user story (e.g., "Implement Source Code Preprocessing").
2. **Create a Subtask**:
   - Within the user story, select “Create Subtask.”
   - Name the subtask according to the specific task it addresses (e.g., “Set up data preprocessing functions”).
   - Assign the subtask to yourself or the appropriate team member, add relevant details, and set priority and deadlines if needed.

## Step 2: Create a Branch with the Jira-GitHub Integration
1. **From Jira**:
   - In the subtask, look for the “Create Branch” option (this may appear in the “Development” section).
   - Choose GitHub as the repository and name the branch following the standard naming scheme:
     - Use the Jira issue code and the ticket title separated by dashes.
     - **Example**: For subtask [LB-62](https://ladybug-ai.atlassian.net/browse/LB-62), name the branch `LB-62-Set-Up-Data-Preprocessing`.
   - Jira will link this branch to the issue, so team members can easily track its progress.

## Step 3: Implement Code and Follow Development Best Practices
- **Create Subdirectories and Files as Needed**: Use the pre-defined file structure and place code in the appropriate folders (e.g., add preprocessing logic to the `services/` folder).
- **Write Modular Code**: Ensure each function or class is modular, focusing on one task to allow reusability and clear organization.
- **Add Comments and Docstrings**: Document the purpose and usage of functions and classes, especially if they involve complex logic.

## Step 4: Testing
- **Write Tests**: If creating new functionality, write test cases for each feature or function in the `tests/` folder.
- **Run Tests**: Ensure all tests pass locally before committing code to the branch.

## Step 5: Commit and Push Changes
- **Commit Message**: Use clear, descriptive commit messages. Consider starting the message with the Jira issue code for traceability (e.g., `LB-62: Add data preprocessing function`).
- **Push to GitHub**: Push changes to the branch created in Step 2.

## Step 6: Create a Pull Request (PR)
- **Open PR in GitHub**: Navigate to GitHub, open the branch, and create a pull request.
- **Tag Team Members for Review**: Tag relevant team members and reference the Jira ticket (e.g., “This PR addresses [LB-62](https://ladybug-ai.atlassian.net/browse/LB-62)”). This will link the PR to the Jira issue.
- **Check Linked Jira Issue**: The Jira-GitHub integration should automatically update the issue status when the PR is created.

## Step 7: Code Review and Approval
- **Review Process**: Team members review the PR for code quality, adherence to standards, and functionality.
- **Approval and Merge**: Once approved, merge the PR into the main branch.

## Step 8: Update Jira
- **Mark Subtask as Complete**: In Jira, mark the subtask as completed to reflect that the work is finished.
- **Close the User Story**: Once all subtasks under a user story are completed and merged, mark the main user story as done.
