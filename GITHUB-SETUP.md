# GitHub Setup Guide

## Quick Start: Upload to GitHub in 5 Minutes

### Prerequisites
- GitHub account (free at github.com)
- Git installed on your computer
- Terminal/command line access

---

## Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com)
2. Click the **"+"** icon in top right → **"New repository"**
3. Fill in details:
   - **Repository name**: `native-ads-skill` (or your choice)
   - **Description**: "Expert-level native advertising skill for healthcare insurance lead generation"
   - **Public** or **Private**: Your choice (Public recommended for sharing)
   - **DO NOT** initialize with README (we already have one)
4. Click **"Create repository"**

---

## Step 2: Upload Your Skill to GitHub

Open Terminal and navigate to your skill folder:

```bash
cd "/path/to/Native Ads Skill"
```

*Replace `/path/to/` with actual path to this folder*

Initialize Git repository:

```bash
git init
```

Add all files:

```bash
git add .
```

Create first commit:

```bash
git commit -m "Initial commit: Native Ads Expert Skill for Healthcare.com

- Complete native advertising framework
- CY2026 Medicare compliance integration
- Performance benchmarks and KPIs
- Retargeting & nurture strategy
- Emotional storytelling framework
- 50+ headline formulas
- Full funnel examples (ad → advertorial → landing page)
- Expert-reviewed and rated 92+/100"
```

Connect to GitHub (replace `YOUR-USERNAME` and `YOUR-REPO-NAME`):

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

**Done!** Your skill is now on GitHub.

---

## Step 3: Verify Upload

1. Go to `https://github.com/YOUR-USERNAME/YOUR-REPO-NAME`
2. You should see:
   - README.md displaying (with nice formatting)
   - All folders (tools/, templates/, examples/, etc.)
   - License file
   - All documentation

---

## Step 4: Make It Discoverable (Optional)

### Add Topics
On your GitHub repo page:
1. Click **⚙️ (Settings icon)** next to "About"
2. Add topics:
   - `native-advertising`
   - `healthcare-marketing`
   - `medicare`
   - `lead-generation`
   - `copywriting`
   - `compliance`
   - `claude-code`
   - `ai-prompts`
3. Click **"Save changes"**

### Add a Description
In the same "About" section:
- Add the description from your repo creation
- Add website: `https://healthcare.com` (if appropriate)

---

## Step 5: Share Your Skill

Your GitHub URL will be:
```
https://github.com/YOUR-USERNAME/YOUR-REPO-NAME
```

Share it:
- **Healthcare.com team members**: Send link for their Claude Code setup
- **Marketing community**: Post on LinkedIn, Twitter
- **Industry forums**: Digital marketing communities
- **Claude Code community**: Share as example skill

---

## Updating Your Skill Later

When you make changes to the skill:

```bash
# Navigate to skill folder
cd "/path/to/Native Ads Skill"

# Check what changed
git status

# Add changed files
git add .

# Commit with descriptive message
git commit -m "Add new headline variations for ACA campaigns"

# Push to GitHub
git push
```

---

## Common Issues & Solutions

### Issue: "fatal: remote origin already exists"
**Solution:**
```bash
git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
```

### Issue: "Permission denied (publickey)"
**Solution:** Use HTTPS instead of SSH, or set up SSH keys:
1. Follow [GitHub's SSH key guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
2. Or use HTTPS URL (as shown above)

### Issue: Large files won't upload
**Solution:**
- GitHub has 100MB file size limit
- Your skill files are all text/markdown, should be fine
- If you added large PDFs or images, consider compressing or using Git LFS

### Issue: File shows garbled on GitHub
**Solution:**
- Markdown files (.md) should display formatted
- If not, check file encoding (should be UTF-8)
- Rename to ensure .md extension

---

## Making It a Claude Code Skill

For others to use this skill in Claude Code:

### Option 1: Direct Download
Users can:
1. Clone your repo: `git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git`
2. Link to Claude Code: Point Claude Code to the downloaded folder

### Option 2: Claude Code Skill Registry (Future)
- If/when Claude Code adds a skill registry, submit your skill
- For now, share GitHub link directly

---

## Collaboration (If Others Want to Contribute)

### Enable Issues
1. Go to repo **Settings** → **General**
2. Scroll to **Features**
3. Check ✅ **Issues**
4. Others can now report bugs, suggest improvements

### Accept Pull Requests
If someone improves your skill:
1. They fork your repo
2. Make changes in their fork
3. Submit pull request to you
4. You review and merge (or decline)

### Create a CONTRIBUTING.md (Optional)
Explain how others can contribute:
```markdown
# Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-headline-formula`)
3. Commit your changes
4. Push to your fork
5. Create a Pull Request

## What We're Looking For
- New headline formulas that have proven CTR
- Additional compliance edge cases
- Platform-specific optimizations
- Real campaign examples (anonymized)
```

---

## Keeping Your Skill Private

If you DON'T want to make this public:

1. When creating repo, choose **"Private"**
2. Only you (and invited collaborators) can see it
3. Still backed up on GitHub
4. Can make public later if you change your mind

---

## Maintenance Recommendations

**Quarterly Updates:**
- Review compliance documents (CMS updates Medicare rules)
- Update performance benchmarks with your own data
- Add new successful headline/advertorial examples
- Refresh platform-specific guidance (Taboola/Outbrain change features)

**Annual Major Update:**
- Review all content for accuracy
- Update examples with current year
- Incorporate new learnings from campaigns
- Consider releasing as new version (v2.0, etc.)

---

## Resources

- **GitHub Documentation**: [docs.github.com](https://docs.github.com)
- **Markdown Guide**: [markdownguide.org](https://www.markdownguide.org)
- **Git Cheat Sheet**: [education.github.com/git-cheat-sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

Your native ads skill is now version-controlled, backed up, and shareable. Welcome to open-source marketing operations! 🚀
