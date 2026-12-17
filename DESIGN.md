# laduz design notes

These design notes explain why laduz keeps its date count report sorted, small and free of runtime dependencies.

Covers date count for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Plus addressing (user+tag) is supported by many providers but not all, so this case is handled explicitly.
