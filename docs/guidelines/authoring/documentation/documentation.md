# Documentation

## Scope

Rules for every written document, for users and for developers. For choosing a type of document, see [choosing-a-type](choosing-a-type.md). Inline comments are in [comments](../comments.md).

## Guidelines

### Write for a named reader

State who the document is for and what they can do after reading it. A document for everyone fits no one.

### Write in plain, unambiguous language

Use short, active-voice sentences, consistent terminology (one term per concept), and concrete wording with one action per step. Follow plain-language style guides such as the [Google Developer Documentation Style Guide](https://developers.google.com/style) or the [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) rather than strict controlled languages like [ASD-STE100](https://www.asd-ste100.org/), which slow down and stiffen general software prose.

### Update docs in the same change as behavior

Change docs when behavior, interfaces, or setup change. Stale docs mislead more than missing docs.

### Link to facts instead of copying them

Describe a fact in one place and link to it ([keep one source of truth](../structure/architecture.md#keep-one-source-of-truth)). Copies drift.

### Make examples runnable

Give examples that work as written, and verify them when feasible ([examples as tests](../testing/test-strategy.md#cross-cutting-kinds)).

### Document the why and the limits

Explain purpose, constraints, and known limitations, not only steps. Code and tools already show the steps.

### Keep sensitive data out of docs

Do not put secrets or personal data in documentation or examples ([security-and-privacy](../security/security-and-privacy.md#keep-sensitive-data-out-of-output)).

## Exceptions

Prototypes may defer docs; state that they are undocumented. Safety-critical or regulated domains may adopt a strict controlled language such as [ASD-STE100](https://www.asd-ste100.org/) where required.
