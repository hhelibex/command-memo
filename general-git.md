# Gitリポジトリにpushするまで

```sh
# Create https://github.com/hhelibex/command-memo
cd /path/to/your/project
git init --object-format=sha256
git config --local user.name "HHeLiBeX"
git config --local user.email "hhelibex@example.net"
git add .
git commit -m "Initial add command memos"
git branch -M main
git remote add origin https://github.com/hhelibex/command-memo
git pull origin main --allow-unrelated-histories
git push -u origin main
```
