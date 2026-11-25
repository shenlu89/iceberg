# AGENTS.md

## Directory Purpose

This directory stores LeetCode notes and standard solutions written in TypeScript.

Each file should focus on one problem and serve as a concise study note that is easy to review later.

## File Naming Rules

- Use `{problem number}-{problem title}.md` as the filename.
- Convert spaces in the title to hyphens.
- Keep the title in the same wording as the LeetCode problem title.
- Example: `706-Design-HashMap.md`

## Writing Language Rules

- Write all explanations in English.
- Use English for headings, code, comments, and technical terms.
- Keep wording simple, direct, and easy to scan.

## Note Structure

Each problem note should usually follow this structure:

1. `# {problem number}. {problem title}`
2. `## Problem`
3. `## Best Standard Solution`
4. `## Algorithm`
5. `## Complexity`
6. `## TypeScript`
7. `## Note` or `## Key Points` when useful

If a section is unnecessary, it can be omitted, but the overall structure should stay consistent.

## Solution Style Rules

- Prefer the most standard and interview-friendly solution.
- Explain why the chosen solution is appropriate for the problem constraints.
- Keep the solution focused on one main approach unless comparison is genuinely helpful.
- When there are multiple valid approaches, present the most practical one first.

## Code Style Rules

- Use TypeScript.
- Keep code runnable and close to LeetCode submission style.
- Use clear variable and method names.
- For class members, follow this naming convention:
  - Use `#name` for private fields and methods.
  - Use `_name` for protected-style internal members meant for extension.
  - Use no prefix and no explicit `public` modifier for public members.
- Keep code compact, but do not sacrifice readability.
- Use English comments only when a short comment adds value.
- Avoid unnecessary abstractions for simple algorithm problems.

## Complexity Rules

- Always include time complexity.
- Include space complexity when relevant.
- Match the complexity analysis to the actual implementation.

## Explanation Rules

- Prefer short paragraphs and small bullet lists.
- Explain the core idea before showing the code.
- State the key constraint or observation that makes the solution work.
- Avoid overly long theory unless it directly helps solve the problem.

## Consistency Rules

- Keep terminology consistent across files.
- Use the same section naming style across problem notes.
- Prefer a clean, review-oriented style over exhaustive textbook-style discussion.
