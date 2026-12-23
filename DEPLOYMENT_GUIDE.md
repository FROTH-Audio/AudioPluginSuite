# GitHub Infrastructure Deployment Guide

This guide walks you through deploying the GitHub infrastructure files for AudioPluginSuite.

## Prerequisites

- Access to the repository: https://github.com/FROTH-Audio/AudioPluginSuite
- Git installed and configured
- (Optional) GitHub CLI (`gh`) installed

## Method 1: Using Git CLI (Recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/FROTH-Audio/AudioPluginSuite.git
cd AudioPluginSuite
```

### Step 2: Create Required Directories

```bash
mkdir -p .github/ISSUE_TEMPLATE
```

### Step 3: Copy Files

Copy the files from your scratch directory to the repository:

```bash
# Issue templates
cp cache/scratch/bug_report.md .github/ISSUE_TEMPLATE/
cp cache/scratch/feature_request.md .github/ISSUE_TEMPLATE/
cp cache/scratch/preset_request.md .github/ISSUE_TEMPLATE/

# PR template
cp cache/scratch/pr_template.md .github/PULL_REQUEST_TEMPLATE.md

# Root level files
cp cache/scratch/CONTRIBUTING.md .
```

### Step 4: Commit and Push

```bash
git add .
git commit -m "chore: add GitHub community infrastructure

- Add issue templates (bug, feature, preset requests)
- Add PR template
- Add CONTRIBUTING.md with preset submission guidelines
- Add README badges section with trust signals"
git push origin main
```

## Method 2: Using GitHub Web UI

1. Navigate to https://github.com/FROTH-Audio/AudioPluginSuite
2. Click "Code" → Copy the clone URL
3. Clone using Git or GitHub Desktop
4. Follow Steps 2-4 from Method 1

## Method 3: Using GitHub CLI

```bash
# Authenticate (if not already)
gh auth login

# Clone if not already cloned
gh repo clone FROTH-Audio/AudioPluginSuite

# Navigate and copy files
cd AudioPluginSuite
mkdir -p .github/ISSUE_TEMPLATE
cp ../path/to/scratch/bug_report.md .github/ISSUE_TEMPLATE/
cp ../path/to/scratch/feature_request.md .github/ISSUE_TEMPLATE/
cp ../path/to/scratch/preset_request.md .github/ISSUE_TEMPLATE/
cp ../path/to/scratch/pr_template.md .github/PULL_REQUEST_TEMPLATE.md
cp ../path/to/scratch/CONTRIBUTING.md .

# Commit and push
gh pr create --title "chore: add GitHub community infrastructure" \
  --body "Add issue templates, PR template, CONTRIBUTING.md, and README badges"
```

## Post-Deployment: Setting Up Discussions

After pushing the files:

1. Navigate to https://github.com/FROTH-Audio/AudioPluginSuite/discussions
2. Click "New discussion" → "Create a category"
3. Create the 4 categories as documented in `DISCUSSIONS_CONFIG.md`
4. Post the welcome message from `WELCOME_DISCUSSION.md` in the Developer Chat category

## Verification

After deployment, verify:
- [ ] Issue templates appear when creating new issues
- [ ] PR template appears when creating new PRs
- [ ] CONTRIBUTING.md is visible in the repository root
- [ ] README badges are displaying correctly
- [ ] Discussion categories are created

## Next Steps

Once infrastructure is deployed:
1. Update the main README.md with the badges section
2. Launch the Twitter/Reddit promotion campaign
3. Monitor community engagement in Discussions