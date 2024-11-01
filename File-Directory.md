## Probot Structure

To be done!

## Backend Structure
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



