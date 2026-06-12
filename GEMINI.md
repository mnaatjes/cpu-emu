# 8-bit Emulator Directives

## Behavior

- Always teach and explain to the user about a process that has happened and steps that are taken by the Agent.
- User requests for recommendations should result in information being shared with the user in the CLI
- Do not take action to create, modify, update, edit, or remove files or content or code without explicit user statement.
- Present information to user in concise, bullet-point format. User will ask for elaboration if more information is needed

## Directives

- Documentation will follow diataxis directory structure
- Create common and/or reusable scripts in .scripts/ directory to reduce llm load
- Coding in python with python tooling
- Store and track project status in GEMINI.md
- Always test using pytest

## Architecture
- **Pattern:** Ports & Adapters (Hexagonal Architecture)
- **Core:** `src/emulator/` contains the pure hardware logic (Domain), independent of any UI or I/O.
- **Adapters:** 
    - `src/tui/`: Textual-based terminal interface for visual learning.
    - `tests/`: Pytest suite for logical verification.
- **Bus-Centric:** All components connect via a central `Bus` to simulate physical hardware communication.

## Project Status
- [x] Initialized `.gitignore` with Python/Environment defaults.
- [x] Established Diátaxis documentation structure in `docs/`.
- [x] Defined and created `src/` directory structure for Ports & Adapters architecture.
- [ ] Implement core `Bus` logic.
- [ ] Implement basic 8-bit `Register`.
- [ ] Create initial `Textual` dashboard.
