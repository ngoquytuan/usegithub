# Phần 2: Branching & Merging

## 📚 Mục lục
1. [Branch là gì?](#branch-là-gì)
2. [Tại sao cần Branches?](#tại-sao-cần-branches)
3. [Làm việc với Branches](#làm-việc-với-branches)
4. [Merge Strategies](#merge-strategies)
5. [Giải quyết Conflicts](#giải-quyết-conflicts)
6. [Best Practices](#best-practices)
7. [Bài tập thực hành](#bài-tập-thực-hành)

## Branch là gì?

**Branch** (nhánh) là một phiên bản độc lập của code, cho phép bạn phát triển tính năng, sửa bug, hoặc thử nghiệm mà không ảnh hưởng đến code chính.

### Hình dung:

```
      main: A --- B --- C --- D
                   \
                    \
      feature:       E --- F
```

- `main`: branch chính (production code)
- `feature`: branch phát triển tính năng mới
- Mỗi chữ cái là một commit

## Tại sao cần Branches?

### 1. **Phát triển song song**
Nhiều người có thể làm nhiều tính năng khác nhau cùng lúc mà không xung đột.

### 2. **Bảo vệ code production**
Code chính (main) luôn ổn định, code mới được test kỹ trên branch trước khi merge.

### 3. **Dễ dàng thử nghiệm**
Tạo branch để thử nghiệm, nếu không tốt thì xóa, không ảnh hưởng code chính.

### 4. **Code review**
Team có thể review code trên branch trước khi merge vào main.

## Làm việc với Branches

### 1. Xem danh sách branches

```bash
# Xem branches local
git branch

# Xem tất cả branches (cả remote)
git branch -a

# Xem branches với commit cuối cùng
git branch -v

# Xem branches đã merge vào branch hiện tại
git branch --merged

# Xem branches chưa merge
git branch --no-merged
```

### 2. Tạo branch mới

```bash
# Tạo branch mới (không chuyển sang)
git branch feature/login

# Tạo branch và chuyển sang luôn
git checkout -b feature/login

# Cách mới hơn (Git 2.23+)
git switch -c feature/login

# Tạo branch từ một commit cụ thể
git branch bugfix/issue-123 <commit-hash>

# Tạo branch từ branch khác
git checkout -b feature/new-ui develop
```

**Quy tắc đặt tên branch:**
- `feature/tên-tính-năng`: Tính năng mới
- `bugfix/tên-bug`: Sửa bug
- `hotfix/tên-hotfix`: Sửa bug khẩn cấp trên production
- `release/version`: Chuẩn bị release
- `experiment/tên-thử-nghiệm`: Thử nghiệm

### 3. Chuyển branch

```bash
# Cách cũ
git checkout branch-name

# Cách mới (Git 2.23+)
git switch branch-name

# Chuyển về branch trước đó
git switch -

# Lưu ý: Cần commit hoặc stash thay đổi trước khi chuyển branch
```

### 4. Xóa branch

```bash
# Xóa branch đã merge (an toàn)
git branch -d feature/login

# Xóa branch chưa merge (cẩn thận!)
git branch -D feature/login

# Xóa branch remote
git push origin --delete feature/login

# Hoặc
git push origin :feature/login
```

### 5. Đổi tên branch

```bash
# Đổi tên branch hiện tại
git branch -m new-name

# Đổi tên branch khác
git branch -m old-name new-name

# Đổi tên branch remote (phải xóa và push lại)
git push origin :old-name new-name
git push origin -u new-name
```

## Merge Strategies

### 1. Fast-Forward Merge (Mặc định)

Khi branch đích không có commit mới, Git chỉ di chuyển pointer.

```
BEFORE:
main:    A --- B
              \
feature:       C --- D

AFTER merge feature vào main:
main:    A --- B --- C --- D
```

**Lệnh:**
```bash
git checkout main
git merge feature/login
```

**Đặc điểm:**
- Không tạo merge commit mới
- Lịch sử tuyến tính, sạch đẹp
- Chỉ áp dụng được khi không có commit mới trên branch đích

### 2. No-Fast-Forward Merge

Luôn tạo merge commit, giữ lịch sử branch.

```
BEFORE:
main:    A --- B
              \
feature:       C --- D

AFTER merge feature vào main:
main:    A --- B --------- M
              \           /
feature:       C --- D
```

**Lệnh:**
```bash
git checkout main
git merge --no-ff feature/login -m "Merge feature login"
```

**Đặc điểm:**
- Luôn tạo merge commit
- Giữ lịch sử branch rõ ràng
- Dễ rollback cả feature

### 3. Squash Merge

Gộp tất cả commits của branch thành 1 commit duy nhất.

```
BEFORE:
main:    A --- B
              \
feature:       C --- D --- E

AFTER squash merge:
main:    A --- B --- F (F = C + D + E)
```

**Lệnh:**
```bash
git checkout main
git merge --squash feature/login
git commit -m "Add login feature"
```

**Đặc điểm:**
- Lịch sử main branch sạch
- Mất lịch sử chi tiết của feature branch
- Tốt cho các feature có nhiều commit nhỏ

### So sánh các chiến lược:

| Chiến lược | Ưu điểm | Nhược điểm | Khi nào dùng |
|------------|---------|------------|--------------|
| Fast-Forward | Lịch sử tuyến tính | Mất thông tin branch | Feature nhỏ, một người làm |
| No-FF | Giữ lịch sử branch rõ ràng | Nhiều merge commits | Team work, cần theo dõi features |
| Squash | Lịch sử main sạch | Mất chi tiết commits | Feature có nhiều commits mess |

## Giải quyết Conflicts

### Conflict xảy ra khi nào?

Khi 2 branches thay đổi cùng một phần code:

```
main:    A --- B --- C (sửa dòng 10 của file.txt)
              \
feature:       D --- E (sửa dòng 10 của file.txt)
```

### Ví dụ Conflict:

**Trên main:**
```javascript
function greet(name) {
    return "Hello, " + name;
}
```

**Trên feature:**
```javascript
function greet(name) {
    return "Hi, " + name + "!";
}
```

### Khi merge:

```bash
git checkout main
git merge feature/greeting
# Auto-merging file.js
# CONFLICT (content): Merge conflict in file.js
# Automatic merge failed; fix conflicts and then commit the result.
```

### Conflict marker trong file:

```javascript
function greet(name) {
<<<<<<< HEAD (main)
    return "Hello, " + name;
=======
    return "Hi, " + name + "!";
>>>>>>> feature/greeting
}
```

### Các bước giải quyết:

#### 1. Kiểm tra files bị conflict:

```bash
git status
# Both modified: file.js
```

#### 2. Mở file và chọn phiên bản:

**Chọn main (current):**
```javascript
function greet(name) {
    return "Hello, " + name;
}
```

**Hoặc chọn feature (incoming):**
```javascript
function greet(name) {
    return "Hi, " + name + "!";
}
```

**Hoặc kết hợp cả hai:**
```javascript
function greet(name) {
    return "Hello, " + name + "!";
}
```

**Xóa hết conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`)

#### 3. Add và commit:

```bash
git add file.js
git status  # Kiểm tra
git commit -m "Resolve merge conflict in greeting function"
```

### Công cụ giải quyết conflicts:

#### 1. VS Code (khuyến nghị cho beginners)
- Hiển thị conflict rõ ràng
- Buttons: "Accept Current Change", "Accept Incoming Change", "Accept Both Changes"

#### 2. Git mergetool:

```bash
git mergetool

# Cấu hình mergetool (VS Code)
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

#### 3. Command line:

```bash
# Chọn phiên bản của mình (ours/main)
git checkout --ours file.js

# Chọn phiên bản của họ (theirs/feature)
git checkout --theirs file.js

# Sau đó add và commit
git add file.js
git commit
```

### Hủy merge đang conflict:

```bash
# Nếu muốn hủy merge và quay lại trạng thái trước
git merge --abort
```

## Best Practices

### 1. **Quy tắc đặt tên branch**

```bash
# Tốt
feature/user-authentication
bugfix/login-error
hotfix/security-patch

# Không tốt
new-feature
fix
test
```

### 2. **Giữ branch nhỏ và tập trung**

- Mỗi branch chỉ làm một việc
- Branch càng nhỏ càng dễ review và merge

### 3. **Cập nhật branch thường xuyên**

```bash
# Trên branch feature, cập nhật code từ main
git checkout feature/login
git merge main

# Hoặc dùng rebase (sẽ học ở phần sau)
git rebase main
```

### 4. **Xóa branch sau khi merge**

```bash
# Xóa local
git branch -d feature/login

# Xóa remote
git push origin --delete feature/login
```

### 5. **Không làm việc trực tiếp trên main**

- Luôn tạo branch mới
- main/master chỉ nhận code đã review

### 6. **Pull trước khi tạo branch mới**

```bash
git checkout main
git pull
git checkout -b feature/new-feature
```

## Workflow phổ biến

### Feature Branch Workflow:

```bash
# 1. Cập nhật main
git checkout main
git pull

# 2. Tạo branch mới
git checkout -b feature/add-comments

# 3. Làm việc, commit
# ... edit files ...
git add .
git commit -m "Add comment form"
git commit -m "Add comment validation"

# 4. Push branch lên remote
git push -u origin feature/add-comments

# 5. Tạo Pull Request trên GitHub

# 6. Sau khi merge trên GitHub, xóa branch local
git checkout main
git pull  # Lấy code đã merge
git branch -d feature/add-comments  # Xóa branch
```

## Bài tập thực hành

### Bài 1: Tạo và merge branch đơn giản

**Mục tiêu:** Hiểu flow cơ bản của branching

**Các bước:**

1. Tạo repository mới:
```bash
mkdir git-branch-practice
cd git-branch-practice
git init
echo "# Branch Practice" > README.md
git add README.md
git commit -m "Initial commit"
```

2. Tạo branch mới và thêm file:
```bash
git checkout -b feature/add-about
echo "# About Us" > about.md
echo "This is about page" >> about.md
git add about.md
git commit -m "Add about page"
```

3. Quay lại main và xem:
```bash
git checkout main
ls  # Không có about.md
```

4. Merge feature vào main:
```bash
git merge feature/add-about
ls  # Có about.md
```

5. Xóa branch:
```bash
git branch -d feature/add-about
```

**Kiểm tra:**
```bash
git log --oneline --graph
# Thấy lịch sử tuyến tính (fast-forward)
```

### Bài 2: No-Fast-Forward Merge

**Mục tiêu:** Hiểu sự khác biệt giữa FF và no-FF

**Các bước:**

1. Tạo branch và commit:
```bash
git checkout -b feature/add-contact
echo "# Contact" > contact.md
git add contact.md
git commit -m "Add contact page"
```

2. Merge với --no-ff:
```bash
git checkout main
git merge --no-ff feature/add-contact -m "Merge contact feature"
```

3. Xem graph:
```bash
git log --oneline --graph --all
# Thấy merge commit với 2 parent branches
```

**Kiểm tra:** Graph có hình dạng kim cương (diamond), khác với bài 1

### Bài 3: Giải quyết Conflict đơn giản

**Mục tiêu:** Thực hành resolve conflict

**Các bước:**

1. Tạo file trên main:
```bash
echo "Version 1" > version.txt
git add version.txt
git commit -m "Add version file"
```

2. Tạo branch và sửa file:
```bash
git checkout -b feature/update-version
echo "Version 2 - Feature branch" > version.txt
git add version.txt
git commit -m "Update version on feature"
```

3. Quay lại main và sửa cùng file:
```bash
git checkout main
echo "Version 2 - Main branch" > version.txt
git add version.txt
git commit -m "Update version on main"
```

4. Merge và gặp conflict:
```bash
git merge feature/update-version
# CONFLICT!
```

5. Xem conflict:
```bash
cat version.txt
# Thấy conflict markers
```

6. Sửa conflict (chọn phiên bản hoặc gộp):
```bash
echo "Version 2 - Merged" > version.txt
git add version.txt
git commit -m "Resolve version conflict"
```

**Kiểm tra:**
```bash
git log --oneline --graph
cat version.txt  # Thấy nội dung đã merge
```

### Bài 4: Nhiều branches

**Mục tiêu:** Quản lý nhiều features cùng lúc

**Tình huống:** Bạn đang làm 2 features song song

**Các bước:**

1. Tạo feature 1:
```bash
git checkout -b feature/header
echo "<header>Header</header>" > header.html
git add header.html
git commit -m "Add header"
```

2. Quay lại main, tạo feature 2:
```bash
git checkout main
git checkout -b feature/footer
echo "<footer>Footer</footer>" > footer.html
git add footer.html
git commit -m "Add footer"
```

3. Xem tất cả branches:
```bash
git branch -v
```

4. Merge feature 1:
```bash
git checkout main
git merge feature/header
```

5. Merge feature 2:
```bash
git merge feature/footer
```

6. Dọn dẹp:
```bash
git branch -d feature/header feature/footer
```

**Kiểm tra:**
```bash
ls  # Có cả header.html và footer.html
git log --oneline --graph --all
```

### Bài 5: Conflict phức tạp hơn

**Mục tiêu:** Giải quyết conflict trong code thực tế

**Các bước:**

1. Tạo file JavaScript:
```bash
cat > calculator.js << 'EOF'
function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}
EOF
git add calculator.js
git commit -m "Add calculator functions"
```

2. Tạo branch thêm subtract:
```bash
git checkout -b feature/subtract
cat > calculator.js << 'EOF'
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}
EOF
git add calculator.js
git commit -m "Add subtract function"
```

3. Quay main, thêm divide:
```bash
git checkout main
cat > calculator.js << 'EOF'
function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    return a / b;
}
EOF
git add calculator.js
git commit -m "Add divide function"
```

4. Merge và resolve:
```bash
git merge feature/subtract
# CONFLICT!
```

5. Mở file, gộp cả 2 functions:
```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    return a / b;
}
```

6. Commit:
```bash
git add calculator.js
git commit -m "Merge subtract and divide functions"
```

**Kiểm tra:**
```bash
cat calculator.js  # Có đủ 4 functions
```

### Bài 6: Squash Merge

**Mục tiêu:** Hiểu khi nào nên squash

**Các bước:**

1. Tạo branch với nhiều commits nhỏ:
```bash
git checkout -b feature/documentation
echo "# Docs" > docs.md
git add docs.md
git commit -m "Add docs file"

echo "## Installation" >> docs.md
git commit -am "Add installation section"

echo "## Usage" >> docs.md
git commit -am "Add usage section"

echo "## API" >> docs.md
git commit -am "Add API section"
```

2. Xem log:
```bash
git log --oneline
# Thấy 4 commits nhỏ
```

3. Squash merge vào main:
```bash
git checkout main
git merge --squash feature/documentation
git commit -m "Add complete documentation"
```

4. So sánh log:
```bash
git log --oneline
# Chỉ thấy 1 commit "Add complete documentation"
```

**Kiểm tra:** Main branch sạch, chỉ 1 commit cho toàn bộ documentation.

## Checklist hoàn thành Phần 2

Bạn đã nắm được Phần 2 khi có thể:

- [ ] Giải thích được branch là gì và tại sao cần branches
- [ ] Tạo, chuyển đổi, và xóa branches
- [ ] Hiểu sự khác biệt giữa fast-forward và no-fast-forward merge
- [ ] Biết khi nào dùng squash merge
- [ ] Giải quyết được merge conflicts
- [ ] Áp dụng được best practices cho branching
- [ ] Hoàn thành được 6 bài tập thực hành

## Câu hỏi ôn tập

1. Sự khác biệt giữa `git branch feature` và `git checkout -b feature`?
2. Khi nào nên dùng `--no-ff` merge?
3. Làm thế nào để xem branches chưa được merge?
4. Làm thế nào để hủy một merge đang bị conflict?
5. Branch nào nên được bảo vệ và không làm việc trực tiếp?

## Tiếp theo

Khi đã thành thạo branching và merging, hãy chuyển sang [Phần 3: Collaboration & Pull Requests](./03-collaboration.md) để học cách làm việc nhóm hiệu quả!

---

**Tips:**
- Tạo branch nhỏ, tập trung vào một nhiệm vụ
- Merge/update từ main thường xuyên để tránh conflicts lớn
- Đặt tên branch rõ ràng, có quy tắc
- Xóa branches đã merge để giữ repository sạch
- Sử dụng VS Code để giải quyết conflicts dễ dàng hơn
