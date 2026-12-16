# hikej design notes

These design notes explain why hikej keeps its ref cycle report sorted, small and free of runtime dependencies.

Goals: ref cycle for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one, so the parser treats that case explicitly.
