# How to Contribute as a Developer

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
- **Update Your Branch Consistently**: Always pull in changes from branch that you've branched off before working. 
- **Keep env ```requirements.txt``` file Up to Date**: Be sure to run ```pip install -r requirements.txt``` and only install new packages after you've run the aforementioned command. Always remember to run ```pip freeze > requirements.txt``` after installing any new packages. 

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