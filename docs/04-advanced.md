# Phần 4: Advanced Git Techniques

## 📚 Mục lục
1. [Git Rebase](#git-rebase)
2. [Interactive Rebase](#interactive-rebase)
3. [Cherry-pick](#cherry-pick)
4. [Git Stash](#git-stash)
5. [Git Tags](#git-tags)
6. [Git Reflog](#git-reflog)
7. [Git Reset vs Revert](#git-reset-vs-revert)
8. [Git Submodules](#git-submodules)
9. [Git Hooks](#git-hooks)
10. [Advanced Diff và Blame](#advanced-diff-và-blame)
11. [Bài tập thực hành](#bài-tập-thực-hành)

## Git Rebase

### Rebase là gì?

**Rebase** là cách "ghi lại lịch sử" bằng cách áp dụng các commits lên một base mới.

### Merge vs Rebase:

#### Merge:
```
main:    A --- B --- C ------- M
              \               /
feature:       D --- E --- F
```

#### Rebase:
```
BEFORE:
main:    A --- B --- C
              \
feature:       D --- E --- F

AFTER rebase:
main:    A --- B --- C
                      \
feature:               D' --- E' --- F'
```

### Cơ bản về Rebase:

```bash
# Trên feature branch
git checkout feature/my-feature

# Rebase lên main
git rebase main

# Nếu có conflicts, giải quyết và:
git add resolved-file.txt
git rebase --continue

# Hoặc bỏ qua commit này:
git rebase --skip

# Hoặc hủy rebase:
git rebase --abort

# Push (force) sau khi rebase
git push --force-with-lease origin feature/my-feature
```

### Khi nào dùng Rebase?

**Nên dùng:**
- Trước khi merge feature branch để có lịch sử sạch
- Trên branch cá nhân chưa push
- Để sync với main branch

**KHÔNG nên dùng:**
- Trên branch public nhiều người dùng
- Trên main/master branch
- Với commits đã push (trừ khi bạn biết mình đang làm gì)

### Golden Rule of Rebase:

**KHÔNG bao giờ rebase commits đã push lên branch public/shared!**

## Interactive Rebase

### Rebase tương tác để chỉnh sửa lịch sử:

```bash
# Rebase 3 commits gần nhất
git rebase -i HEAD~3

# Hoặc rebase từ một commit cụ thể
git rebase -i <commit-hash>
```

### Các lệnh trong interactive rebase:

```
pick   abc1234 Add feature A
pick   def5678 Fix typo
pick   ghi9012 Add feature B

# Các lệnh có thể dùng:
# p, pick   = giữ nguyên commit
# r, reword = giữ commit nhưng sửa message
# e, edit   = giữ commit và cho phép sửa code
# s, squash = gộp commit này vào commit trước
# f, fixup  = giống squash nhưng bỏ commit message
# d, drop   = xóa commit
```

### Ví dụ: Gộp commits:

```bash
# Ban đầu có:
# abc1234 Add login page
# def5678 Fix login button
# ghi9012 Fix login CSS
# jkl3456 Add logout

git rebase -i HEAD~4

# Sửa thành:
pick abc1234 Add login page
squash def5678 Fix login button
squash ghi9012 Fix login CSS
pick jkl3456 Add logout

# Kết quả: 2 commits sạch sẽ
```

### Ví dụ: Sửa commit message:

```bash
git rebase -i HEAD~3

# Sửa thành:
reword abc1234 Add login page
pick def5678 Fix something
pick ghi9012 Add logout

# Git sẽ mở editor để bạn sửa message của abc1234
```

### Ví dụ: Sửa code trong commit cũ:

```bash
git rebase -i HEAD~3

# Sửa thành:
edit abc1234 Add login page
pick def5678 Fix something
pick ghi9012 Add logout

# Git sẽ dừng tại commit abc1234
# Sửa code...
git add .
git commit --amend
git rebase --continue
```

## Cherry-pick

### Cherry-pick là gì?

Áp dụng một commit cụ thể từ branch này sang branch khác.

```
main:    A --- B --- C
              \
feature:       D --- E --- F

# Cherry-pick commit E vào main:
main:    A --- B --- C --- E'
              \
feature:       D --- E --- F
```

### Sử dụng Cherry-pick:

```bash
# Lấy hash của commit cần pick
git log feature/branch --oneline

# Chuyển sang branch đích
git checkout main

# Cherry-pick commit
git cherry-pick abc1234

# Cherry-pick nhiều commits
git cherry-pick abc1234 def5678

# Cherry-pick một range
git cherry-pick abc1234..def5678
```

### Cherry-pick với conflicts:

```bash
git cherry-pick abc1234
# CONFLICT!

# Giải quyết conflict
git add resolved-file.txt

# Tiếp tục
git cherry-pick --continue

# Hoặc hủy
git cherry-pick --abort
```

### Khi nào dùng Cherry-pick?

- Hotfix: Lấy bug fix từ develop sang production
- Feature extraction: Lấy một commit cụ thể mà không merge cả branch
- Undo revert: Khôi phục một commit đã bị revert

## Git Stash

### Stash là gì?

Lưu tạm thời thay đổi chưa commit để làm việc khác.

### Kịch bản:

```
Bạn đang code feature A trên branch feature/a
Suddenly: Bug khẩn cấp cần fix ngay!
Nhưng code chưa xong, chưa thể commit...
→ Dùng stash!
```

### Các lệnh Stash:

```bash
# Stash thay đổi hiện tại
git stash

# Stash với message
git stash save "WIP: feature A - half done"

# Stash cả untracked files
git stash -u

# Stash cả ignored files
git stash -a

# Xem danh sách stash
git stash list
# stash@{0}: WIP: feature A - half done
# stash@{1}: WIP: bug fix in progress

# Xem nội dung stash
git stash show
git stash show -p  # Xem diff chi tiết

# Apply stash (giữ lại stash)
git stash apply
git stash apply stash@{1}

# Pop stash (apply và xóa)
git stash pop
git stash pop stash@{1}

# Xóa stash
git stash drop stash@{0}

# Xóa tất cả stash
git stash clear

# Tạo branch từ stash
git stash branch feature/from-stash
```

### Workflow với Stash:

```bash
# Đang code feature A
git stash save "Feature A in progress"

# Chuyển sang fix bug
git checkout main
git checkout -b hotfix/critical-bug
# Fix bug...
git commit -am "Fix critical bug"
git checkout main
git merge hotfix/critical-bug

# Quay lại feature A
git checkout feature/a
git stash pop

# Tiếp tục code...
```

## Git Tags

### Tags là gì?

Đánh dấu một commit quan trọng (thường là releases).

### Các loại tags:

#### 1. Lightweight tag (chỉ là pointer):

```bash
git tag v1.0.0
```

#### 2. Annotated tag (có metadata):

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"

# Xem thông tin tag
git show v1.0.0
```

### Làm việc với Tags:

```bash
# Liệt kê tags
git tag
git tag -l "v1.*"  # Filter

# Tạo tag cho commit cũ
git tag -a v0.9.0 <commit-hash> -m "Beta release"

# Push tags lên remote
git push origin v1.0.0
git push origin --tags  # Push tất cả tags

# Xóa tag local
git tag -d v1.0.0

# Xóa tag remote
git push origin --delete v1.0.0
# Hoặc
git push origin :refs/tags/v1.0.0

# Checkout tag
git checkout v1.0.0
# (Sẽ ở detached HEAD state)

# Tạo branch từ tag
git checkout -b hotfix/v1.0.1 v1.0.0
```

### Semantic Versioning:

```
v1.2.3
│ │ │
│ │ └─ PATCH: Bug fixes
│ └─── MINOR: New features (backward compatible)
└───── MAJOR: Breaking changes

Examples:
v1.0.0  - Initial release
v1.1.0  - Added new feature
v1.1.1  - Fixed bug
v2.0.0  - Breaking changes
```

## Git Reflog

### Reflog là gì?

Nhật ký tất cả thay đổi của HEAD - "bảo hiểm" cho Git.

### Xem Reflog:

```bash
# Xem reflog
git reflog

# Kết quả:
# abc1234 HEAD@{0}: commit: Add feature
# def5678 HEAD@{1}: checkout: moving from main to feature
# ghi9012 HEAD@{2}: reset: moving to HEAD~1
# ...

# Xem reflog của branch cụ thể
git reflog show feature/branch
```

### Khôi phục với Reflog:

#### Scenario 1: Khôi phục commit đã xóa

```bash
# Xóa commit nhầm
git reset --hard HEAD~1

# Tìm lại commit
git reflog
# abc1234 HEAD@{1}: commit: Important work (XÓA NHỠ!)

# Khôi phục
git checkout abc1234
git checkout -b recover-branch
```

#### Scenario 2: Khôi phục branch đã xóa

```bash
# Xóa branch nhầm
git branch -D feature/important

# Tìm commit cuối của branch
git reflog
# abc1234 HEAD@{3}: commit: Last commit on feature/important

# Tạo lại branch
git checkout -b feature/important abc1234
```

#### Scenario 3: Undo rebase

```bash
# Rebase bị lỗi
git rebase main
# Mess up...

# Tìm trạng thái trước rebase
git reflog
# def5678 HEAD@{2}: checkout: moving from feature to feature (trước rebase)

# Quay lại
git reset --hard HEAD@{2}
```

## Git Reset vs Revert

### Reset - "Quay lại quá khứ"

```bash
# Soft reset: Giữ thay đổi trong staging
git reset --soft HEAD~1

# Mixed reset (default): Giữ thay đổi trong working directory
git reset HEAD~1
git reset --mixed HEAD~1

# Hard reset: XÓA tất cả thay đổi (CẨNTHẬN!)
git reset --hard HEAD~1
```

**Ví dụ:**
```
Before: A --- B --- C (HEAD)

git reset --soft HEAD~1:
  Commits: A --- B (HEAD)
  Staging: Changes from C
  Working: Clean

git reset HEAD~1:
  Commits: A --- B (HEAD)
  Staging: Clean
  Working: Changes from C

git reset --hard HEAD~1:
  Commits: A --- B (HEAD)
  Staging: Clean
  Working: Clean (C bị xóa hoàn toàn!)
```

### Revert - "Tạo commit mới để undo"

```bash
# Revert một commit
git revert abc1234

# Revert nhưng không commit ngay
git revert --no-commit abc1234

# Revert nhiều commits
git revert abc1234 def5678

# Revert một merge commit
git revert -m 1 <merge-commit-hash>
```

**Ví dụ:**
```
Before: A --- B --- C (bad commit) --- D

git revert C:
Result: A --- B --- C --- D --- C' (C' undo changes of C)
```

### Reset vs Revert:

| | Reset | Revert |
|---|---|---|
| **Thay đổi lịch sử** | Có (xóa commits) | Không (thêm commit mới) |
| **An toàn với shared branch** | Không | Có |
| **Khi nào dùng** | Local changes | Public/shared branches |
| **Có thể undo** | Có (qua reflog) | Có (revert the revert) |

## Git Submodules

### Submodule là gì?

Nhúng một Git repository vào repository khác (dependencies, shared libraries).

### Thêm Submodule:

```bash
# Thêm submodule
git submodule add https://github.com/user/library.git libs/library

# Cấu trúc:
# .gitmodules (file config)
# libs/library/ (thư mục submodule)

# Commit
git commit -m "Add library submodule"
```

### Clone project có Submodules:

```bash
# Clone và init submodules cùng lúc
git clone --recursive https://github.com/user/project.git

# Hoặc sau khi clone:
git clone https://github.com/user/project.git
cd project
git submodule init
git submodule update

# Hoặc ngắn gọn:
git submodule update --init --recursive
```

### Update Submodules:

```bash
# Vào thư mục submodule
cd libs/library
git pull origin main

# Hoặc từ project root
git submodule update --remote

# Commit thay đổi
git add libs/library
git commit -m "Update library submodule"
```

### Xóa Submodule:

```bash
# Xóa submodule
git submodule deinit libs/library
git rm libs/library
rm -rf .git/modules/libs/library
git commit -m "Remove library submodule"
```

## Git Hooks

### Hooks là gì?

Scripts tự động chạy khi có sự kiện Git (commit, push, merge...).

### Vị trí hooks:

```
.git/hooks/
├── pre-commit          # Trước khi commit
├── prepare-commit-msg  # Chuẩn bị commit message
├── commit-msg          # Kiểm tra commit message
├── post-commit         # Sau khi commit
├── pre-push            # Trước khi push
└── ...
```

### Ví dụ: pre-commit hook (chạy tests):

```bash
# .git/hooks/pre-commit
#!/bin/sh

echo "Running tests before commit..."
npm test

if [ $? -ne 0 ]; then
    echo "Tests failed! Commit aborted."
    exit 1
fi

echo "Tests passed! Proceeding with commit."
exit 0
```

```bash
# Làm cho hook có thể chạy
chmod +x .git/hooks/pre-commit
```

### Ví dụ: commit-msg hook (validate message):

```bash
# .git/hooks/commit-msg
#!/bin/sh

commit_msg_file=$1
commit_msg=$(cat "$commit_msg_file")

# Check format: "type: message"
if ! echo "$commit_msg" | grep -qE "^(feat|fix|docs|style|refactor|test|chore): .+"; then
    echo "ERROR: Commit message must follow format:"
    echo "  type: description"
    echo "  where type is one of: feat, fix, docs, style, refactor, test, chore"
    echo ""
    echo "Your message: $commit_msg"
    exit 1
fi

exit 0
```

### Ví dụ: pre-push hook (prevent push to main):

```bash
# .git/hooks/pre-push
#!/bin/sh

protected_branch='main'
current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')

if [ "$current_branch" = "$protected_branch" ]; then
    echo "Direct push to $protected_branch is not allowed!"
    echo "Please create a feature branch and submit a PR."
    exit 1
fi

exit 0
```

### Share hooks với team (Husky):

```bash
# Cài đặt Husky
npm install husky --save-dev
npx husky install

# Tạo pre-commit hook
npx husky add .husky/pre-commit "npm test"

# Commit .husky/ folder
git add .husky
git commit -m "Add Git hooks with Husky"
```

## Advanced Diff và Blame

### Diff nâng cao:

```bash
# Diff giữa branches
git diff main..feature

# Diff giữa commits
git diff abc1234 def5678

# Diff chỉ tên files
git diff --name-only

# Diff với thống kê
git diff --stat

# Diff một file cụ thể
git diff main feature -- path/to/file.txt

# Diff theo từng từ (word diff)
git diff --word-diff

# Diff bỏ qua whitespace
git diff -w

# Diff staged changes
git diff --staged
```

### Blame - Tìm ai viết dòng code:

```bash
# Xem ai viết từng dòng
git blame filename.txt

# Blame với dòng cụ thể
git blame -L 10,20 filename.txt

# Blame bỏ qua whitespace changes
git blame -w filename.txt

# Blame với thông tin đầy đủ hơn
git blame -c filename.txt
```

### Tìm commit làm hỏng code (bisect):

```bash
# Bắt đầu bisect
git bisect start

# Đánh dấu commit hiện tại là bad
git bisect bad

# Đánh dấu commit cũ (biết chắc là good)
git bisect good abc1234

# Git sẽ checkout commit ở giữa, test và đánh dấu:
# ... test code ...
git bisect good  # Hoặc git bisect bad

# Lặp lại cho đến khi tìm được commit gây lỗi

# Kết thúc bisect
git bisect reset
```

## Bài tập thực hành

### Bài 1: Rebase để có lịch sử sạch

**Mục tiêu:** Hiểu sự khác biệt merge vs rebase

**Các bước:**

1. Setup:
```bash
mkdir git-rebase-practice
cd git-rebase-practice
git init
echo "A" > file.txt
git add file.txt
git commit -m "Commit A"
echo "B" >> file.txt
git commit -am "Commit B"
```

2. Tạo feature branch:
```bash
git checkout -b feature
echo "C" >> file.txt
git commit -am "Commit C"
echo "D" >> file.txt
git commit -am "Commit D"
```

3. Thêm commits trên main:
```bash
git checkout main
echo "E" >> file.txt
git commit -am "Commit E"
```

4. Merge (để so sánh):
```bash
git checkout -b feature-merge
git checkout feature
git checkout -b feature-merge-test
git merge main -m "Merge main into feature"
git log --oneline --graph
```

5. Rebase (cách tốt hơn):
```bash
git checkout feature
git rebase main
git log --oneline --graph
# Lịch sử tuyến tính!
```

**Kiểm tra:** So sánh graph của merge vs rebase.

### Bài 2: Interactive Rebase - Dọn dẹp lịch sử

**Mục tiêu:** Gộp và chỉnh sửa commits

**Các bước:**

1. Tạo nhiều commits "mess":
```bash
git checkout -b feature/cleanup
echo "Feature code" > feature.js
git add feature.js
git commit -m "Add feature"

echo "More code" >> feature.js
git commit -am "oops forgot this"

echo "Even more" >> feature.js
git commit -am "WIP"

echo "Final" >> feature.js
git commit -am "fix typo"
```

2. Xem log:
```bash
git log --oneline
# 4 commits lộn xộn
```

3. Interactive rebase:
```bash
git rebase -i HEAD~4
```

4. Trong editor:
```
pick abc1234 Add feature
squash def5678 oops forgot this
squash ghi9012 WIP
squash jkl3456 fix typo
```

5. Sửa commit message thành:
```
Add feature with full functionality
```

**Kiểm tra:** Chỉ còn 1 commit sạch.

### Bài 3: Cherry-pick commit cụ thể

**Mục tiêu:** Lấy commit từ branch khác

**Các bước:**

1. Tạo 2 branches:
```bash
# Branch develop
git checkout -b develop
echo "Feature 1" > feature1.txt
git add feature1.txt
git commit -m "Add feature 1"

echo "Feature 2" > feature2.txt
git add feature2.txt
git commit -m "Add feature 2"

echo "Bug fix" > bugfix.txt
git add bugfix.txt
git commit -m "Critical bug fix"

git log --oneline
# Copy hash của "Critical bug fix"
```

2. Cherry-pick vào main:
```bash
git checkout main
git cherry-pick <bug-fix-hash>
ls  # Có bugfix.txt nhưng không có feature1/2
```

**Kiểm tra:** Main có bug fix nhưng không có features.

### Bài 4: Stash workflow

**Mục tiêu:** Lưu tạm công việc

**Scenario:**

1. Đang làm feature:
```bash
git checkout -b feature/in-progress
echo "Incomplete work" > work.txt
git add work.txt
# Chưa commit
```

2. Cần fix bug khẩn cấp:
```bash
git stash save "Feature in progress"
git status  # Clean
```

3. Fix bug:
```bash
git checkout main
git checkout -b hotfix/urgent
echo "Bug fixed" > fix.txt
git add fix.txt
git commit -m "Fix urgent bug"
git checkout main
git merge hotfix/urgent
```

4. Quay lại feature:
```bash
git checkout feature/in-progress
git stash pop
cat work.txt  # Công việc trở lại!
```

**Kiểm tra:** Có thể switch branches mà không mất công việc.

### Bài 5: Sử dụng Tags cho releases

**Mục tiêu:** Đánh dấu versions

**Các bước:**

1. Tạo release:
```bash
# Version 1.0.0
git tag -a v1.0.0 -m "Release version 1.0.0 - Initial release"

# Thêm features
echo "New feature" > feature.txt
git add feature.txt
git commit -m "Add new feature"

# Version 1.1.0
git tag -a v1.1.0 -m "Release version 1.1.0 - Added new feature"
```

2. Xem tags:
```bash
git tag
git show v1.0.0
```

3. Checkout tag:
```bash
git checkout v1.0.0
cat feature.txt  # File không tồn tại (version cũ)

git checkout v1.1.0
cat feature.txt  # File tồn tại
```

4. Push tags:
```bash
git checkout main
git push origin --tags
```

**Kiểm tra:** Tags xuất hiện trên GitHub trong "Releases".

### Bài 6: Khôi phục với Reflog

**Mục tiêu:** Undo catastrophic mistakes

**Các bước:**

1. Tạo commits:
```bash
echo "Important work 1" > important.txt
git add important.txt
git commit -m "Important commit 1"

echo "Important work 2" >> important.txt
git commit -am "Important commit 2"

echo "Important work 3" >> important.txt
git commit -am "Important commit 3"

git log --oneline
```

2. "Tai nạn" - reset hard:
```bash
git reset --hard HEAD~2
git log --oneline
# Mất 2 commits!
```

3. Khôi phục với reflog:
```bash
git reflog
# Tìm: abc1234 HEAD@{1}: commit: Important commit 3

git reset --hard abc1234
git log --oneline
# Khôi phục thành công!
```

**Kiểm tra:** Tất cả commits đã trở lại.

### Bài 7: Pre-commit Hook

**Mục tiêu:** Tự động chạy checks trước commit

**Các bước:**

1. Tạo hook:
```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh

echo "Checking for console.log..."

# Tìm console.log trong staged files
if git diff --cached --name-only | xargs grep -n "console.log" 2>/dev/null; then
    echo "ERROR: Found console.log in your changes!"
    echo "Please remove console.log before committing."
    exit 1
fi

echo "Pre-commit checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

2. Test hook - fail:
```bash
echo "console.log('test');" > test.js
git add test.js
git commit -m "Test"
# Hook sẽ reject!
```

3. Fix và retry:
```bash
echo "// console.log('test');" > test.js
git add test.js
git commit -m "Test"
# Passed!
```

**Kiểm tra:** Hook ngăn commit code có console.log.

### Bài 8: Git Bisect - Tìm bad commit

**Mục tiêu:** Tìm commit gây lỗi

**Setup:**

1. Tạo lịch sử commits:
```bash
mkdir bisect-practice
cd bisect-practice
git init

for i in 1 2 3 4 5 6 7 8 9 10; do
    if [ $i -eq 7 ]; then
        echo "return false; // BUG!" > test.js
    else
        echo "return true;" > test.js
    fi
    git add test.js
    git commit -m "Commit $i"
done
```

2. Sử dụng bisect:
```bash
git bisect start
git bisect bad  # Commit hiện tại (10) có bug
git bisect good HEAD~9  # Commit 1 tốt

# Git checkout commit 5 hoặc 6
cat test.js
# Nếu "return true;" → git bisect good
# Nếu "return false;" → git bisect bad

# Tiếp tục cho đến khi tìm ra commit 7

git bisect reset
```

**Kiểm tra:** Tìm được commit 7 gây lỗi.

## Checklist hoàn thành Phần 4

Bạn đã nắm được Phần 4 khi có thể:

- [ ] Giải thích và sử dụng rebase
- [ ] Sử dụng interactive rebase để dọn dẹp commits
- [ ] Cherry-pick commits giữa các branches
- [ ] Sử dụng stash để lưu tạm công việc
- [ ] Tạo và quản lý tags
- [ ] Sử dụng reflog để khôi phục
- [ ] Phân biệt reset và revert
- [ ] Hiểu về submodules (cơ bản)
- [ ] Tạo Git hooks
- [ ] Sử dụng bisect để debug
- [ ] Hoàn thành được 8 bài tập thực hành

## Câu hỏi ôn tập

1. Tại sao không nên rebase commits đã push?
2. Sự khác biệt giữa reset --soft, --mixed, và --hard?
3. Khi nào dùng cherry-pick?
4. Làm thế nào để khôi phục một commit đã xóa?
5. Annotated tags khác lightweight tags như thế nào?

## Tiếp theo

Bạn đã thành thạo các kỹ thuật nâng cao! Bây giờ hãy học [Phần 5: GitHub Workflows & Best Practices](./05-workflows.md) để áp dụng vào dự án thực tế!

---

**Tips:**
- Rebase cho lịch sử sạch, nhưng cẩn thận với shared branches
- Stash là người bạn tốt khi cần switch context nhanh
- Reflog là "bảo hiểm" - hầu như mọi thứ đều có thể khôi phục
- Dùng hooks để enforce standards tự động
- Tags cho releases, branches cho features
