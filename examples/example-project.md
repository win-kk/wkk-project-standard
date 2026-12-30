# Example: Campus Study Planner

This fictional example demonstrates how to apply WPS. Replace all details with verified project-specific information.

## Product snapshot
- **Problem:** Students struggle to coordinate assignments and deadlines across courses.
- **Users:** University students.
- **MVP:** Course list, task tracking, due dates, and reminders.
- **Non-goal:** Full learning management system.

## Architecture snapshot
- **Frontend:** Responsive web client.
- **Backend:** Authenticated API.
- **Database:** Relational database for users, courses, and tasks.
- **Integrations:** Optional notification provider.

## First tasks
1. Interview a small group of target users and validate the problem.
2. Define task and course data models.
3. Implement authentication and authorization boundaries.
4. Build create/edit/complete task flows.
5. Add tests for permissions and due-date behavior.
6. Deploy a small pilot and collect feedback.

## Approval gates
- Require approval before deleting user data, changing authorization rules, or sending notifications to real users.

## Verification examples
- Unit tests cover task validation and date handling.
- Integration tests confirm users can only access their own records.
- End-to-end tests cover creating and completing a task.

The example is illustrative, not a prescribed technology stack or a claim that the system exists.