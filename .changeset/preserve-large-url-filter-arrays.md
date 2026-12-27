---
"@refinedev/core": patch
"@refinedev/nextjs-router": patch
"@refinedev/remix-router": patch
"@refinedev/react-router": patch
---

Preserve indexed table filter values and sorters when restoring URL-synced table state. Increase the bounded query-string array limit consistently across the core and router parsers so multi-select filters with more than 21 values retain their array shape.
