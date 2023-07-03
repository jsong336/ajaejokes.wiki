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
  merge development id: "v0.0.2"
```

`main`: Every commits to the main branch is a new release
`development`: Any features, chore, fixes that is not hotfix is merged to development
`feat`: New feature branch. PR only to development
`fix`: Fixing bugs, or modification to feature. PR only to development
`hotfix`: Fixing urgent bugs or updates in directly to the main. Any hotfix should be merged to both main and development. 
``