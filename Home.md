Welcome to the ajaejokes wiki!


Branch Strategy

```mermaid
---
title: Branch Strategy
---

gitGraph:
  commit id: "v0.0.0"
  commit id: "v0.0.1"
  branch development
  commit id: "Merge fix/..."
  branch feat/add-new-feature
  checkout feat/add-new-feature
  commit
  checkout development
  commit id: "Merge feat/..."
  merge feat/add-new-feature id: "Merge feat/add..."
  checkout main
  merge development

```