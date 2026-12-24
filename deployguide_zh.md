<!-- 语言切换器 -->
<p align="center">
  <a href="deployguide.md"><strong>English</strong></a> |
  <a href="deployguide_zh.md"><strong>简体中文</strong></a> |
  <a href="deployguide_ru.md"><strong>Русский</strong></a>
</p>

---

# GitHub 个人主页部署指南

本仓库 (`qyjoy/qyjoy`) 是一个 **GitHub 个人主页仓库** —— 一种特殊的仓库，其 `README.md` 会自动渲染在你的 GitHub 个人主页上。它使用 **GitHub Actions** 按计划自动生成和更新动态可视化内容（统计图表、3D 贡献图、贪吃蛇动画）。

> **致谢**：本仓库基于 [BEPb](https://github.com/BEPb/BEPb) 的 GitHub 个人主页模板 ([github.com/BEPb/BEPb](https://github.com/BEPb/BEPb))。

## 📋 功能概览

| 工作流 | 用途 | 运行计划 | 输出产物 |
|--------|------|----------|----------|
| **Metrics** | 生成全面的 GitHub 统计 SVG | 每日 (00:00 UTC) | `github-metrics.svg` |
| **3D Contrib** | 生成 3D 贡献热力图 SVG | 每日 (18:00 UTC) | `profile-3d-contrib/*.svg` |
| **Grid Snake** | 生成贪吃蛇吃贡献的动画 | 每 12 小时 | `output` 分支 SVG |

---

## 🚀 快速开始（部署你自己的主页）

### 1. 创建仓库

创建一个新的 **公开** 仓库，名称**必须**与你的 GitHub 用户名完全一致（例如 `yourusername/yourusername`）。

> ⚠️ **重要**：仓库名称**必须**与你的 GitHub 用户名一致，这样个人主页 README 才会显示在你的主页上。

### 2. 复制工作流文件

将本仓库的 `.github/workflows/` 目录复制到你的新仓库：

```
your-repo/
├── .github/
│   └── workflows/
│       ├── Metrics.yml
│       ├── profile-3d.yml
│       └── grid-snake.yml
├── README.md
└── (其他资源文件)
```

### 3. 配置必需的 Secrets

前往 **Settings → Secrets and variables → Actions → New repository secret** 添加：

| Secret 名称 | 必需 | 说明 |
|-------------|------|------|
| `METRICS_TOKEN` | ✅ 是 | **Personal Access Token (classic)**，需勾选 `public_repo` 权限。用于 `lowlighter/metrics` 获取你的 GitHub 数据。在 [github.com/settings/tokens](https://github.com/settings/tokens) 创建。 |
| `GITHUB_TOKEN` | 否 | **GitHub Actions 自动提供**，无需手动配置。 |

> 💡 **提示**：如果希望统计私有仓库数据，请给 `METRICS_TOKEN` 添加 `repo` 权限。

### 4. 自定义工作流（可选）

根据需要编辑工作流文件：

#### Metrics.yml
```yaml
# 主要可自定义选项：
user: yourusername                    # 你的 GitHub 用户名
config_timezone: Asia/Shanghai        # 你的时区
template: classic                     # 或 "compact", "minimal"
base: header, activity, community, repositories, metadata
plugin_languages: yes                 # 显示语言统计
plugin_isocalendar: yes               # 显示贡献日历
plugin_habits: yes                    # 显示编程习惯
```

#### profile-3d.yml
```yaml
env:
  USERNAME: ${{ github.repository_owner }}  # 自动检测你的用户名
```

#### grid-snake.yml
```yaml
with:
  github_user_name: ${{ github.repository_owner }}
  target_branch: output                   # 推送贪吃蛇 SVG 的分支
```

### 5. 创建你的 README.md

在仓库根目录创建 `README.md`，它将显示在你的个人主页上。示例结构：

```markdown
# Hi, I'm Your Name 👋

![Your Banner](./banner.png)

## About Me
- 🔭 I'm working on...
- 🌱 I'm learning...
- 💬 Ask me about...

## GitHub Stats
![Metrics](./github-metrics.svg)

## 3D 贡献图
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)

## 贪吃蛇动画
![Snake](https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg)
```

### 6. 启用 GitHub Pages（用于贪吃蛇动画）

贪吃蛇工作流将 SVG 推送到 `output` 分支。要通过原始链接查看：

1. 前往 **Settings → Pages**
2. Source 选择：**Deploy from a branch**
3. Branch 选择：**output** / **/ (root)**
4. 保存

现在你的贪吃蛇动画可通过以下链接访问：
```
https://raw.githubusercontent.com/yourusername/yourusername/output/github-contribution-grid-snake.svg
```

### 7. 触发首次运行

前往 **Actions** 标签页 → 选择每个工作流 → **Run workflow** → 点击 **Run workflow** 按钮。

或者推送一次提交触发 `push` 事件。

---

## 🔧 详细配置说明

### Metrics Action (`lowlighter/metrics`)

完整文档：[github.com/lowlighter/metrics](https://github.com/lowlighter/metrics)

本仓库使用的主要插件：
- `plugin_introduction` — 从个人资料自动生成简介
- `plugin_isocalendar` — 年度贡献日历
- `plugin_languages` — 语言统计（字节数/百分比）
- `plugin_habits` — 编程习惯（时间、日期、语言）
- `plugin_stargazers` — Stargazer 图表
- `plugin_topics` — 仓库主题图标
- `plugin_licenses` — 许可证检测

### 3D 贡献图 (`github-profile-3d-contrib`)

在 `profile-3d-contrib/` 生成多种 SVG 变体：
- `profile-night-rainbow.svg` — 深色主题 + 彩虹配色
- `profile-green.svg` / `profile-green-animate.svg` — 经典绿色
- `profile-season.svg` / `profile-season-animate.svg` — 季节主题
- 等等...

在 README 中引用：
```markdown
![3D Contrib](./profile-3d-contrib/profile-night-rainbow.svg)
```

### 贪吃蛇动画 (`Platane/snk`)

生成两种变体：
- `github-contribution-grid-snake.svg` — 浅色主题
- `github-contribution-grid-snake-dark.svg` — 深色主题

自动推送到 `output` 分支。

---

## 🛠 常见问题排查

| 问题 | 解决方案 |
|------|----------|
| Metrics 不更新 | 检查 `METRICS_TOKEN` 是否有 `public_repo` 权限；在 Actions 标签页查看工作流运行日志 |
| 3D 图表不生成 | 确保工作流有 `contents: write` 权限（`GITHUB_TOKEN` 默认包含） |
| 贪吃蛇动画不显示 | 在 `output` 分支启用 GitHub Pages；检查原始链接是否正确 |
| 推送时权限被拒绝 | 在工作流 job 中添加 `permissions: contents: write` |
| README 中 SVG 不渲染 | 使用 GitHub 原始链接或相对路径；确保文件存在于仓库中 |

---

## 📁 仓库结构

```
qyjoy/
├── .github/
│   └── workflows/
│       ├── Metrics.yml           # 每日指标生成
│       ├── profile-3d.yml        # 3D 贡献图
│       └── grid-snake.yml        # 贪吃蛇动画
├── profile-3d-contrib/           # 生成的 3D SVG（由工作流提交）
├── src/
│   └── header_.png               # 个人主页横幅图
├── assets/                       # 静态资源（徽章、图标）
├── github-metrics.svg            # 生成的指标 SVG（由工作流提交）
├── README.md                     # 你的个人主页 README（显示在 GitHub 主页）
├── deployguide.md                # 本文件（英文版）
├── deployguide_zh.md             # 中文版
├── deployguide_ru.md             # 俄文版
└── LICENSE                       # MIT 许可证
```

---

## 🔐 安全提醒

- **切勿将 Token 提交**到仓库
- 所有敏感值请使用 **GitHub Secrets**
- `METRICS_TOKEN` 建议使用**细粒度 PAT** 或**最小权限的经典 PAT**
- 工作流使用 `${{ secrets.SECRET_NAME }}` 语法 —— Secrets 永远不会出现在日志中

---

## 📚 参考资料

- [GitHub 个人主页 README 指南](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [lowlighter/metrics](https://github.com/lowlighter/metrics) — 指标生成器
- [yoshi389111/github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib) — 3D 贡献图
- [Platane/snk](https://github.com/Platane/snk) — 贪吃蛇动画
- [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages) — 部署到 GitHub Pages

---

## 📄 许可证

本部署指南属于 qyjoy/qyjoy 仓库，遵循 **MIT 许可证**。

---

*为 qyjoy/qyjoy 生成 —— 部署你专属的酷炫 GitHub 个人主页！🚀*