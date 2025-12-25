# eval_high_dep_250

## Overview
High interdependency theorems (≥65 deps)

## What This Eval Tests
Complex theorem proving with high interdependency

## Dataset Size
250 theorems

## Files
- `Library/` - Theorem files with `@[target]` annotations and `sorry` proofs
- `Library.lean` - Root import file
- `lakefile.lean` - Lake build configuration
- `lake-manifest.json` - Dependency manifest

## Source
Theorems with ≥65 dependencies, randomly sampled

## Usage with Agora
```bash
lake update
lake build
```
Then point Agora to this repository URL.

## Dependencies
- Lean 4 (v4.17.0)
- Mathlib4 (v4.17.0)
- VerifiedAgora
