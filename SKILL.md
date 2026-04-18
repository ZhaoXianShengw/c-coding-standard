---
name: c-coding-standard
description: Linux-kernel-aligned C coding standard for writing, reviewing, refactoring, and designing C code, especially embedded C, drivers, HAL/BSP layers, RTOS-adjacent modules, Linux-style modules, and safety-sensitive C libraries. Use when Codex works with .c/.h files, C project layout, naming rules, typedef/enum/struct conventions, macro rules, defensive programming, pointer and memory safety, module cohesion/coupling, global state, error handling, or code review against this project's C standard.
---

# C Coding Standard

## Baseline

Use a Linux kernel style baseline: small cohesive modules, plain C, direct control flow, lowercase identifiers with underscores, defensive handling of invalid state, explicit ownership, and minimal hidden coupling.

This project intentionally overrides two usual kernel preferences:

- Use `typedef` for project-defined data types. Enum typedef names must end with `_e`; all other typedef names must end with `_t`.
- Name functions as lowercase `verb_noun` or `verb_noun_detail`; name variables as lowercase `adjective_noun` or semantically equivalent descriptive phrases.

Do not claim that rules are copied from private company standards unless the repository or user provides those standards. Treat this skill as an engineering standard inspired by classic C failure modes, Linux kernel style, and embedded production practice.

## Workflow

1. Inspect the local code before editing. Identify existing layout, naming prefixes, error conventions, logging APIs, allocator rules, synchronization primitives, and public API compatibility constraints.
2. Preserve local consistency for existing code unless the user asks for a style migration. Apply this standard strictly to new files, new APIs, and touched code that is already being refactored.
3. Prefer correctness, defined behavior, memory safety, and interface stability over cosmetic style.
4. Keep changes narrow. Avoid renaming exported APIs, public structs, config symbols, or ABI-visible objects unless the task requires it.
5. When reviewing code, report concrete risks first: undefined behavior, buffer overwrite, lifetime bugs, unchecked return values, global state coupling, locking mistakes, and API boundary leaks.

## Reference Map

Load only the reference files needed for the task:

- Project tree and layering: `references/02-project-layout.md`
- File names and file ownership: `references/03-file-naming.md`
- Identifier naming, typedef suffixes, macros: `references/04-naming-rules.md`
- Cohesion, coupling, module boundaries: `references/05-module-design.md`
- Header files and public APIs: `references/06-header-and-interface.md`
- Function size, call shape, control flow: `references/07-function-design.md`
- Variables, globals, shared state: `references/08-variable-and-state.md`
- Pointers, arrays, strings, memory safety: `references/09-pointer-array-and-memory.md`
- Macros, typedefs, enums, constants: `references/10-macro-typedef-enum.md`
- Error paths and cleanup: `references/11-error-handling.md`
- Embedded and Linux-adjacent rules: `references/12-embedded-rules.md`
- Comments and documentation: `references/13-comment-and-documentation.md`
- Review checklist: `references/14-review-checklist.md`
- Examples and idioms: `references/15-examples.md`

Use `references/01-core-principles.md` when the task is ambiguous or involves tradeoffs.

## Non-Negotiable Rules

- Use lowercase plus underscores for functions and variables.
- Name functions with an action first: `init_uart`, `read_sensor`, `parse_frame`, `set_mode`.
- Name variables descriptively, preferably with qualifier plus noun: `valid_len`, `active_state`, `next_node`, `rx_buffer`, `retry_count`.
- Use uppercase plus underscores for macros: `UART_MAX_RETRY`, `ARRAY_SIZE`.
- Use typedef suffix `_e` for enum types and `_t` for all other typedef types.
- Keep each function focused on one responsibility and under 200 lines.
- Avoid pass-through call chains and unnecessary helper fragmentation, but design useful helpers so they can be called from multiple places.
- Avoid writable global state. If unavoidable, keep it `static` inside one module and expose behavior through functions.
- Use bounded string and memory operations. In kernel-style code, prefer `strscpy`, `strtomem`, `memcpy_and_pad`, `scnprintf`, or project wrappers where available. Do not treat `strncpy` as automatically safe; if it must be used, guarantee termination and document truncation semantics.
- Prefer clear names over explanatory comments. Add comments for intent, invariants, hardware quirks, concurrency, protocol rules, and non-obvious tradeoffs.
