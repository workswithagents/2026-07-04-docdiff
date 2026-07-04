# docdiff

CLI that flags stale docs by comparing public API symbols against what's actually in your code

## Problem

A Python CLI that uses AST parsing (ast module for Python, tree-sitter for JS/TS) to extract exported symbols from source code, then cross-references them against documentation files (README, docs/ folder).

## Get started

```bash
# Clone and build
git clone https://github.com/workswithagents/2026-07-04-docdiff.git
cd 2026-07-04-docdiff
# ... see issue #1 for implementation details
```

---

*Daily idea #2026-07-04. Built by you.*
