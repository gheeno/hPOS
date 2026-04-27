# AI Development Guidance for Haiven POS

This guide explains how the team should use AI when building Haiven POS.

## What AI should help with

- Generating test cases and acceptance criteria.
- Drafting documentation and explainers.
- Suggesting Shopify integration patterns.
- Helping plan backend API contracts.

## Best practices

- Always validate AI output with the team and codebase.
- Use AI to propose ideas, not to make final technical decisions.
- Keep prompts short, focused, and tied to the project goal.
- Reference Shopify and Spring Boot explicitly.

## Example AI task

> "As an AI assistant, propose a set of test scenarios for the Haiven POS Shopify checkout flow, including error cases when inventory is unavailable."

## Collaboration workflow

1. Write the prompt in the `INSTRUCTIONS/` folder as a template.
2. Share the proposed test cases or docs with the team.
3. Accept, adjust, or reject them based on the current project plan.

## Notes for this project

- The `INSTRUCTIONS/` folder is the living source for AI and onboarding guidance.
- Use this folder to help new team members understand Shopify, AI, and Haiven POS context.
- If something changes in scope, update the relevant instruction file.
