# Phần 6: Troubleshooting & Tips

## 📚 Mục lục
1. [Các lỗi thường gặp](#các-lỗi-thường-gặp)
2. [Undo Mistakes](#undo-mistakes)
3. [Merge Conflicts Deep Dive](#merge-conflicts-deep-dive)
4. [Performance Issues](#performance-issues)
5. [Git Aliases](#git-aliases)
6. [Pro Tips](#pro-tips)
7. [Debugging Git](#debugging-git)
8. [Cheat Sheet](#cheat-sheet)

## Các lỗi thường gặp

### 1. "fatal: not a git repository"

**Nguyên nhân:** Chạy lệnh Git ngoài Git repository

**Giải pháp:**
```bash
# Kiểm tra có phải Git repo không
git status

# Nếu không, init hoặc cd vào đúng folder
git init
# hoặc
cd /path/to/git/repo
```

### 2. "fatal: refusing to merge unrelated histories"

**Nguyên nhân:** Merge 2 repos không có lịch sử chung

**Giải pháp:**
```bash
# Cho phép merge unrelated histories
git pull origin main --allow-unrelated-histories

# Hoặc khi merge
git merge branch-name --allow-unrelated-histories
```

**Khi nào xảy ra:**
- Pull từ một repo hoàn toàn mới
- Merge repo được tạo riêng biệt

### 3. "error: failed to push some refs"

**Nguyên nhân:** Remote có commits mà local chưa có

**Giải pháp:**
```bash
# Option 1: Pull trước
git pull origin main
# Giải quyết conflicts nếu có
git push origin main

# Option 2: Rebase trước (lịch sử sạch hơn)
git pull --rebase origin main
git push origin main

# Option 3: Force push (NGUY HIỂM - chỉ dùng khi chắc chắn)
git push --force-with-lease origin main
```

### 4. "Your branch is ahead/behind 'origin/main'"

**Ahead (local có commits mà remote chưa có):**
```bash
git push origin main
```

**Behind (remote có commits mà local chưa có):**
```bash
git pull origin main
```

**Diverged (cả 2 đều có commits riêng):**
```bash
# Option 1: Merge
git pull origin main
git push origin main

# Option 2: Rebase
git pull --rebase origin main
git push origin main
```

### 5. "Please commit your changes or stash them"

**Nguyên nhân:** Có thay đổi chưa commit khi checkout branch

**Giải pháp:**
```bash
# Option 1: Commit
git add .
git commit -m "WIP: work in progress"
git checkout other-branch

# Option 2: Stash
git stash
git checkout other-branch
# Làm việc...
git checkout original-branch
git stash pop

# Option 3: Force checkout (mất thay đổi!)
git checkout -f other-branch
```

### 6. "Permission denied (publickey)"

**Nguyên nhân:** SSH key chưa setup hoặc sai

**Giải pháp:**
```bash
# 1. Tạo SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. Copy public key
cat ~/.ssh/id_ed25519.pub

# 3. Thêm vào GitHub
# Settings → SSH and GPG keys → New SSH key

# 4. Test connection
ssh -T git@github.com

# Hoặc dùng HTTPS thay vì SSH
git remote set-url origin https://github.com/username/repo.git
```

### 7. "fatal: Could not read from remote repository"

**Giải pháp:**
```bash
# Kiểm tra remote URL
git remote -v

# Sửa URL nếu sai
git remote set-url origin https://github.com/username/repo.git

# Hoặc với SSH
git remote set-url origin git@github.com:username/repo.git

# Kiểm tra permissions
# Đảm bảo bạn có quyền access repository
```

### 8. "error: pathspec '...' did not match any file(s)"

**Nguyên nhân:** File/branch không tồn tại

**Giải pháp:**
```bash
# Kiểm tra branches
git branch -a

# Kiểm tra files
ls
git status

# Đảm bảo spelling đúng
git checkout feature/my-feature  # không phải feature/my-featur
```

### 9. "detached HEAD state"

**Nguyên nhân:** Checkout một commit/tag cụ thể

**Hiện tượng:**
```bash
git checkout abc1234
# You are in 'detached HEAD' state...
```

**Giải pháp:**
```bash
# Option 1: Tạo branch từ đây
git checkout -b new-branch-name

# Option 2: Quay lại branch
git checkout main

# Option 3: Discard changes và quay lại
git checkout -f main
```

### 10. "LF will be replaced by CRLF" (Windows)

**Nguyên nhân:** Line ending differences giữa OS

**Giải pháp:**
```bash
# Windows - auto convert
git config --global core.autocrlf true

# macOS/Linux - input only
git config --global core.autocrlf input

# Tắt cảnh báo (không khuyến nghị)
git config --global core.safecrlf false
```

## Undo Mistakes

### Undo unstaged changes:

```bash
# Undo thay đổi một file
git checkout -- filename.txt
# hoặc (Git 2.23+)
git restore filename.txt

# Undo tất cả thay đổi
git checkout -- .
git restore .
```

### Undo staged changes (git add):

```bash
# Unstage một file
git reset HEAD filename.txt
# hoặc
git restore --staged filename.txt

# Unstage tất cả
git reset HEAD
```

### Undo last commit (giữ thay đổi):

```bash
# Soft reset - giữ thay đổi trong staging
git reset --soft HEAD~1

# Mixed reset - giữ thay đổi trong working directory
git reset HEAD~1
```

### Undo last commit (xóa thay đổi):

```bash
# Hard reset - XÓA thay đổi (CẨNTHẬN!)
git reset --hard HEAD~1

# Khôi phục nếu nhầm (trong vài ngày)
git reflog
git reset --hard abc1234
```

### Undo commit đã push:

```bash
# Revert (tạo commit mới - an toàn)
git revert HEAD
git push

# Reset và force push (NGUY HIỂM cho shared branches!)
git reset --hard HEAD~1
git push --force-with-lease
```

### Undo merge:

```bash
# Nếu chưa push
git reset --hard HEAD~1

# Nếu đã push (tạo commit revert)
git revert -m 1 <merge-commit-hash>
```

### Sửa commit message cuối:

```bash
# Chưa push
git commit --amend -m "New commit message"

# Đã push (cần force push)
git commit --amend -m "New message"
git push --force-with-lease
```

### Thêm files vào commit cuối:

```bash
# Thêm files quên
git add forgotten-file.txt
git commit --amend --no-edit
```

### Undo n commits cuối:

```bash
# Giữ thay đổi
git reset HEAD~3

# Xóa thay đổi
git reset --hard HEAD~3
```

## Merge Conflicts Deep Dive

### Tại sao có conflicts?

```
main:    A --- B --- C (sửa line 10)
              \
feature:       D --- E (sửa line 10)

→ Git không biết giữ thay đổi nào
```

### Anatomy of a conflict:

```javascript
function hello(name) {
<<<<<<< HEAD (main)
    console.log("Hello, " + name);
=======
    console.log(`Hi, ${name}!`);
>>>>>>> feature/greeting
}
```

**Giải thích:**
- `<<<<<<< HEAD`: Bắt đầu thay đổi từ branch hiện tại
- `=======`: Phân cách
- `>>>>>>> feature/greeting`: Kết thúc thay đổi từ branch merge vào

### Strategies giải quyết:

#### 1. Chọn một bên:

```bash
# Chọn "ours" (current branch)
git checkout --ours conflicted-file.txt
git add conflicted-file.txt

# Chọn "theirs" (merging branch)
git checkout --theirs conflicted-file.txt
git add conflicted-file.txt
```

#### 2. Kết hợp cả hai:

```javascript
// Manually edit
function hello(name) {
    console.log(`Hello, ${name}!`);  // Kết hợp: "Hello" + template literal
}
```

#### 3. Viết lại hoàn toàn:

```javascript
function hello(name) {
    return `Welcome, ${name}!`;  // Approach mới hoàn toàn
}
```

### Tools giải quyết conflicts:

#### VS Code (recommended):

```
1. Mở file conflict trong VS Code
2. Thấy buttons: "Accept Current Change" | "Accept Incoming Change" | "Accept Both Changes"
3. Click button hoặc edit manually
4. Save file
5. Stage và commit
```

#### Git mergetool:

```bash
# Mở mergetool
git mergetool

# Config mergetool (VS Code)
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Config mergetool (vimdiff)
git config --global merge.tool vimdiff
```

#### Command line:

```bash
# Xem conflicts
git diff --name-only --diff-filter=U

# Xem full diff
git diff
```

### Tránh conflicts:

1. **Pull thường xuyên**
```bash
git pull origin main  # Mỗi ngày
```

2. **Small, frequent commits**
```bash
git commit -am "Small change"  # Thường xuyên
```

3. **Communicate với team**
- "Tôi đang sửa file X"
- "PR của tôi sẽ thay đổi file Y"

4. **Rebase thay vì merge (cho feature branches)**
```bash
git checkout feature
git rebase main  # Giải quyết conflicts sớm
```

## Performance Issues

### Large repository chậm:

```bash
# 1. Shallow clone
git clone --depth 1 https://github.com/user/large-repo.git

# 2. Sparse checkout
git clone --no-checkout https://github.com/user/monorepo.git
cd monorepo
git sparse-checkout init --cone
git sparse-checkout set path/to/needed/folder
git checkout main

# 3. Partial clone
git clone --filter=blob:none https://github.com/user/repo.git

# 4. Git LFS for large files
git lfs install
git lfs track "*.psd"
```

### Git commands chậm:

```bash
# Cleanup và optimize
git gc --aggressive --prune=now

# Repack
git repack -a -d --depth=250 --window=250

# Prune old objects
git prune
```

### Tìm files lớn:

```bash
# Find largest files in history
git rev-list --objects --all |
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' |
  sed -n 's/^blob //p' |
  sort --numeric-sort --key=2 |
  tail -n 10 |
  numfmt --field=2 --to=iec-i --suffix=B --padding=7 --round=nearest
```

### Reduce repository size:

```bash
# Remove large file from history (CẨNTHẬN!)
git filter-repo --path large-file.zip --invert-paths

# Hoặc dùng BFG Repo-Cleaner
java -jar bfg.jar --delete-files large-file.zip
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

## Git Aliases

### Setup useful aliases:

```bash
# Status
git config --global alias.st status
git config --global alias.s 'status -sb'

# Log
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.ll "log --oneline --graph --all -10"
git config --global alias.hist "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"

# Branch
git config --global alias.br branch
git config --global alias.co checkout
git config --global alias.cob 'checkout -b'

# Commit
git config --global alias.ci commit
git config --global alias.cm 'commit -m'
git config --global alias.ca 'commit --amend'
git config --global alias.cane 'commit --amend --no-edit'

# Diff
git config --global alias.d diff
git config --global alias.ds 'diff --staged'

# Remote
git config --global alias.pl pull
git config --global alias.ps push
git config --global alias.pf 'push --force-with-lease'

# Stash
git config --global alias.sl 'stash list'
git config --global alias.sp 'stash pop'
git config --global alias.ss 'stash save'

# Undo
git config --global alias.undo 'reset HEAD~1'
git config --global alias.unstage 'reset HEAD --'

# Utils
git config --global alias.aliases "config --get-regexp '^alias\.'"
git config --global alias.amend 'commit --amend --no-edit'
git config --global alias.uncommit 'reset --soft HEAD~1'
git config --global alias.recommit 'commit --amend --no-edit'

# Complex aliases
git config --global alias.cleanup "!git branch --merged | grep -v '\\*\\|main\\|develop' | xargs -n 1 git branch -d"
git config --global alias.contributors 'shortlog -sn'
git config --global alias.today 'log --since=midnight --author="$(git config user.name)" --oneline'
```

### Sử dụng aliases:

```bash
# Thay vì
git status
git checkout -b feature/new

# Dùng
git st
git cob feature/new

# Xem tất cả aliases
git aliases
```

## Pro Tips

### 1. Git Auto-completion:

**Bash:**
```bash
# Download git-completion
curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash -o ~/.git-completion.bash

# Add to ~/.bashrc
echo "source ~/.git-completion.bash" >> ~/.bashrc
source ~/.bashrc

# Now you can:
git che<TAB>  # → git checkout
```

**Zsh:**
```bash
# Usually built-in
# Add to ~/.zshrc
autoload -Uz compinit && compinit
```

### 2. Git Prompt:

**Bash:**
```bash
# Add to ~/.bashrc
parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
export PS1="\u@\h \[\e[32m\]\w \[\e[91m\]\$(parse_git_branch)\[\e[00m\]$ "
```

**Result:**
```
user@host ~/project (main)$
user@host ~/project (feature/login)$
```

### 3. Sempre saudar commits:

```bash
# Show branch in prompt
git config --global core.pager 'less -RFX'

# Always show status
git config --global status.showStash true
git config --global status.showUntrackedFiles all
```

### 4. Useful commands:

```bash
# Xem files thay đổi trong commit
git show <commit-hash> --name-only

# Xem ai commit file cuối cùng
git log -1 --pretty=format:'%an <%ae>' -- filename.txt

# Tìm commit chứa string
git log -S "search string" --source --all

# Xem file ở commit cũ
git show <commit>:path/to/file

# Count commits
git rev-list --count HEAD

# List files in commit
git diff-tree --no-commit-id --name-only -r <commit>

# Xem commits chưa push
git log origin/main..HEAD

# Xem commits chưa pull
git log HEAD..origin/main
```

### 5. Grep trong Git:

```bash
# Search trong working directory
git grep "search term"

# Search trong một commit
git grep "search term" <commit>

# Search và show line numbers
git grep -n "search term"

# Search case-insensitive
git grep -i "search term"
```

### 6. Archive repository:

```bash
# Tạo zip của branch
git archive --format=zip --output=project.zip main

# Tạo tarball
git archive --format=tar.gz --output=project.tar.gz main

# Archive một folder cụ thể
git archive --format=zip --output=src.zip main src/
```

### 7. Create patches:

```bash
# Tạo patch cho commit
git format-patch -1 <commit>

# Tạo patch cho nhiều commits
git format-patch HEAD~3

# Apply patch
git apply patch-file.patch

# Apply patch as commit
git am patch-file.patch
```

## Debugging Git

### Git Debug mode:

```bash
# Enable verbose output
GIT_TRACE=1 git command
GIT_CURL_VERBOSE=1 git command

# Example
GIT_TRACE=1 git pull origin main
```

### Verify repository integrity:

```bash
# Check repository for corruption
git fsck

# More thorough check
git fsck --full

# Recover corrupted repository
git reflog
git fsck --lost-found
```

### Network debugging:

```bash
# Verbose fetch
GIT_CURL_VERBOSE=1 git fetch origin

# SSH debugging
GIT_SSH_COMMAND="ssh -vvv" git pull
```

## Cheat Sheet

### Setup & Config
```bash
git config --global user.name "Name"          # Set name
git config --global user.email "email"        # Set email
git config --list                             # Show config
git init                                       # Initialize repo
```

### Basic Operations
```bash
git status                                     # Check status
git add <file>                                # Stage file
git add .                                      # Stage all
git commit -m "message"                       # Commit
git push                                       # Push to remote
git pull                                       # Pull from remote
git clone <url>                               # Clone repo
```

### Branching
```bash
git branch                                     # List branches
git branch <name>                             # Create branch
git checkout <name>                           # Switch branch
git checkout -b <name>                        # Create & switch
git merge <branch>                            # Merge branch
git branch -d <name>                          # Delete branch
```

### Undoing
```bash
git restore <file>                            # Discard changes
git restore --staged <file>                   # Unstage
git reset HEAD~1                              # Undo commit (keep changes)
git reset --hard HEAD~1                       # Undo commit (discard)
git revert <commit>                           # Revert commit
git reflog                                     # View reflog
```

### Viewing History
```bash
git log                                        # View commits
git log --oneline                             # Compact log
git log --graph --all                         # Graph view
git diff                                       # View changes
git diff --staged                             # View staged changes
git show <commit>                             # View commit
```

### Remote
```bash
git remote -v                                  # List remotes
git remote add <name> <url>                   # Add remote
git fetch <remote>                            # Fetch changes
git pull <remote> <branch>                    # Pull changes
git push <remote> <branch>                    # Push changes
git push -u origin <branch>                   # Push & set upstream
```

### Stashing
```bash
git stash                                      # Stash changes
git stash list                                # List stashes
git stash pop                                 # Apply & remove stash
git stash apply                               # Apply stash
git stash drop                                # Remove stash
```

### Advanced
```bash
git rebase <branch>                           # Rebase
git rebase -i HEAD~n                          # Interactive rebase
git cherry-pick <commit>                      # Cherry-pick
git tag <name>                                # Create tag
git tag -a <name> -m "msg"                    # Annotated tag
git bisect start                              # Start bisect
```

### Aliases (Examples)
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm 'commit -m'
git config --global alias.lg 'log --oneline --graph --all'
```

## Tổng kết

### Bạn đã học được:

✅ **Phần 1:** Cơ bản Git & GitHub
✅ **Phần 2:** Branching & Merging
✅ **Phần 3:** Collaboration & Pull Requests
✅ **Phần 4:** Advanced Techniques (rebase, cherry-pick, stash, etc.)
✅ **Phần 5:** Workflows & Best Practices
✅ **Phần 6:** Troubleshooting & Tips

### Roadmap tiếp theo:

1. **Practice, practice, practice!**
   - Tạo projects thực tế
   - Contribute vào open source
   - Làm việc với team

2. **Deep dive topics:**
   - GitHub Actions advanced
   - Git internals
   - Custom Git hooks
   - Git at scale

3. **Tài liệu tham khảo:**
   - [Pro Git Book](https://git-scm.com/book)
   - [GitHub Learning Lab](https://lab.github.com/)
   - [Git documentation](https://git-scm.com/doc)

### Remember:

- Git là công cụ, không phải mục đích
- Commit nhỏ, thường xuyên
- Communicate với team
- Đừng sợ làm sai - hầu hết đều có thể undo
- Khi nghi ngờ: commit trước, thử sau

## Checklist hoàn thành Cookbook

Bạn đã MASTER GitHub khi có thể:

- [ ] Tự tin setup và config Git
- [ ] Thực hiện basic workflow (add, commit, push, pull)
- [ ] Tạo, merge, và xóa branches
- [ ] Giải quyết merge conflicts
- [ ] Tạo và review Pull Requests
- [ ] Sử dụng rebase, stash, cherry-pick
- [ ] Khôi phục từ mistakes với reflog
- [ ] Áp dụng Git Flow hoặc GitHub Flow
- [ ] Viết commit messages chuẩn
- [ ] Setup CI/CD với GitHub Actions
- [ ] Debug và fix Git issues
- [ ] Sử dụng Git aliases và pro tips

---

**🎉 CHÚC MỪNG!** Bạn đã hoàn thành GitHub Cookbook!

Giờ đây bạn có thể tự tin sử dụng Git và GitHub như một professional developer.

**Next steps:**
- Apply kiến thức vào dự án thực tế
- Contribute vào open source
- Share kiến thức với người khác
- Keep learning và practicing!

**Good luck và happy coding! 🚀**
