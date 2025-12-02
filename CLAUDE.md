# CLAUDE.md - AI Assistant Guide for Amornratk Repository

This document provides comprehensive guidance for AI assistants working with this repository. It covers codebase structure, development workflows, and key conventions to follow.

## Repository Overview

**Repository Name:** Amornratk
**Type:** GitHub Profile Repository
**Status:** Active Development
**Current State:** Initial setup phase

This is a personal GitHub profile repository. Following GitHub conventions, the README.md file in this repository will be displayed on the profile page.

## Directory Structure

```
Amornratk/
├── .git/                 # Git version control
├── CLAUDE.md            # This file - AI assistant guide
└── README.md            # Profile README (to be created)
```

### Planned Structure

As the repository grows, typical structure may include:

```
Amornratk/
├── .github/             # GitHub specific files
│   └── workflows/       # GitHub Actions CI/CD
├── docs/                # Additional documentation
├── assets/              # Images, icons, badges
│   ├── images/
│   └── icons/
├── projects/            # Project showcases
└── README.md            # Main profile README
```

## Development Workflow

### Branch Strategy

**Main Branch:** `main` (or `master`)
- Protected branch for stable, reviewed content
- All changes should go through feature branches

**Feature Branches:**
- Format: `claude/claude-md-<session-id>` for AI assistant work
- Format: `feature/<description>` for manual development
- Format: `fix/<description>` for bug fixes

### Git Operations

#### Committing Changes

1. **Stage changes:** `git add <files>`
2. **Commit with descriptive message:**
   ```bash
   git commit -m "$(cat <<'EOF'
   <type>: <short description>

   <optional detailed description>
   EOF
   )"
   ```
3. **Commit message types:**
   - `feat`: New feature or content
   - `fix`: Bug fix or correction
   - `docs`: Documentation updates
   - `style`: Formatting, styling changes
   - `refactor`: Code restructuring
   - `chore`: Maintenance tasks

#### Pushing Changes

```bash
git push -u origin <branch-name>
```

**Important:** For AI assistant branches, the branch name MUST:
- Start with `claude/`
- End with the matching session ID
- Otherwise push will fail with 403 error

**Retry Logic for Network Issues:**
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Applies to both push and fetch/pull operations

#### Fetching/Pulling Updates

```bash
# Fetch specific branch
git fetch origin <branch-name>

# Pull updates
git pull origin <branch-name>
```

### Pull Request Process

1. **Create feature branch** from main
2. **Make changes** with clear, atomic commits
3. **Push to remote** repository
4. **Create pull request** with:
   - Clear title describing the change
   - Summary section with bullet points
   - Test plan or verification steps
5. **Review and merge** after approval

## Key Conventions for AI Assistants

### File Operations

1. **Always read before editing**
   - Use `Read` tool before making any modifications
   - Understand existing code/content structure first

2. **Prefer editing over creating**
   - Modify existing files when possible
   - Only create new files when necessary

3. **Use specialized tools**
   - `Read` for reading files (not `cat`)
   - `Edit` for modifying files (not `sed/awk`)
   - `Write` for creating new files (not `echo >`)
   - `Bash` only for actual terminal operations

### Code Quality Standards

1. **Security First**
   - Avoid command injection vulnerabilities
   - Prevent XSS, SQL injection, and OWASP Top 10 risks
   - Validate input at system boundaries only

2. **Avoid Over-Engineering**
   - Make only requested changes
   - Keep solutions simple and focused
   - Don't add unnecessary features or abstractions
   - Three similar lines > premature abstraction

3. **No Backwards-Compatibility Hacks**
   - Delete unused code completely
   - No `_var` renames for unused variables
   - No `// removed` comments
   - Clean deletions only

### Communication Style

1. **Concise and Clear**
   - Output is displayed in CLI/terminal
   - Use GitHub-flavored markdown
   - No emojis unless explicitly requested
   - Direct, objective technical information

2. **No Unnecessary Praise**
   - Focus on facts and problem-solving
   - Provide objective guidance
   - Respectful correction over false agreement

3. **Code References**
   - Use format: `file_path:line_number`
   - Example: "Error handling in src/utils/process.ts:712"

### Task Management

1. **Use TodoWrite Tool**
   - For multi-step tasks (3+ steps)
   - For non-trivial complex tasks
   - When user provides multiple tasks
   - NOT for single, straightforward tasks

2. **Task States**
   - `pending`: Not yet started
   - `in_progress`: Currently working (ONE at a time)
   - `completed`: Finished successfully

3. **Task Completion Rules**
   - Mark complete IMMEDIATELY after finishing
   - Don't batch completions
   - Only ONE task in_progress at a time
   - Don't mark complete if errors/blockers exist

### Search and Exploration

1. **Use Task Tool for Exploration**
   - Use `subagent_type=Explore` for codebase exploration
   - For questions about code structure
   - When gathering context (not needle queries)

2. **Parallel Tool Calls**
   - Call independent tools in single response
   - Maximize parallel execution when possible
   - Sequential only when dependencies exist

## Profile README Best Practices

When creating/updating the profile README.md:

### Content Sections

1. **Header/Introduction**
   - Brief, engaging introduction
   - Current role or status
   - Key interests or focus areas

2. **Skills & Technologies**
   - Programming languages
   - Frameworks and tools
   - Technologies and platforms

3. **Featured Projects**
   - 3-6 notable projects
   - Brief description for each
   - Links to repositories

4. **GitHub Stats** (optional)
   - Contribution graphs
   - Language statistics
   - Profile badges

5. **Connect**
   - Social media links
   - Professional profiles
   - Contact information

### Markdown Best Practices

1. **Use HTML for Layout**
   - `<div align="center">` for centered content
   - `<img>` tags for precise image control
   - Tables for organized information

2. **Badges and Icons**
   - shields.io for status badges
   - Simple Icons for technology logos
   - GitHub Stats APIs for dynamic stats

3. **Keep It Fresh**
   - Update regularly with new projects
   - Remove outdated information
   - Maintain working links

## Common Tasks

### Creating Profile README

```bash
# Create main profile README
touch README.md

# Edit with your profile content
# Include: intro, skills, projects, contact
```

### Adding Assets

```bash
# Create assets directory
mkdir -p assets/images assets/icons

# Add images (commit with git lfs if large)
git add assets/
git commit -m "feat: add profile assets"
```

### Setting Up GitHub Actions

```bash
# Create workflow directory
mkdir -p .github/workflows

# Add workflow files for automation
# Example: update profile stats, deploy docs
```

## Troubleshooting

### Common Issues

1. **Push fails with 403**
   - Verify branch name starts with `claude/`
   - Check branch name ends with session ID
   - Ensure proper authentication

2. **Network errors during push/pull**
   - Retry with exponential backoff
   - Check internet connectivity
   - Verify remote repository URL

3. **Merge conflicts**
   - Pull latest changes from main
   - Resolve conflicts locally
   - Test before pushing

## Resources

### Documentation
- [GitHub Profile README Guide](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)

### Tools
- [Shields.io](https://shields.io/) - Badges
- [Simple Icons](https://simpleicons.org/) - Brand icons
- [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats) - Dynamic stats

## Version History

- **2025-12-02**: Initial CLAUDE.md creation
  - Established repository structure guidelines
  - Defined development workflows
  - Set AI assistant conventions

---

**Last Updated:** 2025-12-02
**Maintained for:** AI assistants working with this repository
**Format:** GitHub Flavored Markdown
