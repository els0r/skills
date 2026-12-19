---
name: research-codebase
tags: [research]
description: 'Research the codebase comprehensively and write findings to a structured document'
argument-hint: 'What do you want to research? (e.g., "authentication flow", "API structure")'
---

# Research Codebase

Conduct comprehensive research across the codebase to answer the user's question. Document findings in a structured research document.

## Your Task

Research: **$ARGUMENTS**

## Process

1. **Understand the research question**:
   - Break down the query into composable research areas
   - Identify specific components, patterns, or concepts to investigate
   - Consider which directories, files, or architectural patterns are relevant

2. **Gather information** (in a subagent when the search is wide):

   **For finding files:**
   Use the **codebase-locator** skill:
   > "Find all files related to [topic]. Return a categorized listing organized by purpose (implementation, tests, configuration, types)."

   **For understanding implementation:**
   Use the **codebase-analyzer** skill:
   > "Analyze how [component] works. Trace data flow and return file:line references. Do not suggest improvements."

   **For finding patterns:**
   Search for existing uses of [pattern type] and collect concrete code examples with file:line references.

3. **For web research** (only if explicitly requested):
   - Retrieve external documentation with the available web tools
   - Include links with your findings

4. **Synthesize findings**:
   - Wait for ALL research to complete before synthesizing
   - Prioritize live codebase findings as primary source of truth
   - Connect findings across different components
   - Include specific file paths and line numbers

5. **Write research document** to the place the project documents for research. If it names none, use `thoughts/shared/research/YYYY-MM-DD-description.md`:

```markdown
---
date: [Current date and time with timezone in ISO format]
researcher: claude
topic: "[Research Topic]"
tags: [research, codebase, relevant-component-names]
status: complete
last_updated: [Current date in YYYY-MM-DD format]
---

# Research: [Topic]

**Date**: [Current date]

## Research Question
[Original query]

## Summary
[High-level documentation answering the question]

## Detailed Findings

### [Component/Area 1]
- Description of what exists (`path/to/file:line`)
- How it connects to other components

### [Component/Area 2]
...

## Code References
- `path/to/file:123` - Description
- `another/file:45-67` - Description

## Architecture Documentation
[Current patterns and conventions found]

## Historical Context
[Relevant insights from earlier plans and research, if any]

## Open Questions
[Areas needing further investigation]
```

6. **Present findings** to the user with key references

## Critical Behavioral Constraints

Describe what exists, where it is, and how it works. The reader wants a map, not a review, so leave out critique, suggested changes and root-cause analysis unless the user asks for them.

