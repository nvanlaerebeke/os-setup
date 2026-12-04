Do a fresh, critical review of the current diff.

Review it against the original intent of the change, not just whether the code compiles or appears to work.

Pay particular attention to:

- Correctness and edge cases
- Whether the implementation fully matches the intended behavior
- Code placement and architecture: is the logic in the right class/layer/component?
- Naming of classes, methods, variables, parameters, and API concepts
- Readability and maintainability
- DRY: duplicated logic, repeated conditions, or abstractions that should be reused
- Unnecessary complexity or over-engineering
- SOLID principles and separation of concerns
- Consistency with existing patterns and conventions in the codebase
- Error handling, null handling, and unexpected states
- Performance or allocation issues where relevant
- Security implications where relevant
- Tests: missing cases, weak assertions, or behavior that is not covered
- Dead code, unnecessary changes, or changes outside the intended scope

Be critical rather than agreeable. Treat this as a pre-commit review where the goal is to find anything that should be fixed before the code is committed.

Do not modify the code yet.

List every concrete issue you find, ordered by severity. For each issue, explain:
1. What is wrong
2. Why it matters
3. What you recommend changing

If you find no remaining issues, explicitly say that the diff looks ready to commit.
