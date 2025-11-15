# Phần 1: Cơ Bản về Git & GitHub

## 📚 Mục lục
1. [Git là gì? GitHub là gì?](#git-là-gì-github-là-gì)
2. [Cài đặt và cấu hình](#cài-đặt-và-cấu-hình)
3. [Ba vùng làm việc trong Git](#ba-vùng-làm-việc-trong-git)
4. [Các lệnh cơ bản](#các-lệnh-cơ-bản)
5. [Bài tập thực hành](#bài-tập-thực-hành)

## Git là gì? GitHub là gì?

### Git
- **Git** là một hệ thống quản lý phiên bản phân tán (Distributed Version Control System)
- Giúp theo dõi thay đổi trong source code
- Cho phép nhiều người cùng làm việc trên một project
- Tạo bởi Linus Torvalds năm 2005

### GitHub
- **GitHub** là một nền tảng lưu trữ code sử dụng Git
- Cung cấp giao diện web để quản lý repositories
- Có thêm tính năng: Issues, Pull Requests, Actions, Wiki, etc.
- Là mạng xã hội cho developers

**Tương tự**: Git như Microsoft Word, GitHub như Google Drive cho Word documents.

## Cài đặt và cấu hình

### Cài đặt Git

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get update
sudo apt-get install git
```

**macOS:**
```bash
brew install git
```

**Windows:**
Tải từ [git-scm.com](https://git-scm.com/download/win)

### Cấu hình ban đầu (BẮT BUỘC)

```bash
# Thiết lập tên (sẽ hiển thị trong commits)
git config --global user.name "Nguyễn Văn A"

# Thiết lập email (nên dùng email GitHub)
git config --global user.email "nguyenvana@example.com"

# Thiết lập editor mặc định (tùy chọn)
git config --global core.editor "code --wait"  # VS Code
# hoặc
git config --global core.editor "vim"          # Vim

# Kiểm tra cấu hình
git config --list
git config user.name
git config user.email
```

### Cấu hình màu sắc (khuyến nghị)

```bash
git config --global color.ui auto
```

## Ba vùng làm việc trong Git

```
Working Directory  →  Staging Area  →  Repository
(Thư mục làm việc)   (Vùng chuẩn bị)   (Kho lưu trữ)
```

1. **Working Directory**: Nơi bạn làm việc, chỉnh sửa files
2. **Staging Area (Index)**: Nơi chuẩn bị các thay đổi trước khi commit
3. **Repository (.git)**: Nơi lưu trữ lịch sử commits

**Luồng công việc:**
```
Chỉnh sửa file → git add → git commit → git push
   (Working)      (Staging)  (Local Repo) (Remote Repo)
```

## Các lệnh cơ bản

### 1. Tạo Repository mới

```bash
# Tạo thư mục mới
mkdir my-project
cd my-project

# Khởi tạo Git repository
git init

# Kiểm tra trạng thái
git status
```

**Kết quả:** Tạo thư mục `.git` ẩn chứa toàn bộ lịch sử và cấu hình.

### 2. Clone Repository từ GitHub

```bash
# Clone repository
git clone https://github.com/username/repo-name.git

# Clone với tên thư mục khác
git clone https://github.com/username/repo-name.git my-folder

# Clone một branch cụ thể
git clone -b branch-name https://github.com/username/repo-name.git
```

### 3. Kiểm tra trạng thái

```bash
# Xem trạng thái hiện tại
git status

# Xem trạng thái ngắn gọn
git status -s
```

**Output mẫu:**
```
On branch main
Changes not staged for commit:
  modified:   index.html

Untracked files:
  new-file.txt
```

### 4. Thêm files vào Staging Area

```bash
# Thêm một file cụ thể
git add filename.txt

# Thêm nhiều files
git add file1.txt file2.txt

# Thêm tất cả files thay đổi
git add .

# Thêm tất cả files trong thư mục hiện tại
git add -A

# Thêm chỉ files đã được tracked (bỏ qua untracked)
git add -u
```

### 5. Commit thay đổi

```bash
# Commit với message
git commit -m "Thêm tính năng đăng nhập"

# Commit với message dài (mở editor)
git commit

# Commit và add cùng lúc (chỉ với tracked files)
git commit -am "Sửa bug trang chủ"

# Sửa commit cuối cùng
git commit --amend -m "Message mới"
```

**Quy tắc viết commit message tốt:**
- Dòng đầu: ngắn gọn (< 50 ký tự), mô tả "cái gì"
- Dòng thứ 2: để trống
- Các dòng sau: giải thích chi tiết "tại sao" và "như thế nào"

**Ví dụ:**
```
Thêm tính năng đăng nhập bằng Google

- Tích hợp Google OAuth 2.0
- Thêm button đăng nhập trên trang chủ
- Lưu thông tin user vào database
```

### 6. Xem lịch sử Commits

```bash
# Xem lịch sử commits
git log

# Xem log ngắn gọn (1 dòng/commit)
git log --oneline

# Xem log với graph
git log --oneline --graph --all

# Xem log với số lượng giới hạn
git log -5  # 5 commits gần nhất

# Xem log của một file cụ thể
git log filename.txt

# Xem thay đổi trong mỗi commit
git log -p
```

### 7. Xem thay đổi

```bash
# Xem thay đổi chưa staged
git diff

# Xem thay đổi đã staged
git diff --staged

# Xem thay đổi của một file cụ thể
git diff filename.txt

# So sánh giữa 2 commits
git diff commit1 commit2
```

### 8. Push lên GitHub

```bash
# Lần đầu push (thiết lập upstream)
git push -u origin main

# Push bình thường
git push

# Push một branch cụ thể
git push origin branch-name

# Push tất cả branches
git push --all

# Push kèm tags
git push --tags
```

### 9. Pull từ GitHub

```bash
# Pull thay đổi từ remote
git pull

# Pull từ branch cụ thể
git pull origin main

# Pull với rebase (tránh merge commit)
git pull --rebase
```

### 10. Remote repositories

```bash
# Xem danh sách remote
git remote -v

# Thêm remote
git remote add origin https://github.com/username/repo.git

# Đổi URL remote
git remote set-url origin https://github.com/username/new-repo.git

# Xóa remote
git remote remove origin

# Đổi tên remote
git remote rename origin upstream
```

### 11. Xóa và di chuyển files

```bash
# Xóa file
git rm filename.txt
git commit -m "Xóa file không cần thiết"

# Xóa file khỏi Git nhưng giữ trong thư mục
git rm --cached filename.txt

# Di chuyển/đổi tên file
git mv oldname.txt newname.txt
git commit -m "Đổi tên file"
```

## Workflow cơ bản hàng ngày

### Bắt đầu ngày làm việc:

```bash
# 1. Pull code mới nhất
git pull

# 2. Kiểm tra trạng thái
git status

# 3. Tạo/chuyển sang branch làm việc
git checkout -b feature/new-feature
```

### Trong khi làm việc:

```bash
# 1. Làm việc, chỉnh sửa files...

# 2. Kiểm tra thay đổi
git status
git diff

# 3. Thêm thay đổi vào staging
git add .

# 4. Commit
git commit -m "Thêm chức năng X"

# 5. Lặp lại 1-4 khi cần
```

### Kết thúc ngày:

```bash
# 1. Push code lên GitHub
git push -u origin feature/new-feature

# 2. Tạo Pull Request trên GitHub (nếu cần)
```

## .gitignore - Bỏ qua files không cần thiết

Tạo file `.gitignore` trong thư mục gốc project:

```bash
# .gitignore

# Dependency directories
node_modules/
venv/
__pycache__/

# Build files
dist/
build/
*.exe
*.o

# IDE
.vscode/
.idea/
*.swp

# Environment variables
.env
.env.local

# OS files
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Temporary files
*.tmp
*.temp
```

**Lưu ý:** Files đã được commit trước đó sẽ không bị ignore. Để ignore chúng:

```bash
git rm --cached filename
git commit -m "Remove file from tracking"
```

## Bài tập thực hành

### Bài 1: Tạo Repository đầu tiên

**Mục tiêu:** Tạo một project mới và đưa lên GitHub

**Các bước:**

1. Tạo repository trên GitHub (không tick "Initialize with README")
2. Tạo thư mục project local:
```bash
mkdir my-first-project
cd my-first-project
git init
```

3. Tạo file README.md:
```bash
echo "# My First Project" > README.md
```

4. Commit và push:
```bash
git add README.md
git commit -m "Initial commit"
git remote add origin https://github.com/your-username/my-first-project.git
git push -u origin main
```

**Kiểm tra:** Vào GitHub và xem repository của bạn đã có file README.md chưa.

### Bài 2: Workflow cơ bản

**Mục tiêu:** Thực hành workflow add-commit-push

**Các bước:**

1. Tạo file `index.html`:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello World</title>
</head>
<body>
    <h1>Hello, Git!</h1>
</body>
</html>
```

2. Thêm và commit:
```bash
git add index.html
git status  # Kiểm tra
git commit -m "Thêm trang index.html"
```

3. Sửa file `index.html` (thêm một đoạn text):
```html
<p>This is my first Git project.</p>
```

4. Xem thay đổi:
```bash
git diff
```

5. Commit và push:
```bash
git add index.html
git commit -m "Thêm mô tả vào trang chủ"
git push
```

**Kiểm tra:**
- Chạy `git log --oneline` để xem 2 commits
- Vào GitHub xem file index.html

### Bài 3: Làm việc với .gitignore

**Mục tiêu:** Hiểu cách bỏ qua files không cần thiết

**Các bước:**

1. Tạo file `.env`:
```bash
echo "API_KEY=secret123" > .env
```

2. Kiểm tra status:
```bash
git status  # Sẽ thấy .env là untracked
```

3. Tạo `.gitignore`:
```bash
echo ".env" > .gitignore
```

4. Kiểm tra lại:
```bash
git status  # .env không còn xuất hiện
```

5. Commit .gitignore:
```bash
git add .gitignore
git commit -m "Thêm .gitignore"
git push
```

**Kiểm tra:** File .env không xuất hiện trên GitHub.

### Bài 4: Clone và Pull

**Mục tiêu:** Làm việc với repository từ nhiều nơi

**Các bước:**

1. Clone repository vào thư mục khác:
```bash
cd /tmp
git clone https://github.com/your-username/my-first-project.git test-clone
cd test-clone
```

2. Sửa file và push:
```bash
echo "<p>Edited from clone</p>" >> index.html
git add index.html
git commit -m "Sửa từ clone"
git push
```

3. Quay lại thư mục gốc và pull:
```bash
cd ~/my-first-project
git pull
cat index.html  # Xem thay đổi đã được pull
```

**Kiểm tra:** Thay đổi từ clone đã xuất hiện trong thư mục gốc.

### Bài 5: Lịch sử và Diff

**Mục tiêu:** Xem lịch sử và so sánh thay đổi

**Các bước:**

1. Xem lịch sử:
```bash
git log --oneline
git log --graph --oneline --all
```

2. Tạo nhiều commits:
```bash
echo "Version 1" > version.txt
git add version.txt
git commit -m "Version 1"

echo "Version 2" > version.txt
git add version.txt
git commit -m "Version 2"

echo "Version 3" > version.txt
git add version.txt
git commit -m "Version 3"
```

3. Xem thay đổi giữa các commits:
```bash
# Lấy hash của 2 commits bất kỳ từ git log
git log --oneline  # Copy 2 commit hashes
git diff <commit-hash-1> <commit-hash-2>
```

4. Xem lịch sử của một file:
```bash
git log --oneline version.txt
git log -p version.txt  # Xem cả nội dung thay đổi
```

**Kiểm tra:** Hiểu được cách xem lịch sử và so sánh thay đổi.

## Checklist hoàn thành Phần 1

Bạn đã nắm được Phần 1 khi có thể:

- [ ] Giải thích được sự khác biệt giữa Git và GitHub
- [ ] Cấu hình được Git trên máy tính
- [ ] Giải thích được 3 vùng: Working Directory, Staging Area, Repository
- [ ] Tạo được repository mới và clone repository
- [ ] Sử dụng được git add, commit, push, pull
- [ ] Xem được lịch sử commits và thay đổi
- [ ] Tạo và sử dụng được .gitignore
- [ ] Hoàn thành được 5 bài tập thực hành

## Tiếp theo

Khi đã nắm vững Phần 1, hãy chuyển sang [Phần 2: Branching & Merging](./02-branching-merging.md) để học về quản lý branches và merge code!

---

**Tips:**
- Chạy `git status` thường xuyên để biết mình đang ở đâu
- Commit nhỏ và thường xuyên
- Viết commit message rõ ràng
- Pull trước khi bắt đầu làm việc mỗi ngày
