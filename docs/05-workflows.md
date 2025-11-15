# Phần 5: GitHub Workflows & Best Practices

## 📚 Mục lục
1. [Git Flow](#git-flow)
2. [GitHub Flow](#github-flow)
3. [Trunk-Based Development](#trunk-based-development)
4. [Semantic Versioning](#semantic-versioning)
5. [Commit Message Conventions](#commit-message-conventions)
6. [.gitignore Best Practices](#gitignore-best-practices)
7. [GitHub Actions cơ bản](#github-actions-cơ-bản)
8. [Security Best Practices](#security-best-practices)
9. [Performance Tips](#performance-tips)
10. [Bài tập thực hành](#bài-tập-thực-hành)

## Git Flow

### Git Flow là gì?

Workflow phổ biến với nhiều types of branches, phù hợp dự án có release cycles rõ ràng.

### Branch structure:

```
main (production)
├── develop (integration)
├── feature/* (features)
├── release/* (pre-production)
└── hotfix/* (emergency fixes)
```

### Workflow chi tiết:

#### 1. Main branches:

```bash
# main: Production code (luôn stable)
# develop: Integration branch (latest development)

# Tạo develop từ main
git checkout -b develop main
git push -u origin develop
```

#### 2. Feature branches:

```bash
# Luôn branch từ develop
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# Làm việc...
git add .
git commit -m "feat: add user authentication"

# Push và tạo PR vào develop
git push -u origin feature/user-authentication
# Create PR: feature/user-authentication → develop
```

#### 3. Release branches:

```bash
# Khi develop sẵn sàng release
git checkout develop
git checkout -b release/1.2.0

# Chỉ fix bugs, không thêm features
# Bump version, update changelog
git commit -am "chore: bump version to 1.2.0"

# Merge vào main
git checkout main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release version 1.2.0"

# Merge lại vào develop
git checkout develop
git merge --no-ff release/1.2.0

# Xóa release branch
git branch -d release/1.2.0
```

#### 4. Hotfix branches:

```bash
# Fix bug trên production
git checkout main
git checkout -b hotfix/critical-security-fix

# Fix bug
git commit -am "fix: critical security vulnerability"

# Merge vào main
git checkout main
git merge --no-ff hotfix/critical-security-fix
git tag -a v1.2.1 -m "Hotfix: security patch"

# Merge vào develop
git checkout develop
git merge --no-ff hotfix/critical-security-fix

# Xóa hotfix branch
git branch -d hotfix/critical-security-fix
```

### Ưu điểm:
- Rõ ràng, có cấu trúc
- Phù hợp với scheduled releases
- Dễ maintain nhiều versions

### Nhược điểm:
- Phức tạp cho dự án nhỏ
- Overhead cho continuous deployment

## GitHub Flow

### GitHub Flow là gì?

Workflow đơn giản hơn, phù hợp continuous deployment.

### Workflow:

```
main (always deployable)
└── feature/* (short-lived branches)
```

#### Quy trình:

```bash
# 1. Tạo branch từ main
git checkout main
git pull origin main
git checkout -b feature/add-payment

# 2. Commit thường xuyên
git commit -am "Add payment gateway integration"
git commit -am "Add payment tests"

# 3. Push và tạo PR sớm (có thể là Draft)
git push -u origin feature/add-payment
# Create Pull Request

# 4. Discuss và review
# Team review, CI runs, discussions

# 5. Deploy branch để test (optional)
# Deploy feature/add-payment to staging

# 6. Merge vào main
# Click "Merge" on GitHub

# 7. Deploy main ngay lập tức
# Auto-deploy to production

# 8. Xóa branch
git branch -d feature/add-payment
git push origin --delete feature/add-payment
```

### Nguyên tắc:

1. **Main luôn deployable**
2. **Branch names mô tả rõ ràng**
3. **Tạo PR sớm** (Draft PR để feedback sớm)
4. **Deploy từ branch** để test trước khi merge
5. **Merge = deploy** to production

### Ưu điểm:
- Đơn giản, dễ hiểu
- Phù hợp continuous deployment
- Feedback nhanh

### Nhược điểm:
- Cần CI/CD tốt
- Không phù hợp scheduled releases

## Trunk-Based Development

### Trunk-Based Development là gì?

Developers commit trực tiếp hoặc qua short-lived branches vào trunk (main).

### Workflow:

```bash
# Option 1: Commit trực tiếp vào main (với feature flags)
git checkout main
git pull origin main
# Make small changes
git commit -am "feat: add new button (behind feature flag)"
git push origin main

# Option 2: Short-lived branches (< 1 day)
git checkout -b quick-fix
# Make changes
git commit -am "fix: button alignment"
git push -u origin quick-fix
# Create PR, merge ngay (trong vài giờ)
```

### Feature Flags:

```javascript
// Tính năng mới với feature flag
const FEATURES = {
    newPaymentGateway: process.env.ENABLE_NEW_PAYMENT === 'true'
};

function processPayment(order) {
    if (FEATURES.newPaymentGateway) {
        return newPaymentGateway(order);
    } else {
        return oldPaymentGateway(order);
    }
}
```

### Ưu điểm:
- Integration liên tục
- Ít merge conflicts
- Deploy thường xuyên

### Nhược điểm:
- Cần discipline cao
- Cần feature flags infrastructure
- Cần automated testing mạnh

## So sánh Workflows:

| Workflow | Phù hợp | Complexity | Release Style |
|----------|---------|------------|---------------|
| **Git Flow** | Enterprise, scheduled releases | Cao | Planned releases |
| **GitHub Flow** | Startups, continuous deployment | Thấp | Continuous |
| **Trunk-Based** | Mature teams, high automation | Trung bình | Continuous |

**Khuyến nghị:**
- **Bắt đầu**: GitHub Flow
- **Enterprise**: Git Flow
- **Advanced teams**: Trunk-Based

## Semantic Versioning

### SemVer format:

```
MAJOR.MINOR.PATCH

Example: 2.4.1
         │ │ │
         │ │ └─ PATCH: Bug fixes (backward compatible)
         │ └─── MINOR: New features (backward compatible)
         └───── MAJOR: Breaking changes
```

### Quy tắc:

#### PATCH (2.4.0 → 2.4.1):
- Bug fixes
- Security patches
- Performance improvements
- Không thay đổi API

```bash
git tag -a v2.4.1 -m "Fix: memory leak in user service"
```

#### MINOR (2.4.1 → 2.5.0):
- Thêm features mới
- Backward compatible
- Có thể deprecate features cũ

```bash
git tag -a v2.5.0 -m "Add: OAuth2 authentication support"
```

#### MAJOR (2.5.0 → 3.0.0):
- Breaking changes
- Remove deprecated features
- API changes

```bash
git tag -a v3.0.0 -m "Breaking: new authentication system"
```

### Pre-release versions:

```
1.0.0-alpha    # Alpha release
1.0.0-alpha.1  # Alpha 1
1.0.0-beta     # Beta release
1.0.0-beta.2   # Beta 2
1.0.0-rc.1     # Release candidate 1
1.0.0          # Final release
```

### Ví dụ changelog:

```markdown
# Changelog

## [2.5.0] - 2024-01-15

### Added
- OAuth2 authentication support
- User profile pictures
- Dark mode theme

### Changed
- Improved database query performance
- Updated UI components library

### Deprecated
- Old API v1 endpoints (will remove in v3.0.0)

### Fixed
- Memory leak in user service
- Button alignment on mobile

## [2.4.1] - 2024-01-08

### Fixed
- Critical security vulnerability in auth
```

## Commit Message Conventions

### Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types:

```
feat:     Tính năng mới
fix:      Sửa bug
docs:     Thay đổi documentation
style:    Code formatting (không ảnh hưởng logic)
refactor: Refactor code
perf:     Cải thiện performance
test:     Thêm/sửa tests
chore:    Maintenance tasks (build, dependencies...)
ci:       CI/CD changes
build:    Build system changes
revert:   Revert commit trước
```

### Ví dụ:

#### Commit đơn giản:

```bash
git commit -m "feat: add user login functionality"
git commit -m "fix: resolve null pointer in payment service"
git commit -m "docs: update API documentation"
```

#### Commit với scope:

```bash
git commit -m "feat(auth): add OAuth2 support"
git commit -m "fix(payment): handle invalid card numbers"
git commit -m "style(ui): format button components"
```

#### Commit đầy đủ:

```bash
git commit -m "feat(auth): add two-factor authentication

Implement 2FA using TOTP algorithm:
- Add QR code generation for setup
- Verify TOTP codes during login
- Store encrypted backup codes

Closes #123"
```

#### Breaking change:

```bash
git commit -m "feat(api)!: redesign authentication API

BREAKING CHANGE: Authentication endpoints have been redesigned.
Old /auth/login endpoint is removed. Use /api/v2/auth/login instead.

Migration guide: docs/migration-v2.md"
```

### Ưu điểm Conventional Commits:

1. **Tự động generate changelog**
2. **Tự động semantic versioning**
3. **Dễ filter commits** (git log --grep="feat")
4. **Dễ hiểu lịch sử**

### Template commit message:

```bash
# Tạo template
cat > ~/.gitmessage << 'EOF'
# <type>(<scope>): <subject>
#
# <body>
#
# <footer>
#
# Types: feat, fix, docs, style, refactor, perf, test, chore
# Scope: module/component name
# Subject: imperative, lowercase, no period
# Body: explain what and why (not how)
# Footer: issue references, breaking changes
EOF

# Áp dụng template
git config --global commit.template ~/.gitmessage
```

## .gitignore Best Practices

### Cấu trúc .gitignore tốt:

```bash
# ========================================
# Operating System Files
# ========================================
# macOS
.DS_Store
.AppleDouble
.LSOverride

# Windows
Thumbs.db
ehthumbs.db
Desktop.ini

# Linux
*~
.directory

# ========================================
# IDE & Editor Files
# ========================================
# VS Code
.vscode/
*.code-workspace

# JetBrains IDEs
.idea/
*.iml

# Vim
*.swp
*.swo
*~

# Sublime Text
*.sublime-project
*.sublime-workspace

# ========================================
# Language & Framework Specific
# ========================================
# Node.js
node_modules/
npm-debug.log
yarn-error.log
.pnp/
.pnp.js

# Python
__pycache__/
*.py[cod]
*$py.class
venv/
env/
.env

# Java
*.class
*.jar
*.war
target/

# Go
*.exe
*.test
vendor/

# ========================================
# Build & Distribution
# ========================================
dist/
build/
out/
*.o
*.so
*.dll

# ========================================
# Logs & Databases
# ========================================
*.log
logs/
*.sql
*.sqlite
*.db

# ========================================
# Environment & Secrets
# ========================================
.env
.env.local
.env.*.local
secrets.yml
credentials.json

# ========================================
# Test Coverage
# ========================================
coverage/
.nyc_output/
*.lcov

# ========================================
# Temporary Files
# ========================================
*.tmp
*.temp
*.cache
.cache/

# ========================================
# Project Specific
# ========================================
# (Add your project-specific ignores here)
uploads/
public/uploads/
```

### Global gitignore (OS/IDE files):

```bash
# Tạo global gitignore
cat > ~/.gitignore_global << 'EOF'
# OS
.DS_Store
Thumbs.db

# Editors
.vscode/
.idea/
*.swp
EOF

git config --global core.excludesfile ~/.gitignore_global
```

### Kiểm tra file có bị ignore không:

```bash
# Check một file
git check-ignore -v filename.txt

# Check nhiều files
git check-ignore -v **/*.log
```

### Untrack file đã commit:

```bash
# Xóa khỏi Git nhưng giữ file
git rm --cached .env

# Xóa thư mục
git rm --cached -r node_modules/

# Commit
git commit -m "chore: remove tracked files that should be ignored"
```

## GitHub Actions cơ bản

### CI/CD với GitHub Actions:

#### 1. CI - Continuous Integration:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Run linter
      run: npm run lint

    - name: Run tests
      run: npm test

    - name: Run build
      run: npm run build

    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage/lcov.info
```

#### 2. CD - Continuous Deployment:

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Build
      run: npm run build

    - name: Deploy to production
      env:
        DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
      run: |
        npm run deploy:production
```

#### 3. Auto-assign reviewers:

```yaml
# .github/workflows/auto-assign.yml
name: Auto Assign Reviewers

on:
  pull_request:
    types: [opened, ready_for_review]

jobs:
  assign-reviewers:
    runs-on: ubuntu-latest
    steps:
    - uses: kentaro-m/auto-assign-action@v1.2.1
      with:
        repo-token: "${{ secrets.GITHUB_TOKEN }}"
```

#### 4. Semantic Release (tự động versioning):

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Semantic Release
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
      run: npx semantic-release
```

### Secrets management:

```bash
# Thêm secrets trên GitHub:
# Settings → Secrets and variables → Actions → New repository secret

# Sử dụng trong workflow:
env:
  API_KEY: ${{ secrets.API_KEY }}
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

## Security Best Practices

### 1. KHÔNG commit secrets:

```bash
# ❌ BAD
git commit -m "Add API key: sk-abc123xyz"

# ✅ GOOD - Dùng environment variables
# .env (trong .gitignore)
API_KEY=sk-abc123xyz

# code
const apiKey = process.env.API_KEY;
```

### 2. Scan cho secrets đã commit:

```bash
# Cài đặt git-secrets
git secrets --install
git secrets --register-aws

# Scan lịch sử
git secrets --scan-history

# Hoặc dùng gitleaks
docker run -v $(pwd):/repo zricethezav/gitleaks:latest detect --source /repo
```

### 3. Signed commits:

```bash
# Setup GPG key
gpg --full-generate-key

# List keys
gpg --list-secret-keys --keyid-format LONG

# Configure Git
git config --global user.signingkey <GPG-KEY-ID>
git config --global commit.gpgsign true

# Commit (tự động sign)
git commit -m "feat: signed commit"

# Verify
git log --show-signature
```

### 4. Branch protection:

Settings → Branches → Branch protection rules:
```
✅ Require pull request reviews
✅ Require status checks to pass
✅ Require signed commits
✅ Require linear history
✅ Include administrators
```

### 5. Dependabot:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

## Performance Tips

### 1. Shallow clone (cho CI/CD):

```bash
# Clone chỉ commit gần nhất
git clone --depth 1 https://github.com/user/repo.git

# Fetch thêm nếu cần
git fetch --unshallow
```

### 2. Sparse checkout (chỉ lấy files cần thiết):

```bash
git clone --no-checkout https://github.com/user/monorepo.git
cd monorepo
git sparse-checkout init --cone
git sparse-checkout set services/api
git checkout main
```

### 3. Partial clone (không tải blobs ngay):

```bash
git clone --filter=blob:none https://github.com/user/large-repo.git
```

### 4. Git LFS (Large File Storage):

```bash
# Cài Git LFS
git lfs install

# Track file types
git lfs track "*.psd"
git lfs track "*.zip"
git lfs track "*.mp4"

# Commit .gitattributes
git add .gitattributes
git commit -m "chore: configure Git LFS"
```

### 5. Cleanup và optimize:

```bash
# Cleanup unnecessary files
git gc --aggressive --prune=now

# Remove unreachable objects
git prune

# Optimize repository
git repack -a -d --depth=250 --window=250
```

### 6. Large repository tips:

```bash
# Tìm files lớn nhất trong lịch sử
git rev-list --objects --all |
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' |
  sed -n 's/^blob //p' |
  sort --numeric-sort --key=2 |
  tail -n 10

# Remove file khỏi toàn bộ lịch sử (CẨNTHẬN!)
git filter-branch --tree-filter 'rm -f large-file.zip' HEAD
```

## Bài tập thực hành

### Bài 1: Implement GitHub Flow

**Mục tiêu:** Thực hành GitHub Flow workflow

**Các bước:**

1. Setup repository:
```bash
mkdir github-flow-practice
cd github-flow-practice
git init
echo "# My App" > README.md
git add README.md
git commit -m "feat: initial commit"
git push -u origin main
```

2. Feature 1:
```bash
git checkout -b feature/homepage
echo "<h1>Homepage</h1>" > index.html
git add index.html
git commit -m "feat(homepage): add homepage"
git push -u origin feature/homepage
# Create PR, review, merge
```

3. Feature 2 (parallel):
```bash
git checkout main
git pull
git checkout -b feature/about
echo "<h1>About</h1>" > about.html
git add about.html
git commit -m "feat(about): add about page"
git push -u origin feature/about
# Create PR, review, merge
```

**Kiểm tra:** Main branch có cả homepage và about page.

### Bài 2: Semantic Versioning

**Mục tiêu:** Practice versioning

**Scenario:**

```bash
# v1.0.0 - Initial release
git tag -a v1.0.0 -m "Release: initial version"

# Add feature (backward compatible)
echo "function newFeature() {}" >> app.js
git commit -am "feat: add new feature"
git tag -a v1.1.0 -m "Release: add new feature"

# Fix bug
echo "// fix bug" >> app.js
git commit -am "fix: resolve issue"
git tag -a v1.1.1 -m "Release: bug fix"

# Breaking change
echo "// breaking change" > app.js
git commit -am "feat!: redesign API

BREAKING CHANGE: API redesigned"
git tag -a v2.0.0 -m "Release: major version with breaking changes"

# View tags
git tag -l
```

**Kiểm tra:** Hiểu khi nào bump MAJOR, MINOR, PATCH.

### Bài 3: Conventional Commits

**Mục tiêu:** Viết commit messages chuẩn

**Các bước:**

```bash
# Setup commit template
git config commit.template ~/.gitmessage

# Practice different types
git commit -m "feat(auth): add login functionality"
git commit -m "fix(payment): handle null values"
git commit -m "docs(readme): update installation guide"
git commit -m "refactor(utils): simplify date formatting"
git commit -m "test(auth): add unit tests for login"
git commit -m "chore(deps): update dependencies"

# Full commit
git commit -m "feat(api): add user profile endpoint

Add GET /api/users/:id endpoint to retrieve user profiles.
Includes avatar URL and bio.

Closes #45"

# View formatted log
git log --oneline --grep="feat"
git log --oneline --grep="fix"
```

**Kiểm tra:** Commit messages rõ ràng, có cấu trúc.

### Bài 4: GitHub Actions CI

**Mục tiêu:** Setup CI pipeline

**Các bước:**

1. Tạo project với tests:
```bash
npm init -y
npm install --save-dev jest

# package.json
cat > package.json << 'EOF'
{
  "scripts": {
    "test": "jest",
    "lint": "echo 'Linting...' && exit 0"
  },
  "devDependencies": {
    "jest": "^29.0.0"
  }
}
EOF

# Test file
mkdir __tests__
cat > __tests__/sum.test.js << 'EOF'
const sum = (a, b) => a + b;

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
EOF
```

2. Tạo workflow:
```bash
mkdir -p .github/workflows
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run lint
    - run: npm test
EOF
```

3. Push và xem Actions tab

**Kiểm tra:** CI runs automatically on push.

### Bài 5: Comprehensive .gitignore

**Mục tiêu:** Tạo .gitignore đầy đủ

**Các bước:**

1. Tạo .gitignore:
```bash
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
vendor/

# Environment
.env
.env.local

# Build
dist/
build/

# Logs
*.log

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
EOF
```

2. Test:
```bash
mkdir node_modules
touch .env
echo "SECRET=123" > .env
git status  # .env không xuất hiện
```

3. Add global gitignore:
```bash
cat > ~/.gitignore_global << 'EOF'
.DS_Store
*.swp
.vscode/
EOF

git config --global core.excludesfile ~/.gitignore_global
```

**Kiểm tra:** Files sensitive không bị track.

### Bài 6: Branch protection + PR workflow

**Mục tiêu:** Full professional workflow

**Các bước:**

1. Setup branch protection (trên GitHub)

2. Thử push trực tiếp:
```bash
git checkout main
echo "test" >> README.md
git commit -am "test direct push"
git push  # REJECTED!
```

3. Tạo PR đúng cách:
```bash
git checkout -b feature/update-docs
echo "## Documentation" >> README.md
git commit -am "docs: update README"
git push -u origin feature/update-docs
# Create PR, request review
```

4. Address review comments:
```bash
echo "## More docs" >> README.md
git commit -am "docs: add more documentation"
git push
```

5. Merge sau khi approved

**Kiểm tra:** Cannot bypass branch protection, must use PR.

## Checklist hoàn thành Phần 5

Bạn đã nắm được Phần 5 khi có thể:

- [ ] Giải thích Git Flow, GitHub Flow, Trunk-Based Development
- [ ] Chọn workflow phù hợp cho dự án
- [ ] Áp dụng Semantic Versioning
- [ ] Viết commit messages theo Conventional Commits
- [ ] Tạo .gitignore đầy đủ và hiệu quả
- [ ] Setup GitHub Actions cho CI/CD
- [ ] Implement security best practices
- [ ] Optimize repository performance
- [ ] Hoàn thành được 6 bài tập thực hành

## Câu hỏi ôn tập

1. Workflow nào phù hợp cho startup với continuous deployment?
2. Khi nào nên bump MAJOR version?
3. Conventional Commits có lợi ích gì?
4. Files gì TUYỆT ĐỐI không được commit vào Git?
5. Làm thế nào để force required reviews trên main branch?

## Tiếp theo

Bạn đã nắm được best practices! Bây giờ hãy học [Phần 6: Troubleshooting & Tips](./06-troubleshooting.md) để giải quyết vấn đề và tips hay!

---

**Tips:**
- Chọn workflow phù hợp với team size và release cycle
- Commit messages tốt = documentation tốt
- Automate everything với GitHub Actions
- Security first - never commit secrets
- Khi nghi ngờ, dùng GitHub Flow (simple is better)
