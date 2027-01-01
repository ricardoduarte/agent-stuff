---
name: create-pr
description: Create a pull request (or merge request) for the current branch on GitHub, Azure DevOps or GitLab, chosen from the origin remote. Use when the user says "create PR", "open a pull request", "create a pull request", "create MR" or "open a merge request".
argument-hint: "[title]"
---

Create a pull request for the current branch against the repository's base branch. The host is detected from the `origin` remote.

## Steps

1. Run `git branch --show-current` to get the current branch name.
2. Run `git remote get-url origin` and pick the host:

   | Remote contains | Host | CLI |
   | --- | --- | --- |
   | `github.com` | GitHub | `gh` |
   | `dev.azure.com` (SSH: `ssh.dev.azure.com`) | Azure DevOps | `az repos` |
   | `git.nosi.cv` | GitLab | `glab` |

   If the host is none of these, stop and ask the user.
3. Find the base branch: `git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##'`. If that fails, use `master` if `origin/master` exists, otherwise `main`. Call it `<base>`.
4. Run `git log origin/<base>..HEAD --pretty=format:"%s"` to list commits in this branch.
5. Draft a short title and a bullet-point description based on the commits.
   - If $ARGUMENTS is provided, use it as the title.
   - Otherwise infer a concise title from the commit messages.
6. Create it with the command for the host:

   **GitHub**
   ```bash
   gh pr create --base "<base>" --title "<title>" --body "<description>"
   ```

   **GitLab** (remote hostname `git.nosi.cv`)
   ```bash
   glab mr create --target-branch "<base>" --title "<title>" --description "<description>"
   ```

   **Azure DevOps** — requires the `az` CLI with the `azure-devops` extension, and prior auth via `az login` (AAD/MSA) or `az devops login` (PAT). Derive org/project/repo from the SSH remote (`git@ssh.dev.azure.com:v3/<org>/<project>/<repo>`):
   ```bash
   REMOTE=$(git remote get-url origin)
   ORG=$(echo "$REMOTE" | sed -E 's#.*ssh\.dev\.azure\.com:v3/([^/]+)/.*#\1#')
   PROJECT=$(echo "$REMOTE" | sed -E 's#.*ssh\.dev\.azure\.com:v3/[^/]+/([^/]+)/.*#\1#')
   REPO=$(basename "$REMOTE")
   az repos pr create --organization "https://dev.azure.com/$ORG" --project "$PROJECT" --repository "$REPO" --source-branch "<branch>" --target-branch "<base>" --title "<title>" --description "<description>"
   ```
7. Output the resulting PR/MR URL to the user.
