## `codefox scan`

Runs the AI code review.

| Option | Description |
|--------|-------------|
| `--ci` | CI mode: output is sent to the GitHub PR as a comment (requires `GITHUB_TOKEN` and run in a GitHub Actions workflow). |
| `--source-branch <name>` | Source branch for diff (overrides `review.sourceBranch`). |
| `--target-branch <name>` | Target branch for diff (overrides `review.targetBranch`). |

Examples:
```bash
codefox scan
codefox scan --source-branch feature/xyz --target-branch main
codefox scan --ci
```

---

## `codefox list`

Lists available models or embedding models.

**Usage:** `codefox list [models \| embeddings]`

| Argument           | Description                                                          |
| ------------------ | -------------------------------------------------------------------- |
| `models` (default) | Lists LLM models available for the configured provider.              |
| `embeddings`       | Lists available embedding models (e.g. for RAG / `model.embedding`). |

---

## `codefox clean`

Clears local cache used by CodeFox.

**Usage:** `codefox clean [all \| rag \| embedding]`

| Argument        | Description                                                                            |
| --------------- | -------------------------------------------------------------------------------------- |
| `all` (default) | Removes both RAG index and embedding cache.                                            |
| `rag`           | Removes only the RAG index (`.codefox/rag_index/` or path from `model.rag_index_dir`). |
| `embedding`     | Removes only the embedding cache (`.codefox/embedding_cache/`).                        |

Use after changing `model.embedding` or when the index is corrupted.

---

## `codefox version`

Show current version CodeFox-CLI.

**Usage:** `codefox version`

