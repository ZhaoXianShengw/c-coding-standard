# Review Checklist

Use this checklist when reviewing C code against this standard.

## Behavior and Safety

- Are all pointer dereferences backed by a valid lifetime and sufficient object size?
- Are buffer copies bounded by destination capacity?
- Are C strings always terminated?
- Is `strncpy` used safely, or should it be replaced?
- Are integer additions and multiplications checked before allocation or copy?
- Are signed/unsigned conversions safe?
- Is there any reliance on undefined or implementation-defined behavior?
- Are return values checked where failure matters?

## Module Boundaries

- Does each module own one clear responsibility?
- Are private headers kept private?
- Are lower layers free from application dependencies?
- Is mutable state hidden behind module APIs?
- Are callbacks or interface tables justified by dependency direction?

## Naming and Style

- Do macros use uppercase plus underscores?
- Do functions use lowercase `verb_noun` naming?
- Do variables use lowercase descriptive qualifier plus noun naming?
- Do enum typedefs end in `_e`?
- Do other typedefs end in `_t`?
- Do names encode units, capacity, ownership, or state when needed?

## Functions

- Does each function do one thing?
- Is each function under 200 lines?
- Is control flow direct enough to read?
- Are helper functions meaningful rather than pass-through wrappers?
- Are there duplicated risky operations that should be centralized?
- Are side effects clear from function names?

## Headers and APIs

- Does each public header compile by itself?
- Does the `.c` file include its own header first?
- Are public APIs documented enough for ownership, units, errors, and context?
- Are exported names prefixed by module?
- Are internal details hidden?

## State and Concurrency

- Are writable globals avoided?
- If global or static state exists, is ownership clear?
- Is shared state protected by the correct lock/atomic/IRQ rule?
- Are ISR restrictions respected?
- Are callbacks invoked outside locks unless documented?

## Embedded and Kernel Context

- Are MMIO accesses done through proper volatile/accessor mechanisms?
- Are register widths explicit?
- Are endian and alignment assumptions handled?
- Are blocking calls avoided in interrupt context?
- Are resources released in reverse order on failure?

## Tests

- Are boundary sizes tested?
- Are null and invalid parameters tested where APIs are defensive?
- Are truncation paths tested?
- Are allocation or resource acquisition failures tested?
- Are state transition errors tested?
