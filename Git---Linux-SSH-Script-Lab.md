## Git
**Commands**
```
git status              # Check status
git add .               # Stage all changes
git commit -m "msg"     # Commit with message
git push                # Push to remote
git pull                # Pull from remote
git log                 # View history
git checkout file       # Restore file
```
**Authentication**

Creating a Classic Token

Log in to GitHub.com
Click your profile picture → Settings
Scroll down and click Developer settings (left sidebar)
Click Personal access tokens → Tokens (classic)
Click Generate new token → Generate new token (classic)
Select repo

When Git prompts for credentials:

- Username: carterHawke-arch
- Password: Paste Personal Access Token

**Configuration**
- set identity
```
git config --global user.name "name"
git config --global user.email "your.email@example.com"
```

## Part 2

<img width="956" height="425" alt="image" src="https://github.com/user-attachments/assets/19f48149-bcf1-437b-a023-64b88c42938c" />

**Generate RSA keypair**

<img width="989" height="632" alt="image" src="https://github.com/user-attachments/assets/93a9f1e1-7cd7-4f46-8c68-f1939e5fb0b5" />

**Script for passwordless user**

https://github.com/carterHawke-arch/sys265-01/blob/main/linux/centos7/secure-ssh.sh