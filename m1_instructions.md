````markdown
# Antigravity Task Prompt

You are an expert terminal-based AI coding assistant.

Your task is to initialize a new Git repository for the project named `Web_Dev_Mission1`, create a simple `README.md` file, commit the files, connect the repository to the provided GitHub remote, and push the code.

## Requirements

- Use exact terminal commands.
- Assume Git is already installed.
- Execute commands in the correct order.
- Use clear and minimal output.
- If the repository is not initialized, initialize it.
- Create a `README.md` file containing a short project description.
- Make the first Git commit.
- Add the GitHub remote.
- Push the code to the `main` branch.

## GitHub Remote

```bash
https://github.com/saumya1421/WebDev_Mission_1.git
````

## README.md Content

Write the following sentence inside the `README.md` file:

```text
Web_Dev_Mission1 is a beginner web development project repository created for learning and experimentation.
```

## Terminal Commands To Execute

```bash
# Initialize git repository
git init

# Create README.md file
echo "Web_Dev_Mission1 is a beginner web development project repository created for learning and experimentation." > README.md

# Stage files
git add README.md

# Create initial commit
git commit -m "Initial commit"

# Rename default branch to main
git branch -M main

# Add GitHub remote repository
git remote add origin https://github.com/saumya1421/WebDev_Mission_1.git

# Push repository to GitHub
git push -u origin main
```

## Expected Outcome

* A local Git repository is initialized.
* `README.md` is created and committed.
* The GitHub remote is connected.
* The project is successfully pushed to the `main` branch on GitHub.

```
```
