
**Using CodeFox with GitLab CI/CD**

<details>
<summary>Example workflow</summary>

Choose one option:

<h3>Remote include</h3>
Best for quick setup.

<pre><code>variables:
  CODEFOX_BRANCH: "v1.0.0"

stages:
  - review

include:
  - remote: "https://raw.githubusercontent.com/codefox-lab/CodeFox-CLI/refs/tags/v0.4.5-alpha/codefox-template.yml"
</code></pre>

<h3>Local include</h3>
Best for self-hosted or restricted environments.

<pre><code>variables:
  CODEFOX_BRANCH: "main"

stages:
  - review

include:
  - local: ".gitlab/codefox-template.yml"
</code></pre>

</details>

---
### Initial setup

First, in your project repository, run:

codefox init

This command will:

- generate the required configuration files (`.codefox.yml` and `.codefoxignore`)
- prepare the project for CodeFox analysis

Alternatively, you can manually add these files to your repository.

---

### ⚠️ Important

Do **not** commit the `.codefoxenv` file to your repository.

During initialization, the CLI will automatically and securely create `.codefoxenv` and store all required credentials inside it. This file is intended to remain local and must not be version-controlled.

---

### Configure GitLab access

After adding `.codefox.yml` and `.codefoxignore` to your repository, you need to configure access for CodeFox.

---

### 1. Create a Personal Access Token

Go to:  
**Settings → Access Tokens**

Click **Add new token**.

![alt](https://github.com/codefox-lab/CodeFox-CLI/blob/main/assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-03-21%20%D0%B2%2009.08.23.png?raw=true)

![alt](https://github.com/codefox-lab/CodeFox-CLI/blob/main/assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-03-21%20%D0%B2%2009.10.30.png?raw=true)

Fill in the following:

- **Name** - any descriptive name (e.g. `codefox`)
- **Expiration date** - optional
- **Role** - `Developer` or `Reporter`
- **Scopes**:
    - `api`
    - `read_repository`
    - `write_repository`

These permissions are required so CodeFox can:
- read repository data for analysis
- post comments to merge requests

After creating the token, **copy it** - you will not be able to see it again.

---

### 2. Add CI/CD variables

Go to:  
**Settings → CI/CD → Variables**

Click **Add variable**.

![alt](https://github.com/codefox-lab/CodeFox-CLI/blob/main/assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-03-21%20%D0%B2%2009.16.17.png?raw=true)

![alt](https://github.com/codefox-lab/CodeFox-CLI/blob/main/assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-03-21%20%D0%B2%2009.18.00.png?raw=true)

Add the following variables:
- **`GITLAB_TOKEN`**  
    Value: your Personal Access Token created earlier
- **`CODEFOX_API_KEY`**  
    Value: your CodeFox API key

These variables are used to:
- authenticate with GitLab
- connect CodeFox to the AI service

![alt](https://github.com/codefox-lab/CodeFox-CLI/blob/main/assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-03-21%20%D0%B2%2009.21.38.png?raw=true)

---

### Result

After completing these steps, CodeFox will be able to:
- access your repository
- analyze merge requests
- post review results directly into MR comments