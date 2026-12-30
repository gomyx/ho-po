# qubeb design notes

These design notes explain why qubeb keeps its null fix report sorted, small and free of runtime dependencies.

Scope: null fix for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- RFC 4180 is followed loosely; quoted newlines inside fields are common, so the parser treats that case explicitly.
