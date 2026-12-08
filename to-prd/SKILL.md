---
name: to-prd
description: Turn the current conversation into a product requirements document and publish it to the project doc folder.
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a product requirements document. Do NOT interview the user — just synthesize what you already know.

## Process

1. Use the project's domain glossary vocabulary in `CONTEXT.md` all the time.

2. Write the spec using the template below. Save the result to `docs/prd/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Testing Plans

A list of testing decisions that were made.

Please focus on what to test instead of how to test them.

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
