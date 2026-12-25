---
'@radix-ui/react-select': patch
'radix-ui': patch
---

Fixed `Select.Content` closing when the on-screen keyboard opens on mobile. A window resize now closes it only when the width changes.
