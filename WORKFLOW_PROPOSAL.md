# GitHub Auto-Merge Workflow Proposal

## Overview
Proposing to implement an automated PR merge workflow that will:
- Auto-merge PRs after receiving required approvals
- Automatically delete feature branches after merge
- Use squash merge to keep history clean

## How It Works
1. Developer creates PR from feature branch (e.g., `stage-dev`, `pr-approval`) to `main`
2. Team lead reviews and approves the PR
3. Workflow automatically merges and deletes the feature branch
4. Adds comment confirming the auto-merge

## Current Configuration
- **Trigger**: When PR review is submitted with "approved" status
- **Required Approvals**: 1 (configurable)
- **Merge Method**: Squash merge
- **Branch Cleanup**: Automatic deletion after merge

## Benefits
- Reduces manual merge steps
- Ensures consistent merge process
- Automatic branch cleanup
- Clear audit trail with comments

## Repository Settings Required
The workflow will attempt automatic setup, but may require manual configuration:

### Branch Protection Rules (for `main` branch):
- ✅ Require pull request before merging
- ✅ Require approvals (1)
- ✅ Dismiss stale reviews when new commits are pushed
- ✅ Include administrators in restrictions

### Repository Settings:
- ✅ Allow squash merging
- ❌ Allow merge commits
- ❌ Allow rebase merging  
- ✅ Automatically delete head branches

## Security Considerations
- Workflow only runs on approved PRs
- Maintains all existing review requirements
- No bypass of branch protection rules
- Full audit trail maintained

## Files to be Added
- `.github/workflows/pr-auto-merge.yml` - The workflow file

## Team Lead Approval Required
Please review and approve before implementation:
- [ ] Workflow logic and triggers
- [ ] Required approval count (currently set to 1)
- [ ] Branch protection settings
- [ ] Repository merge settings

## Questions for Discussion
1. Should we require 1 or 2 approvals for auto-merge?
2. Any specific branches that should be excluded?
3. Any additional checks needed before auto-merge?
4. Preferred merge method (squash/merge/rebase)?

---
**Next Steps**: After approval, run the workflow setup and configure repository settings as needed.