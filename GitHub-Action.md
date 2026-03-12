**Using CodeFox with GitHub Actions**

The following workflow runs CodeFox automatically on every pull request and posts the review results as a comment in the PR.

[Example PR Action](https://github.com/codefox-lab/Demo-PR-Action)

<details>
<summary>Example workflow</summary>
<code>
<pre>
name: CodeFox Review

on:
  pull_request: # Run CodeFox automatically on every pull request

jobs:
  codefox:
    runs-on: ubuntu-latest # GitHub runner environment
    environment: example_env # Optional: GitHub environment (for scoped secrets)

    # Required permissions so CodeFox can read code and comment on PR
    permissions:
      contents: read
      pull-requests: write

    steps:
      # Required: checkout repository so CodeFox can analyze the code
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Fetch full history for better analysis

      # Run CodeFox AI code review
      - name: CodeFox AI Check
        uses: URLbug/CodeFox-CLI@main
        with:
          codefox-api-key: ${{ secrets.CODEFOX_API_KEY }} # Required: API key stored in GitHub Secrets
          codefox-branch: dev # Optional: branch of CodeFox to download
          github-token: ${{ secrets.GITHUB_TOKEN }} # Optional: enables PR comments
</pre>
</code>
</details>

### Workflow trigger

```yaml
on:
  pull_request
```

The workflow starts whenever a pull request is opened, updated, or synchronized. CodeFox analyzes the changes introduced in the PR.
### Job configuration

```yaml
runs-on: ubuntu-latest
```

The job runs on a GitHub-hosted Ubuntu runner.

```yaml
environment: example_env
```

Optional GitHub **environment**. This can be used to scope secrets or apply environment protection rules.
### Required permissions

```yaml
permissions:
  contents: read
  pull-requests: write
```

These permissions allow the action to:
- read the repository contents so CodeFox can analyze the code
- write comments to the pull request with the review results
### Step 1 - Checkout repository

```yaml
- name: Checkout Repository
  uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

The repository is checked out so CodeFox can access the project files.  
`fetch-depth: 0` ensures the full git history is available, which improves diff analysis between branches.

### Step 2 - Run CodeFox

```yaml
- name: CodeFox AI Check
  uses: URLbug/CodeFox-CLI@main
```

This step runs the CodeFox CLI inside the workflow.

Inputs:
- **`codefox-api-key`** _(required)_  
    API key used to authenticate with the CodeFox service. It should be stored in GitHub Secrets (e.g. `CODEFOX_API_KEY`).

- **`codefox-branch`** _(optional)_  
    Specifies which branch of the CodeFox CLI repository should be downloaded and executed. This can be useful for testing development versions.

- **`github-token`** _(optional but recommended)_  
    GitHub token used to post the review results as a comment in the pull request. In most cases you can use the default `${{ secrets.GITHUB_TOKEN }}` provided by GitHub Actions.
### Result

When a pull request is created or updated:
1. The workflow runs CodeFox.
2. CodeFox analyzes the changes in the PR.
3. The review output is posted as a **markdown comment** in the pull request, including detected issues and suggestions.**Using CodeFox with GitHub Actions**

The following workflow runs CodeFox automatically on every pull request and posts the review results as a comment in the PR.
