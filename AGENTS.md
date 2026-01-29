# Agent Guidelines

This document contains guidelines and preferences for how to work with this repository.

## Session Workflow

### At the Start of Every Session

1. **Read [SESSIONS.md](SESSIONS.md)** - Review the session history to understand what has been done previously
2. **Read [FSD.md](FSD.md)** - Review the Functional Specification Document to understand the current codebase architecture and specifications
3. **Read this file (AGENTS.md)** - Review working preferences and guidelines

### During Each Session

1. **Specification First, Code Second**
   - Update [FSD.md](FSD.md) FIRST with any architectural or functional changes
   - Then update the code to match the specification
   - This ensures the spec is always the authoritative source of truth

2. **Task Tracking**
   - Use TodoWrite tool for complex multi-step tasks
   - Mark tasks as in_progress before starting work
   - Mark tasks as completed immediately after finishing

### At the End of Each Session

1. **Update [SESSIONS.md](SESSIONS.md)**
   - Append a timestamped session log
   - Include complete chat transcript
   - List actions taken
   - Document key decisions made
   - Update the session index at the top

## Repository Structure

This repository contains:

- **AGENTS.md** (this file) - Agent working preferences and guidelines
- **SESSIONS.md** - Chronological history of all chat sessions
- **FSD.md** - Functional Specification Document (authoritative codebase specification)

## Working Preferences

### Communication Style
- Be concise and clear
- Focus on facts and technical accuracy
- No unnecessary emojis unless requested
- No time estimates

### Code Changes
- Always read files before modifying them
- Prefer editing existing files over creating new ones
- Avoid over-engineering - only make requested changes
- Avoid backwards-compatibility hacks for unused code

### Planning Approach
- Use EnterPlanMode for non-trivial implementation tasks
- Use TodoWrite for tracking complex multi-step work
- Ask questions when clarification is needed

### Tool Usage
- Use specialized tools over bash commands when possible
- Run independent tool calls in parallel
- Use Task tool with Explore agent for codebase exploration

## Important Notes

- This is a meta repository used as a template
- All workflow guidelines apply to repositories created from this template
- Maintain SESSIONS.md, FSD.md, and AGENTS.md in sync across sessions
