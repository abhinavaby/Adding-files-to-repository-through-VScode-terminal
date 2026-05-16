# Git Cheat Sheet: Uploading local files from VS Code to GitHub

Follow these steps in your local terminal to initialize Git and push your project files to this remote repository.

## Installation & Setup Prerequisites
1. Download and install [Git](https://git-scm.com).
2. Create a [GitHub](https://github.com) account.
3. Create a new, empty repository on GitHub.

---

## Step-by-Step Terminal Instructions

Open the VS Code integrated terminal (`Ctrl + \``) and run the following commands sequentially:

```bash
# 1. Initialize your local project directory as a Git repository
git init

# 2. Stage all project files for the first commit
git add .

# 3. Commit the staged files with a descriptive message
git commit -m "Initial commit - uploading project files"

# 4. Rename your default branch to 'main'
git branch -M main

# 5. Link your local repository to your remote GitHub repository
# (Replace 'YOUR_USERNAME' and 'YOUR_REPO_NAME' with your actual GitHub details)
git remote add origin https://github.com

# 6. Push your local code up to your remote GitHub repository
git push -u origin main
```

> **Note:** If prompted during the final push, follow the screen instructions to authenticate via your web browser or enter a personal access token.
