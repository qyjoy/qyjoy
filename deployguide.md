<!-- Language Switcher -->
<p align="center">
  <a href="deployguide.md"><strong>English</strong></a> |
  <a href="deployguide_zh.md"><strong>简体中文</strong></a> |
  <a href="deployguide_ru.md"><strong>Русский</strong></a>
</p>

---

# GitHub Profile Deployment Guide

This repository (`qyjoy/qyjoy`) is a **GitHub Profile Repository** — a special repository that automatically renders its `README.md` on your GitHub profile page. It uses **GitHub Actions** to automatically generate and update dynamic visualizations (metrics, 3D contribution graphs, snake animations) on a schedule.

> **Credit**: This repository is based on the GitHub profile template by [BEPb](https://github.com/BEPb/BEPb) ([github.com/BEPb/BEPb](https://github.com/BEPb/BEPb)).

## 📋 Overview

| Workflow | Purpose | Schedule | Output |
|----------|---------|----------|--------|
| **Metrics** | Generates comprehensive GitHub stats SVG | Daily (00:00 UTC) | `github-metrics.svg` |
| **3D Contrib** | Generates 3D contribution heatmap SVGs | Daily (18:00 UTC) | `profile-3d-contrib/*.svg` |
| **Grid Snake** | Generates snake-eating-contributions animation | Every 12 hours | `output` branch SVGs |

---

## 🚀 Quick Start (Deploy Your Own)

### 1. Create the Repository

Create a new **public** repository named exactly as your GitHub username (e.g., `yourusername/yourusername`).

> ⚠️ **Important**: The repository name **must match your GitHub username** for the profile README to appear on your profile page.

### 2. Copy the Workflow Files

Copy the `.github/workflows/` directory from this repository to your new repository:

```
your-repo/
├── .github/
│   └── workflows/
│       ├── Metrics.yml
│       ├── profile-3d.yml
│       └── grid-snake.yml
├── README.md
└── (other assets)
```

### 3. Configure Required Secrets

Go to **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret Name | Required | Description |
|-------------|----------|-------------|
| `METRICS_TOKEN` | ✅ Yes | A **Personal Access Token (classic)** with `public_repo` scope. Used by `lowlighter/metrics` to fetch your GitHub data. Create one at [github.com/settings/tokens](https://github.com/settings/tokens). |
| `GITHUB_TOKEN` | ❌ No | **Automatically provided** by GitHub Actions. No manual setup needed. |

> 💡 **Tip**: If you want to track private repositories in metrics, add `repo` scope to your `METRICS_TOKEN`.

### 4. Customize the Workflows (Optional)

Edit the workflow files to match your preferences:

#### Metrics.yml
```yaml
# Key customizable options:
user: yourusername                    # Your GitHub username
config_timezone: Asia/Shanghai        # Your timezone
template: classic                     # or "compact", "minimal"
base: header, activity, community, repositories, metadata
plugin_languages: yes                 # Show language stats
plugin_isocalendar: yes               # Show contribution calendar
plugin_habits: yes                    # Show coding habits
```

#### profile-3d.yml
```yaml
env:
  USERNAME: ${{ github.repository_owner }}  # Auto-detects your username
```

#### grid-snake.yml
```yaml
with:
  github_user_name: ${{ github.repository_owner }}
  target_branch: output                   # Branch to push snake SVGs
```

### 5. Create Your README.md

Create a `README.md` in the root. This will be displayed on your profile. Example structure:

```markdown
# Hi, I'm Your Name 👋

![Your Banner](./banner.png)

## About Me
- 🔭 I'm working on...
- 🌱 I'm learning...
- 💬 Ask me about...

## GitHub Stats
![Metrics](./github-metrics.svg)

## 3D Contribution Graph
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)

## Snake Animation
![Snake](https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg)
```

### 6. Enable GitHub Pages (For Snake Animation)

The snake workflow pushes SVGs to the `output` branch. To view them via raw URL:

1. Go to **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **output** / **/ (root)**
4. Save

Now your snake animation is accessible at:
```
https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg
```

### 7. Trigger First Run

Go to **Actions** tab → select each workflow → **Run workflow** → **Run workflow** button.

Or push a commit to trigger the `push` event.

---

## 🔧 Detailed Configuration

### Metrics Action (`lowlighter/metrics`)

Full documentation: [github.com/lowlighter/metrics](https://github.com/lowlighter/metrics)

Key plugins used in this repo:
- `plugin_introduction` — Auto-generates bio from profile
- `plugin_isocalendar` — Yearly contribution calendar
- `plugin_languages` — Language statistics (bytes/percentage)
- `plugin_habits` — Coding habits (time, day, language)
- `plugin_stargazers` — Stargazer charts
- `plugin_topics` — Repository topics as icons
- `plugin_licenses` — License detection

### 3D Contribution Graph (`github-profile-3d-contrib`)

Generates multiple SVG variants in `profile-3d-contrib/`:
- `profile-night-rainbow.svg` — Dark theme with rainbow colors
- `profile-green.svg` / `profile-green-animate.svg` — Classic green
- `profile-season.svg` / `profile-season-animate.svg` — Seasonal themes
- And more...

Reference in README:
```markdown
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)
```

### Snake Animation (`Platane/snk`)

Generates two variants:
- `github-contribution-grid-snake.svg` — Light theme
- `github-contribution-grid-snake-dark.svg` — Dark theme

Pushed to `output` branch automatically.

---

## 🛠 Troubleshooting

| Issue | Solution |
|-------|----------|
| Metrics not updating | Check `METRICS_TOKEN` has `public_repo` scope; verify workflow runs in Actions tab |
| 3D graphs not generating | Ensure workflow has `contents: write` permission (auto-granted with `GITHUB_TOKEN`) |
| Snake animation not visible | Enable GitHub Pages on `output` branch; check raw URL is correct |
| Permission denied on push | Add `permissions: contents: write` to workflow job if needed |
| SVG not rendering in README | Use raw GitHub URLs or relative paths; ensure files exist in repo |

---

## 📁 Repository Structure

```
qyjoy/
├── .github/
│   └── workflows/
│       ├── Metrics.yml           # Daily metrics generation
│       ├── profile-3d.yml        # 3D contribution graphs
│       └── grid-snake.yml        # Snake animation
├── profile-3d-contrib/           # Generated 3D SVGs (committed by workflow)
├── src/
│   └── header_.png               # Profile header image
├── assets/                       # Static assets (badges, icons)
├── github-metrics.svg            # Generated metrics SVG (committed by workflow)
├── README.md                     # Your profile README (displayed on GitHub profile)
├── deployguide.md                # This file (English)
├── deployguide_zh.md             # Chinese version
├── deployguide_ru.md             # Russian version
└── LICENSE                       # MIT License
```

---

## 🔐 Security Notes

- **Never commit tokens** to the repository
- Use **GitHub Secrets** for all sensitive values
- `METRICS_TOKEN` should be a **fine-grained PAT** or **classic PAT** with minimal scopes
- Workflows use `${{ secrets.SECRET_NAME }}` syntax — secrets are never logged

---

## 📚 References

- [GitHub Profile README Guide](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [lowlighter/metrics](https://github.com/lowlighter/metrics) — Metrics generator
- [yoshi389111/github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib) — 3D contribution graph
- [Platane/snk](https://github.com/Platane/snk) — Snake animation
- [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages) — Deploy to GitHub Pages

---

## 📄 License

This deployment guide is part of the qyjoy/qyjoy repository under the **MIT License**.

---

*Generated for qyjoy/qyjoy — Deploy your own GitHub profile with style! 🚀*