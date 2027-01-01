---
name: create-az-pr
description: Create an Azure DevOps pull request for the current branch. Use when the user says "create PR", "open a pull request", or "create a pull request" in a repo hosted on dev.azure.com.
argument-hint: "[title]"
---

Create an Azure DevOps pull request for the current branch against master.

Requires the `az` CLI with the `azure-devops` extension, and prior auth via `az login` (AAD/MSA) or `az devops login` (PAT) against the org.

1. Run `git branch --show-current` to get the current branch name.
2. Run `git log origin/master..HEAD --pretty=format:"%s"` to list commits in this branch.
3. Draft a short PR title and a bullet-point description based on the commits.
   - If $ARGUMENTS is provided, use it as the title.
   - Otherwise infer a concise title from the commit messages.
4. Derive the org/project/repo from the `origin` remote (Azure DevOps SSH URLs look like `git@ssh.dev.azure.com:v3/<org>/<project>/<repo>`):
   ```bash
   REMOTE=$(git remote get-url origin)
   ORG=$(echo "$REMOTE" | sed -E 's#.*ssh\.dev\.azure\.com:v3/([^/]+)/.*#\1#')
   PROJECT=$(echo "$REMOTE" | sed -E 's#.*ssh\.dev\.azure\.com:v3/[^/]+/([^/]+)/.*#\1#')
   REPO=$(basename "$REMOTE")
   ```
5. Run the following to create the PR:
   `az repos pr create --organization "https://dev.azure.com/$ORG" --project "$PROJECT" --repository "$REPO" --source-branch "<branch>" --target-branch master --title "<title>" --description "<description>"`
6. Output the resulting PR URL to the user.
