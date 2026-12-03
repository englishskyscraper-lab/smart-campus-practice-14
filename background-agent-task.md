# Background-Agent Task Specification

## 1. Task Objective

Add a regression test for a booking duration of 121 minutes in the Smart Campus Room Availability Checker.

Related GitHub Issue: #2

The test must verify that a booking request exceeding the maximum allowed duration of 120 minutes is rejected.

## 2. Allowed Files

The agent is allowed to:
- Inspect existing source code and test files.
- Modify `src/lib/availability.test.ts` only.
- Add focused regression tests for 121-minute booking requests.

Any modification to other files requires explicit human approval.

## 3. Allowed Commands

The agent may execute:
- `npm install`
- `npx vitest run`
- `npm run lint`
- `npm run typecheck`
- Git status and diff inspection commands.

## 4. Runtime and Sandbox Boundaries

- Work in an isolated development environment.
- Use fictional booking data only.
- Do not access production systems or databases.
- Do not access external sensitive resources.
- Do not modify existing production data.

## 5. Forbidden Actions

The agent must never:
- Access or expose secrets, API keys or credentials.
- Access production environments.
- Deploy the application.
- Push directly to the main branch.
- Merge pull requests without human approval.
- Modify unrelated files or booking logic.

## 6. Required Deliverables

The agent must return:
- A separate feature branch.
- A focused code diff.
- Automated test execution logs.
- Test results and any failures.
- A pull request description.
- Evidence linking the implementation to Issue #2.

## 7. Human Approval

A human reviewer must:
1. Inspect the code changes.
2. Verify the regression test.
3. Review test execution results.
4. Approve the pull request before merging.

## 8. Rollback Plan

If the agent introduces an error:
- Stop the task.
- Do not merge the changes.
- Restore the affected files to their previous state.
- Record the failure and its cause.
- Require human review before attempting another change.

## 9. Completion Criteria

The task is complete only when the regression test is implemented, test evidence is provided, and a human reviewer approves the pull request.