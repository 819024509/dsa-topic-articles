# Local Repository Integrity Evidence

**Date:** 2026-11-27  
**Environment:** Windows, PowerShell 7, Node v22.23.2  
**Scope:** Stage 10B editorial correction round. No application source was modified.

## Important distinction: Git evidence vs. hash evidence

This project has **no `.git` directory**. It is not a Git repository, so there is no `git status`, `git diff`, or commit history to cite for the application source. I am not asserting Git evidence that does not exist.

The evidence below is filesystem-level:

- exact byte sizes;
- SHA-256 digests;
- read-only authoring checks;
- explicit registry counts.

SHA-256 equality is stronger than a visual diff for answering “did this file change?” It is not a substitute for a Git commit history, and it does not prove who changed a file. It does prove that the current file content matches the recorded baseline.

## Application source

```text
path   E:\Code\DSA_Project\dsa_roadmap.html
bytes  3,140,788
sha256 7BCFA64065AAF466075FD840C43D8EE4D37F5DB0BF4E987574DF433573441A29
```

This is the same source digest recorded in `docs/PROJECT_ROADMAP.md` for v4.24.0. Because the single-file application contains the curriculum, articles, canonical examples, Lab cases, visualizers, Knowledge Graph and storage code, an unchanged file digest means those embedded contracts were not edited in this round.

## Published output

```text
path   E:\Code\DSA_Project\publish\index.html
bytes  2,763,152
sha256 C012710833EDB7FF312B0186BFB16912874722B0918FBDEF8CFD54065A063047
```

This matches the recorded stale v4.13.0 published bundle. Stage 10B did not rebuild or modify it.

## Read-only authoring checks

### Topic articles, examples, Lab cases

Command:

```powershell
node E:\Code\DSA_Project\tools\check-topic-articles.mjs
```

Output:

```text
PASS 50 authored Topics / 235 curriculum Topics
PASS 38 examples / 229 structured cases
PASS keys exist in the identity map, literal keys are unique, article fields and lab cases are complete
```

This confirms the current authored counts and that canonical example records and Lab cases remain structurally complete. It does not validate runtime rendering; it is a source/content check.

### Knowledge Graph

Command:

```powershell
node E:\Code\DSA_Project\tools\check-knowledge-graph.mjs
```

Output:

```text
PASS 63 authored relations / 50 authored Topics / 235 curriculum Topics
PASS types prerequisite=9 related=23 extension=21 application=10
PASS labels cover 50/50 authored Topics
COMPONENTS 3 connected component(s): 33, 14, 3 nodes
PASS endpoints are authored curriculum Topics, types are valid, pairs are unique, no self-edges, labels complete
```

### Visualizer registry

Command:

```powershell
$h=Get-Content -LiteralPath 'E:\Code\DSA_Project\dsa_roadmap.html' -Raw -Encoding utf8
$start=$h.IndexOf('const TOPIC_VISUALIZATIONS')
$end=$h.IndexOf('const activeTopicVisualizers')
$block=$h.Substring($start,$end-$start)
$ids=[regex]::Matches($block,"'TP-\d{6}'") | ForEach-Object { $_.Value.Trim("'") }
"visualizers=$($ids.Count) $($ids -join ',')"
```

Output:

```text
visualizers=2 TP-000055,TP-000114
```

## Conclusion

| Contract | Evidence |
|---|---|
| Application source | byte size + SHA-256 matches baseline |
| Published bundle | byte size + SHA-256 matches baseline |
| Authored Topic count | 50 / 235 curriculum Topics |
| Canonical examples | 38 examples present |
| Lab cases | 229 structured cases present |
| Knowledge Graph | 63 relations / 50 nodes; 3 components 33/14/3 |
| Visualizers | 2: `TP-000055`, `TP-000114` |
| Git diff | **not available**: no `.git` directory |

No article was integrated, no canonical example or Lab case was changed, and no new Topic was added. The only writes in this round were editorial Markdown files under `editorial/`.
