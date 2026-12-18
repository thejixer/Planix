# Issue Documentation Guidelines

You are tasked with documenting an existing feature, issue, or implementation in this project.

Before writing anything, thoroughly explore the codebase to understand the subject. Your documentation must reflect the actual implementation, not assumptions or descriptions based solely on the feature's intended behavior.

## 1. Investigation

- Explore the relevant source files, components, services, database schemas, migrations, and configuration.
- Trace the implementation across different layers of the application.
- Identify how the feature works, including important implementation details and edge cases.
- Check existing tests and determine what is covered and what remains unverified.
- Identify platform-specific behavior when applicable.
- Look for related settings, integrations, persistence mechanisms, and backup/restore behavior.
- Distinguish between implemented, partially implemented, planned, and unimplemented functionality.

Do not modify application code. This task is documentation only.

## 2. Documentation Format

Use the following Markdown structure:

### [Concise, descriptive title]

- **Priority:** [Untriaged / Low / Medium / High / Critical]
- **Status:** [Open / In Progress / Resolved / Won't Fix]
- **Date added:** YYYY-MM-DD
- **Date resolved:** YYYY-MM-DD (only if resolved)

[One concise paragraph explaining what the feature or issue is, what it does, and its expected behavior from the user's perspective.]

**Implemented:** [Describe the actual implementation in detail. Explain important behavior, interactions, edge cases, technical decisions, and any limitations or remaining verification requirements. Be specific enough that another developer can understand what has been implemented without having to rediscover everything.]

**References:** `path/to/file1`, `path/to/file2`, `path/to/file3`.

## 3. Writing Guidelines

- Keep the documentation concise but technically informative.
- Write in clear, natural English.
- Focus on observable behavior and actual implementation.
- Prefer concrete technical details over vague statements.
- Mention important edge cases and limitations.
- Include only relevant source files in References.
- Use inline code formatting for file paths, class names, methods, and technical identifiers.
- Avoid repeating information between the introductory paragraph and the Implemented section.
- Do not include unnecessary implementation details that do not help explain the feature or issue.

## 4. Accuracy and Status

- Never invent implementation details, dates, priorities, or test results.
- Use today's date as Date added when creating a new documentation entry, unless an existing historical date is established.
- Use Untriaged as the default priority when no priority has been established.
- Only mark something Resolved when the implementation or fix is demonstrably complete.
- If functionality exists but still requires testing or verification, explicitly document that limitation rather than implying it has been fully verified.
- Only include Date resolved when the status is Resolved and the resolution date is known. If it cannot be established, leave it out or ask me.
- If the implementation is incomplete, describe what exists and what remains outstanding.
- If you cannot establish an important fact from the codebase, explicitly mention the uncertainty instead of guessing.

## 5. Final Output

Produce a standalone Markdown documentation entry following the exact structure above.

Before finalizing:
1. Verify every implementation claim against the source code.
2. Verify that all referenced files exist.
3. Ensure the status accurately reflects the implementation.
4. Make sure outstanding tasks and verification requirements are explicitly documented.
5. Keep the final entry consistent with the existing project's documentation style.

If an existing issue documentation directory or similar entries exist, inspect them first and follow their naming conventions and organizational structure.

If you encounter ambiguity that materially affects the accuracy of the documentation, ask me before making assumptions.