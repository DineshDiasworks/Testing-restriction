# 🛡️ Simple Branch Protection

**One workflow. Zero configuration. Maximum protection.**

## ⚡ Zero-Configuration Setup (30 seconds)

### 1. Copy & Push
```bash
# Copy workflow file and push to main
git add .github/workflows/pr-auto-merge.yml
git commit -m "Add PR auto-merge with branch protection"
git push origin main
```

### 2. Done! 🎉
**Everything else is automatic:**
- ✅ Branch protection configured
- ✅ Repository settings updated
- ✅ Setup report created
- ✅ Ready to use immediately

## 🚀 How It Works

| Action | Result |
|--------|--------|
| Direct push to main | ❌ **Blocked (everyone must use PRs)** |
| Anyone creates PR | ✅ **Allowed** |
| Admin approval | ✅ **Counts towards requirement** |
| Team member approval | ✅ **Counts towards requirement** |
| 2nd approval (from anyone) | 🚀 **Auto-merge + delete branch** |

## 👥 Developer Workflow

```bash
# 1. Create feature branch
git checkout -b feature/my-feature

# 2. Make changes and push
git add .
git commit -m "Add feature"
git push origin feature/my-feature

# 3. Create PR on GitHub
# 4. Get 2 approvals from anyone (including admins) → Automatic merge!
```

## 🔧 Features

- **Auto-merge** when 2 approvals received
- **Auto-delete** merged branches
- **Status comments** on approval progress
- **Squash merge** for clean history
- **Zero configuration** - uses GitHub's built-in token

## 📋 Requirements

- GitHub repository with Actions enabled
- Branch protection rules configured (see setup above)
- Team members with write access to approve PRs

## 🎯 Perfect For

- **Any team size** - scales automatically
- **Any project type** - language agnostic
- **Any experience level** - simple to understand
- **Any workflow** - minimal and non-intrusive

---

**That's it!** Simple, effective branch protection in under 50 lines of code.