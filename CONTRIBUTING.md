# Contributing

This repository is a generalized documentation and design showcase. Contributions should improve clarity, correctness, or the quality of the documented architecture while keeping all examples non-identifying.

## Before opening a change

- Keep examples free of company, customer, location, personal, tenant, and operational data.
- Distinguish implemented behavior from a proposed or illustrative design.
- Label reconstructed interface previews clearly and never present them as production screenshots.
- Keep Power Apps examples delegation-aware and consistent with the selected connector's documented limitations.
- Update the relevant documentation when changing the schema or an architectural decision.

## Review checklist

- Does the change preserve the repository's portfolio-safe scope?
- Are claims supported by an artifact in the repository?
- Are trade-offs and limitations stated where they matter?
- If the schema changes, does `schema/sharepoint-lists-schema.json` remain valid JSON?

## Suggested change format

Use a focused branch and a concise commit message. In the pull request description, explain:

1. what changed;
2. why it improves the design or documentation;
3. how it was validated.

Avoid adding credentials, tenant or internal system names, exported production data, or screenshots containing identifiable information.
