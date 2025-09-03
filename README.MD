
# 🚀 PowerShell & Git Commands Cheatsheet

A quick reference guide for the most commonly used **PowerShell** and **Git** commands.  

---

## ⚡ PowerShell Commands

### 🔹 Basic
| Command | Example / Usage |
|---------|-----------------|
| `cd` or `Set-Location` | `cd "C:/Projects/MyApp"` → Change directory |
| `ls` or `Get-ChildItem` | `ls` → List files & folders in current directory |
| `pwd` or `Get-Location` | `pwd` → Show current directory path |
| `mkdir` | `mkdir "New Folder"` → Create a new directory |
| `rm` or `Remove-Item` | `rm file.txt` → Delete a file <br> `rm -Recurse "OldFolder"` → Delete folder & contents |
| `cp` or `Copy-Item` | `cp file1.txt file2.txt` → Copy file |
| `mv` or `Move-Item` | `mv old.txt new.txt` → Rename or move file |
| `New-Item -ItemType File -Name "file.txt"` | Create a new file |
| `cat file.txt` | View file contents |
| `echo "Hello" > hello.txt` | Write text into a file |
| `cls` or `Clear-Host` | Clear terminal screen |
| `Get-Help <command>` | `Get-Help cd` → Show help for a command |
| `Get-Command` | List all available commands |
| `Get-Process` | Show running processes |
| `Get-Service` | List Windows services |

### 🔹 Advanced
| Command | Example / Usage |
|---------|-----------------|
| `Get-Content` | `Get-Content file.txt` → Read file line by line |
| `Select-String "pattern" file.txt` | Search inside a file (like grep) |
| `Sort-Object` | `ls \| Sort-Object Length` → Sort files by size |
| `Measure-Object` | `Get-Content file.txt \| Measure-Object -Line` → Count lines |
| `Out-File` | `Get-Process \| Out-File processes.txt` → Save output to file |
| `Export-Csv` | `Get-Process \| Export-Csv processes.csv -NoTypeInformation` |
| `Get-History` | Show command history |
| `!!` | Rerun last command |
| `Get-Date` | Show current date and time |
| `Start-Process` | `Start-Process notepad.exe` → Open program |
| `Stop-Process -Name "notepad"` | Kill a running process |

---

## 🌀 Git Commands

### 🔹 Basics
| Command | Example / Usage |
|---------|-----------------|
| `git init` | Initialize a new repo |
| `git clone <url>` | `git clone https://github.com/user/repo.git` → Clone repo |
| `git status` | Show working directory status |
| `git add <file>` | `git add index.html` → Stage a file |
| `git add .` | Stage all changes |
| `git commit -m "message"` | `git commit -m "Initial commit"` → Save staged changes |
| `git log --oneline` | Show compact commit history |
| `git remote -v` | Show linked remote repos |
| `git push origin <branch>` | Push branch to remote repo |
| `git pull origin <branch>` | Pull latest changes from remote |
| `git branch` | List branches |
| `git checkout -b <branch>` | `git checkout -b feature-login` → Create & switch branch |
| `git checkout <branch>` | `git checkout main` → Switch branch |
| `git merge <branch>` | `git merge feature-login` → Merge into current branch |
| `git restore <file>` | `git restore index.html` → Discard local changes |
| `git reset --soft HEAD~1` | Undo last commit but keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit and discard changes |

### 🔹 Advanced
| Command | Example / Usage |
|---------|-----------------|
| `git stash` | Temporarily save uncommitted changes |
| `git stash pop` | Reapply stashed changes |
| `git rebase <branch>` | Reapply commits on top of another branch |
| `git cherry-pick <commit>` | Apply a specific commit from another branch |
| `git revert <commit>` | Undo commit by creating a new opposite commit |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git tag <tagname>` | `git tag v1.0` → Create a tag |
| `git show <commit>` | Show details of a commit |
| `git blame <file>` | Show who last modified each line |
| `git clean -fd` | Remove untracked files & directories |
| `git reflog` | Show history of all branch movements (safety net) |
| `git config --global user.name "Your Name"` | Set Git username |
| `git config --global user.email "you@example.com"` | Set Git email |

---

## ⚠️ Common Issues & Fixes

| Problem | Solution |
|---------|----------|
| Path with spaces | Wrap path in quotes → `cd "C:/My Folder"` |
| Permission denied | Run PowerShell as Administrator |
| Git not found | Ensure Git is installed & added to PATH |
| Wrong commit message | `git commit --amend -m "new message"` |
| Accidentally deleted branch | `git reflog` → find commit → `git checkout -b branch <commit>` |

---

## 📌 Git Workflow (ASCII Diagram)

```diff
✅ git clone URL       → Get repo from remote
        |
        v
🌱 git branch          → List / create branches
🌱 git checkout -b     → Create new branch
        |
        v
✅ git add .           → Stage changes
        |
        v
✅ git commit -m ""    → Commit changes
        |
        v
⬆️ git push origin     → Push branch to remote
        |
        v
⬇️ git pull origin     → Pull latest changes
        |
        v
🔀 git merge branch    → Merge branch into main
````

---

## 🌱 Branching Timeline (ASCII Diagram)

```diff
main:    ✅----✅----✅----------------✅
               \
feature:        🌱----✅----✅----✅
                      \
hotfix:               🔥----✅

Legend:
✅ = commit
🌱 = new feature branch
🔥 = hotfix branch
🔀 = merge action
```

---
---

## 👨‍💻 Credits

Created with ❤️ by **Himanshu Kumar**  

🌐 GitHub: [github.com/himanshu231204](https://github.com/himanshu231204)  
🔗 LinkedIn: [linkedin.com/in/himanshu231204](https://www.linkedin.com/in/himanshu231204)  

If you find this repo helpful, don’t forget to ⭐ star it and contribute! 🚀

