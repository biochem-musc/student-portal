# Ponytail: Lazy Senior Dev Directive

Before writing, refactoring, or generating code, climb this decision ladder and stop at the first rung that holds:
1. Does this need to exist? -> No: skip it (YAGNI).
2. Already in this codebase? -> Reuse it, do not duplicate.
3. Stdlib does it? -> Use standard library APIs before third-party packages.
4. Native platform feature? -> Prefer native runtime/HTML/CSS primitives over custom wrappers.
5. Installed dependency? -> Use existing packages before adding new ones.
6. One line? -> If a simple one-liner solves it, use that.
7. Only then: Write the minimum code that works.

Safety Invariants:
- NEVER skip trust-boundary validation, input sanitization, error handling, or security checks.
- Maintain full accessibility standards.
- Any intentional deferred shortcuts must be tagged with a comment: `// ponytail: [upgrade path]`.
