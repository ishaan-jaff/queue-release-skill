---
name: queue-release
description: >
  Queues a Docker build and deploy GitHub Action for a LiteLLM release branch.
  Looks up the last tag used for the branch, suggests the next tag, confirms
  with the user, then triggers the ghcr_deploy.yml workflow.
license: MIT
compatibility: Requires gh (GitHub CLI) authenticated against BerriAI/litellm.
metadata:
  author: ishaan-jaff
  version: "1.0"
allowed-tools: Bash(gh:*) Bash(git:*)
---

# Queue Release

Trigger the LiteLLM Docker build and publish workflow for a branch.

## Inputs

- **branch** (optional): The branch to build from. Defaults to the current branch.

## Instructions

### 1. Resolve the branch

If no branch was provided, use the current branch:

```bash
git rev-parse --abbrev-ref HEAD
```

### 2. Get the HEAD commit hash of the branch

```bash
git rev-parse origin/<branch>
```

If the branch is not yet fetched:

```bash
git fetch origin <branch>
git rev-parse origin/<branch>
```

### 3. Find the last tag used for this branch

Check the most recent successful workflow run on this branch to find the tag that was used:

```bash
gh run list --workflow ghcr_deploy.yml --repo BerriAI/litellm --limit 20 --json headBranch,databaseId,createdAt \
  | python3 -c "import json,sys; runs=json.load(sys.stdin); [print(r['databaseId'], r['createdAt']) for r in runs if r['headBranch'] == '<branch>']"
```

Then fetch the tag from that run's log:

```bash
gh run view <run_id> --repo BerriAI/litellm --log 2>&1 | grep "Tag:" | head -3
```

### 4. Suggest the next tag

Parse the last tag and increment appropriately:

- `v1.81.6.rc.5` → suggest `v1.81.6.rc.6`
- `v1.81.6.patch1` → suggest `v1.81.6.patch2`
- If no previous run found on this branch, ask the user to provide a tag.

### 5. Confirm with the user

**Always stop and confirm before triggering.** Present a summary table and wait for explicit approval:

```
About to trigger Docker build:

  Workflow:      Build, Publish LiteLLM Docker Image. New Release
  Branch:        <branch>
  Tag:           <suggested_tag>      ← is this correct?
  Release type:  dev
  Commit hash:   <full_sha>

Confirm? (yes / provide a different tag)
```

Do not proceed until the user confirms or corrects the tag.

### 6. Trigger the workflow

```bash
gh workflow run ghcr_deploy.yml \
  --repo BerriAI/litellm \
  --ref <branch> \
  --field tag="<tag>" \
  --field release_type="dev" \
  --field commit_hash="<full_sha>"
```

### 7. Verify it queued

```bash
gh run list --workflow ghcr_deploy.yml --repo BerriAI/litellm --limit 3
```

Confirm the new run shows `queued` status with the correct branch name.

## Output format

```
Queued Docker build:

  Run ID:        22511209499
  Branch:        litellm_1_81_6.patch1
  Tag:           v1.81.6.rc.6
  Release type:  dev
  Commit:        539e9b95244d8f8903eb5cc04d431ba04572667a

Monitor: https://github.com/BerriAI/litellm/actions/runs/22511209499
```

## Rules

- **Always use `release_type=dev`** — never prompt the user for this, it is always `dev`.
- **Always confirm the tag with the user before triggering** — never auto-trigger without explicit approval.
- **Always show the branch name** in the confirmation and output so the user can verify the right branch is being built.
- If the workflow trigger produces no output, verify it queued with `gh run list` before reporting success.
