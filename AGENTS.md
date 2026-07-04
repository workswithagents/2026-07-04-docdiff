# Agent Guide: docdiff

## Summary
CLI that flags stale docs by comparing public API symbols against what's actually in your code

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
A Python CLI that uses AST parsing (ast module for Python, tree-sitter for JS/TS) to extract exported symbols from source code, then cross-references them against documentation files (README, docs/ folder). Reports undocumented symbols, documented-but-removed symbols, and signature mismatches. Accepts a config file to define which paths to scan, which docs to check, and which symbols to ignore. Exits non-zero on drift. Built with Click for CLI, tree-sitter for multi-language parsing. Scope: Python + TypeScript support in v1, single-binary distribution via pip. Acceptance criteria: `docdiff check` scans a sample repo and correctly reports an undocumented function added to source, a removed function still mentioned in README, and exits 0 when docs are in sync.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
