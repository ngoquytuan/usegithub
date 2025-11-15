# Phần 3: Collaboration & Pull Requests

## 📚 Mục lục
1. [Làm việc nhóm với Git](#làm-việc-nhóm-với-git)
2. [Fork và Clone](#fork-và-clone)
3. [Remote Repositories](#remote-repositories)
4. [Pull Requests](#pull-requests)
5. [Code Review](#code-review)
6. [Issues và Project Management](#issues-và-project-management)
7. [GitHub Teams & Organizations](#github-teams--organizations)
8. [Bài tập thực hành](#bài-tập-thực-hành)

## Làm việc nhóm với Git

### Các mô hình collaboration phổ biến:

#### 1. **Centralized Workflow**
- Tất cả đều push lên một branch (main)
- Đơn giản nhưng dễ conflict
- Phù hợp team nhỏ (2-3 người)

#### 2. **Feature Branch Workflow**
- Mỗi feature một branch
- Merge vào main qua Pull Request
- Phù hợp hầu hết các team

#### 3. **Forking Workflow**
- Mỗi người fork repository
- Contribute qua Pull Request từ fork
- Phù hợp open source projects

## Fork và Clone

### Fork là gì?

**Fork** là tạo một bản copy của repository về tài khoản GitHub của bạn.

```
Original repo:  github.com/original-owner/awesome-project
Your fork:      github.com/your-username/awesome-project
```

### Khi nào cần Fork?

- Contribute vào open source projects
- Không có quyền write vào repo gốc
- Muốn thử nghiệm mà không ảnh hưởng repo gốc

### Workflow với Fork:

#### 1. Fork repository trên GitHub

Vào repo gốc → Click nút "Fork" → Chọn tài khoản của bạn

#### 2. Clone fork về máy:

```bash
# Clone fork của bạn
git clone https://github.com/your-username/awesome-project.git
cd awesome-project
```

#### 3. Thêm upstream remote:

```bash
# Thêm repo gốc làm upstream
git remote add upstream https://github.com/original-owner/awesome-project.git

# Kiểm tra
git remote -v
# origin    https://github.com/your-username/awesome-project.git (fetch)
# origin    https://github.com/your-username/awesome-project.git (push)
# upstream  https://github.com/original-owner/awesome-project.git (fetch)
# upstream  https://github.com/original-owner/awesome-project.git (push)
```

#### 4. Sync với upstream:

```bash
# Lấy thay đổi mới nhất từ upstream
git fetch upstream

# Merge vào branch main của bạn
git checkout main
git merge upstream/main

# Push lên fork của bạn
git push origin main
```

#### 5. Tạo feature branch:

```bash
git checkout -b feature/add-new-feature
# ... làm việc ...
git add .
git commit -m "Add new feature"
git push origin feature/add-new-feature
```

#### 6. Tạo Pull Request:

Vào fork của bạn trên GitHub → Click "New Pull Request" → Chọn branch → Create Pull Request

## Remote Repositories

### Làm việc với nhiều remotes:

```bash
# Xem danh sách remotes
git remote -v

# Thêm remote mới
git remote add <name> <url>

# Ví dụ: Thêm remote của teammate
git remote add teammate https://github.com/teammate/project.git

# Fetch từ remote cụ thể
git fetch teammate

# Merge branch từ remote khác
git merge teammate/feature-branch

# Xóa remote
git remote remove teammate

# Đổi tên remote
git remote rename old-name new-name

# Xem thông tin chi tiết về remote
git remote show origin
```

### Fetch vs Pull:

#### Fetch (an toàn hơn):

```bash
# Lấy thay đổi nhưng không merge
git fetch origin

# Xem thay đổi
git log origin/main

# Merge khi sẵn sàng
git merge origin/main
```

#### Pull (fetch + merge):

```bash
# Fetch và merge cùng lúc
git pull origin main

# Pull với rebase
git pull --rebase origin main
```

### Tracking branches:

```bash
# Tạo branch theo dõi remote branch
git checkout -b feature/login origin/feature/login

# Hoặc
git checkout --track origin/feature/login

# Xem tracking info
git branch -vv
```

## Pull Requests

### Pull Request là gì?

**Pull Request (PR)** là một yêu cầu merge code từ branch này sang branch khác, kèm theo code review.

### Workflow Pull Request chuẩn:

#### 1. Tạo feature branch:

```bash
git checkout main
git pull origin main
git checkout -b feature/user-profile
```

#### 2. Làm việc và commit:

```bash
# Làm việc...
git add .
git commit -m "Add user profile page"

# Commit thêm nếu cần
git commit -m "Add profile edit functionality"
```

#### 3. Push lên remote:

```bash
git push -u origin feature/user-profile
```

#### 4. Tạo Pull Request trên GitHub:

Vào repository → Tab "Pull Requests" → "New Pull Request"

**Điền thông tin PR:**
```
Title: Add user profile page

Description:
## What
- Add user profile page with avatar
- Add profile edit functionality
- Add profile settings

## Why
Users need to view and edit their profiles

## How
- Created ProfilePage component
- Integrated with UserAPI
- Added form validation

## Testing
- Tested on Chrome, Firefox
- Unit tests added
- Manual testing completed

## Screenshots
[Attach screenshots if applicable]
```

#### 5. Request reviewers:

- Chọn teammates để review
- Assign labels (feature, bug, enhancement)
- Link đến issue nếu có

#### 6. Respond to review comments:

```bash
# Sửa theo feedback
# ... edit files ...
git add .
git commit -m "Address review comments"
git push
# PR tự động cập nhật
```

#### 7. Merge Pull Request:

Sau khi approved → Click "Merge Pull Request" → Chọn merge strategy

**Merge strategies trên GitHub:**
- **Create a merge commit**: No-FF merge
- **Squash and merge**: Gộp tất cả commits
- **Rebase and merge**: Rebase rồi fast-forward

#### 8. Dọn dẹp sau merge:

```bash
# Xóa branch remote (có thể làm trên GitHub)
git push origin --delete feature/user-profile

# Chuyển về main và pull
git checkout main
git pull

# Xóa branch local
git branch -d feature/user-profile
```

### Draft Pull Request:

Dùng khi PR chưa sẵn sàng review:

```bash
# Push code
git push -u origin feature/experimental

# Trên GitHub: Create Draft Pull Request
# Khi sẵn sàng: "Ready for review"
```

### Pull Request templates:

Tạo file `.github/pull_request_template.md`:

```markdown
## Description
<!-- Describe your changes -->

## Type of change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests
- [ ] All tests pass locally

## Related Issue
Closes #(issue number)

## Screenshots (if applicable)
```

## Code Review

### Vai trò của reviewer:

1. **Kiểm tra code quality**
2. **Tìm bugs và vấn đề tiềm ẩn**
3. **Đảm bảo tuân thủ coding standards**
4. **Chia sẻ kiến thức**

### Cách review hiệu quả:

#### 1. Xem tổng quan:

```bash
# Clone và checkout PR branch (nếu cần)
git fetch origin pull/123/head:pr-123
git checkout pr-123

# Hoặc dùng GitHub CLI
gh pr checkout 123
```

#### 2. Review trên GitHub:

- Xem "Files changed" tab
- Click dòng code để comment
- Sử dụng suggestions:

```suggestion
const greeting = "Hello, World!";
```

#### 3. Các loại comments:

**Request changes:**
```
❌ This function has a potential memory leak.
Please add cleanup in useEffect.
```

**Suggestions:**
```
💡 Consider using `useMemo` here to optimize performance.
```

**Questions:**
```
❓ Why did you choose this approach over X?
```

**Praise:**
```
✅ Nice refactoring! This is much more readable.
```

#### 4. Submit review:

- **Comment**: Chỉ comment, không approve/reject
- **Approve**: Code tốt, có thể merge
- **Request changes**: Cần sửa trước khi merge

### Best practices cho reviewers:

1. **Review nhanh** (trong 24h)
2. **Constructive feedback** (đưa ra giải pháp, không chỉ trích)
3. **Tập trung vào logic**, không quá chú ý style (dùng linter)
4. **Kiểm tra tests**
5. **Review từng commit** nếu PR lớn

### Best practices cho authors:

1. **PR nhỏ** (< 400 dòng code)
2. **Self-review trước khi submit**
3. **Viết description rõ ràng**
4. **Trả lời comments nhanh chóng**
5. **Resolve conversations** sau khi sửa
6. **Rebase/squash** nếu quá nhiều commits mess

## Issues và Project Management

### GitHub Issues:

#### Tạo Issue:

```markdown
Title: Login button not working on mobile

## Description
The login button on mobile devices doesn't respond to clicks.

## Steps to Reproduce
1. Open site on mobile (iOS Safari)
2. Click login button
3. Nothing happens

## Expected Behavior
Should open login modal

## Actual Behavior
Button doesn't respond

## Environment
- Device: iPhone 12
- OS: iOS 15
- Browser: Safari

## Screenshots
[Attach screenshot]

## Possible Solution
Might be z-index issue with overlay
```

#### Labels:

```
bug          - Lỗi cần sửa
enhancement  - Tính năng mới
documentation- Liên quan docs
good first issue - Phù hợp beginners
help wanted  - Cần help từ community
priority: high - Ưu tiên cao
```

#### Milestones:

Nhóm issues theo mục tiêu/phiên bản:
- v1.0.0 Release
- Q1 2024 Features
- Bug Fixes Sprint 1

#### Assign và mention:

```markdown
@username can you take a look at this?

Fixes #123
Closes #456
Resolves #789
```

### GitHub Projects:

Kanban board để quản lý tasks:

**Columns:**
- 📋 To Do
- 🏃 In Progress
- 👀 In Review
- ✅ Done

**Automation:**
- Issue tạo → auto vào "To Do"
- PR created → auto vào "In Review"
- PR merged → auto vào "Done"

## GitHub Teams & Organizations

### Organizations:

Nhóm nhiều repositories và users:

```
Organization: my-company
├── Repositories
│   ├── frontend
│   ├── backend
│   └── mobile-app
└── Teams
    ├── Frontend Team
    ├── Backend Team
    └── DevOps Team
```

### Teams:

- Quản lý permissions theo team
- @mention toàn team
- Team discussions

### Repository permissions:

- **Read**: Chỉ xem, clone
- **Triage**: Quản lý issues/PRs
- **Write**: Push code
- **Maintain**: Quản lý repo (không xóa)
- **Admin**: Full control

### Branch protection rules:

Settings → Branches → Add rule:

```
✅ Require pull request before merging
  ✅ Require approvals (minimum 2)
  ✅ Dismiss stale reviews

✅ Require status checks to pass
  ✅ CI/CD pipeline
  ✅ Code coverage > 80%

✅ Require conversation resolution

✅ Require linear history

✅ Restrict who can push (only admins)
```

## Bài tập thực hành

### Bài 1: Fork và contribute

**Mục tiêu:** Học workflow với fork

**Các bước:**

1. Fork một public repository (hoặc tự tạo một repo để practice)

2. Clone fork:
```bash
git clone https://github.com/your-username/forked-repo.git
cd forked-repo
```

3. Thêm upstream:
```bash
git remote add upstream https://github.com/original-owner/original-repo.git
git remote -v
```

4. Tạo feature branch:
```bash
git checkout -b feature/add-readme-section
```

5. Thêm nội dung:
```bash
echo "## New Section" >> README.md
echo "This is a new section I added." >> README.md
git add README.md
git commit -m "Add new section to README"
```

6. Push và tạo PR:
```bash
git push origin feature/add-readme-section
```

7. Sync với upstream:
```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

**Kiểm tra:** Fork của bạn có branch mới và PR được tạo.

### Bài 2: Pull Request workflow

**Mục tiêu:** Thực hành full PR workflow

**Scenario:** Bạn và một người bạn (hoặc tự tạo 2 accounts) làm chung project.

**Các bước:**

1. Tạo repository và clone:
```bash
mkdir team-project
cd team-project
git init
echo "# Team Project" > README.md
git add README.md
git commit -m "Initial commit"
# Push lên GitHub
```

2. Person A: Tạo feature:
```bash
git checkout -b feature/add-homepage
echo "<h1>Homepage</h1>" > index.html
git add index.html
git commit -m "Add homepage"
git push -u origin feature/add-homepage
```

3. Tạo Pull Request trên GitHub với description đầy đủ

4. Person B: Review code
   - Comment vài suggestions
   - Request changes

5. Person A: Sửa theo feedback:
```bash
echo "<p>Welcome to our site</p>" >> index.html
git add index.html
git commit -m "Add welcome message"
git push
```

6. Person B: Approve và merge

7. Person A: Cleanup:
```bash
git checkout main
git pull
git branch -d feature/add-homepage
```

**Kiểm tra:** PR được merge, branch đã xóa, main có homepage.

### Bài 3: Giải quyết merge conflicts trong PR

**Mục tiêu:** Xử lý conflicts trong PR

**Các bước:**

1. Tạo file base:
```bash
cat > config.js << 'EOF'
const config = {
    version: "1.0.0",
    apiUrl: "https://api.example.com"
};
EOF
git add config.js
git commit -m "Add config"
git push
```

2. Branch A: Sửa config:
```bash
git checkout -b feature/update-config-a
# Sửa version thành "1.1.0"
sed -i 's/1.0.0/1.1.0/' config.js
git add config.js
git commit -m "Update version to 1.1.0"
git push -u origin feature/update-config-a
```

3. Merge branch A vào main (trên GitHub)

4. Branch B (từ main cũ): Cũng sửa config:
```bash
git checkout main
git checkout HEAD~1  # Quay lại commit trước khi merge A
git checkout -b feature/update-config-b
# Sửa apiUrl
sed -i 's|api.example.com|api.newdomain.com|' config.js
git add config.js
git commit -m "Update API URL"
git push -u origin feature/update-config-b
```

5. Tạo PR cho branch B → Sẽ có conflict

6. Giải quyết conflict:
```bash
git checkout feature/update-config-b
git fetch origin
git merge origin/main
# Resolve conflict: giữ cả 2 thay đổi
# version: "1.1.0"
# apiUrl: "https://api.newdomain.com"
git add config.js
git commit -m "Resolve merge conflict"
git push
```

7. Merge PR

**Kiểm tra:** Config cuối cùng có cả 2 thay đổi.

### Bài 4: Code Review practice

**Mục tiêu:** Thực hành review code

**Các bước:**

1. Tạo PR với code có vấn đề cố ý:
```javascript
// calculator.js
function divide(a, b) {
    return a / b;  // Bug: không check b = 0
}

function calculate(op, a, b) {
    if(op == "divide") {  // Bad: dùng == thay vì ===
        return divide(a, b)
    }
}
```

2. Review và comment:
```
Line 2: Please add validation for division by zero.

Line 5: Use strict equality (===) instead of ==.

Suggestion:
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}
```

3. Request changes

4. Author sửa code:
```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}

function calculate(op, a, b) {
    if (op === "divide") {
        return divide(a, b);
    }
}
```

5. Reviewer approve

**Kiểm tra:** Đã practice được cả vai trò author và reviewer.

### Bài 5: Issues và Projects

**Mục tiêu:** Quản lý tasks với Issues và Projects

**Các bước:**

1. Tạo GitHub Project:
   - Vào repository → Projects → New Project
   - Tên: "Website Development"
   - Template: Kanban

2. Tạo issues:

**Issue 1:**
```markdown
Title: Create homepage

Labels: enhancement, frontend
Milestone: v1.0.0

Description:
- [ ] Design homepage layout
- [ ] Implement header
- [ ] Implement footer
- [ ] Add responsive design
```

**Issue 2:**
```markdown
Title: Setup database

Labels: enhancement, backend
Milestone: v1.0.0

Description:
- [ ] Choose database
- [ ] Create schema
- [ ] Setup migrations
- [ ] Add seed data
```

3. Add issues to project board

4. Tạo branch từ issue:
```bash
git checkout -b 1-create-homepage  # 1 là issue number
```

5. Commit với issue reference:
```bash
git commit -m "Add homepage layout

Addresses #1"
```

6. PR description:
```markdown
Closes #1

## Changes
- Added homepage layout
- Implemented header and footer
- Added responsive design
```

7. Khi merge PR, issue tự động đóng

**Kiểm tra:** Issue được đóng tự động khi PR merge, project board cập nhật.

### Bài 6: Branch protection

**Mục tiêu:** Thiết lập quy tắc bảo vệ branch

**Các bước:**

1. Vào Settings → Branches → Add branch protection rule

2. Branch name pattern: `main`

3. Enable:
   - ✅ Require pull request before merging
   - ✅ Require approvals (1)
   - ✅ Require conversation resolution

4. Thử push trực tiếp lên main:
```bash
git checkout main
echo "test" >> README.md
git add README.md
git commit -m "Test direct push"
git push
# Sẽ bị reject!
```

5. Tạo PR đúng cách:
```bash
git checkout -b fix/update-readme
git push -u origin fix/update-readme
# Tạo PR trên GitHub
```

**Kiểm tra:** Không thể push trực tiếp vào main, phải qua PR.

## Checklist hoàn thành Phần 3

Bạn đã nắm được Phần 3 khi có thể:

- [ ] Giải thích được sự khác biệt giữa fork và clone
- [ ] Thực hiện workflow fork → PR → merge
- [ ] Làm việc với nhiều remotes
- [ ] Tạo Pull Request với description đầy đủ
- [ ] Review code và đưa feedback constructive
- [ ] Tạo và quản lý Issues
- [ ] Sử dụng GitHub Projects để quản lý tasks
- [ ] Thiết lập branch protection rules
- [ ] Hoàn thành được 6 bài tập thực hành

## Câu hỏi ôn tập

1. Khi nào nên fork repository thay vì clone trực tiếp?
2. Sự khác biệt giữa `git fetch` và `git pull`?
3. PR nên có bao nhiêu dòng code để dễ review?
4. Làm thế nào để link PR với Issue?
5. Các loại merge strategies trên GitHub là gì?

## Tiếp theo

Bây giờ bạn đã biết làm việc nhóm với GitHub! Tiếp theo, hãy học [Phần 4: Advanced Git Techniques](./04-advanced.md) để nâng cao kỹ năng Git của bạn!

---

**Tips:**
- PR nhỏ, review nhanh, merge nhanh
- Viết description PR rõ ràng, đầy đủ
- Review code của người khác để học hỏi
- Sử dụng issues để track bugs và features
- Thiết lập branch protection để bảo vệ code chính
- Communication is key - comment, discuss, explain!
