# Git 本地开发完整工作流（含 GitHub CLI）

## 一句话结论

真正重要的不是“背几个 Git 命令”，而是：

- 理解 Git 的数据流
- 建立稳定工程工作流
- 建立 AI Coding 协作规范

现代开发：

```text
AI 生成代码
→ 人类 review
→ commit
→ branch 管理
→ PR
→ merge
```

Git 是整个工程协作的核心。

---

# 一、Git 工作流全景图

```text
工作区（Working Directory）
        ↓ git add
暂存区（Staging Area）
        ↓ git commit
本地仓库（Local Repository）
        ↓ git push
远程仓库（Remote Repository）
```

| 区域 | 作用 |
|---|---|
| 工作区 | 你正在修改的代码 |
| 暂存区 | 准备提交的代码 |
| 本地仓库 | 你电脑里的 Git 历史 |
| 远程仓库 | GitHub/GitLab 上的仓库 |

---

# 二、本地完整 Git 工作流

## 1. 创建项目目录

```bash
mkdir my-project
cd my-project
```

---

## 2. 初始化 Git 仓库

```bash
git init
```

作用：

- 创建 `.git` 目录
- Git 开始追踪项目

查看隐藏文件：

Linux / Mac：

```bash
ls -la
```

Windows PowerShell：

```powershell
dir -Force
```

---

## 3. 查看当前状态（高频）

```bash
git status
```

这是最重要命令之一。

必须形成习惯：

> 每做一步都看 `git status`

---

## 4. 添加文件到暂存区

### 添加单个文件

```bash
git add app.js
```

### 添加全部文件

```bash
git add .
```

---

## 5. 提交代码

```bash
git commit -m "初始化项目"
```

### 正确的 commit message

❌ 错误：

```bash
git commit -m "update"
```

✅ 正确：

```bash
git commit -m "add login api"
```

---

# 三、连接 GitHub 仓库

# 方法 1：GitHub CLI（推荐）

GitHub CLI 官方：

https://cli.github.com/

---

## 登录 GitHub

```bash
gh auth login
```

---

## 创建仓库

```bash
gh repo create
```

---

## 创建并推送

```bash
gh repo create AIMemoryOS --public --source=. --remote=origin --push
```

参数说明：

| 参数 | 作用 |
|---|---|
| --public | 公共仓库 |
| --source=. | 当前目录 |
| --remote=origin | 创建 origin |
| --push | 自动推送 |

---

# 方法 2：手动连接 GitHub

## 添加远程仓库

```bash
git remote add origin git@github.com:用户名/仓库名.git
```

查看远程：

```bash
git remote -v
```

---

# 四、推送代码到 GitHub

## 首次推送

```bash
git push -u origin main
```

或者：

```bash
git push -u origin master
```

---

## 后续推送

```bash
git push
```

---

# 五、拉取远程代码

## 拉取并合并

```bash
git pull
```

本质：

```text
git fetch + git merge
```

---

## 只下载不合并

```bash
git fetch
```

---

# 六、Branch 分支工作流（核心）

## 查看分支

```bash
git branch
```

---

## 创建分支

```bash
git branch feature-login
```

---

## 切换分支

```bash
git checkout feature-login
```

---

## 创建并切换分支

旧写法：

```bash
git checkout -b feature-login
```

现代写法：

```bash
git switch -c feature-login
```

---

## 推送新分支

```bash
git push -u origin feature-login
```

---

# 七、AI Coding 推荐工作流

推荐结构：

```text
main
 ├── feature-auth
 ├── feature-rag
 ├── feature-memory
 └── refactor-ui
```

不要：

- 直接在 main 开发
- AI 一次生成几千行代码
- 不 review 就 commit

正确方式：

```text
一个功能
→ 一个 branch
→ AI 辅助生成
→ 人类 review
→ commit
→ merge
```

---

# 八、查看历史记录

## 查看完整日志

```bash
git log
```

---

## 简洁版日志

```bash
git log --oneline
```

---

## 图形化日志

```bash
git log --oneline --graph --all
```

---

# 九、撤销操作

## 撤销工作区修改

```bash
git restore app.js
```

旧写法：

```bash
git checkout -- app.js
```

---

## 撤销暂存区

```bash
git restore --staged app.js
```

---

## 修改最近一次 commit

```bash
git commit --amend
```

---

# 十、删除文件

## Git 删除文件

```bash
git rm app.js
```

---

## 停止追踪但保留本地文件

```bash
git rm --cached app.js
```

常用于：

```text
忘记添加 .gitignore
```

---

# 十一、.gitignore（极其重要）

## 创建

Linux / Mac：

```bash
touch .gitignore
```

Windows：

```powershell
ni .gitignore
```

---

## 示例

```gitignore
node_modules/
.env
dist/
.vscode/
```

---

# 十二、克隆仓库

SSH：

```bash
git clone git@github.com:user/repo.git
```

HTTPS：

```bash
git clone https://github.com/user/repo.git
```

---

# 十三、SSH 工作流（推荐）

## 生成 SSH Key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

---

## 查看公钥

Linux / Mac：

```bash
cat ~/.ssh/id_ed25519.pub
```

Windows：

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

---

## 测试 GitHub SSH 连接

```bash
ssh -T git@github.com
```

---

# 十四、GitHub CLI 高频命令

| 功能 | 命令 |
|---|---|
| 登录 | `gh auth login` |
| 查看登录状态 | `gh auth status` |
| 创建仓库 | `gh repo create` |
| 克隆仓库 | `gh repo clone user/repo` |
| 查看 PR | `gh pr list` |
| 创建 PR | `gh pr create` |
| 合并 PR | `gh pr merge` |
| 查看 issue | `gh issue list` |
| 创建 issue | `gh issue create` |

---

# 十五、现代工程 Git 工作流

```text
需求
 ↓
创建 branch
 ↓
AI 辅助开发
 ↓
人类 review
 ↓
commit
 ↓
push
 ↓
PR
 ↓
Code Review
 ↓
merge
 ↓
deploy
```

AI Coding 时代：

Git 比以前更重要。

因为：

- AI 会大量生成代码
- commit 必须更细
- review 必须更频繁
- branch 必须更规范

否则项目会迅速失控。

---

# 十六、必须形成肌肉记忆的命令

```bash
git status
git add .
git commit -m "message"
git push
git pull
git branch
git checkout -b xxx
git log --oneline
```

还有：

```bash
gh repo create
```

---

# 十七、最容易犯的错误

## 1. 不看 git status

危险指数：★★★★★

---

## 2. 直接在 main 开发

危险指数：★★★★★

---

## 3. AI 生成代码直接 commit

危险指数：★★★★★

AI 代码：
- 很会“看起来能运行”
- 但可能架构差
- 边界错
- 状态流混乱
- 安全性差

必须 review。

---

## 4. commit 太大

❌ 错误：

```text
完成整个系统
```

✅ 正确：

```text
feat(auth): add login api
fix(ui): correct sidebar layout
refactor(memory): split vector service
```

---

# 十八、面试高频问题

面试常问：

1. Git 和 SVN 区别
2. rebase 和 merge 区别
3. 如何解决冲突
4. Git 工作区结构
5. HEAD 是什么
6. branch 原理
7. 如何回滚
8. cherry-pick 是什么
9. stash 是什么
10. 如何多人协作

---

# 十九、AI 协作开发中的 Git

未来 AI Coding 真正强的人：

不是最会写代码的人。

而是：

- 最会拆任务的人
- 最会管理上下文的人
- 最会管理 Git 历史的人

因为：

Git history 本身就是 AI 的上下文资产。

好的 commit：
- AI 更容易理解项目
- 更容易继续开发
- 更容易 debug
- 更容易 refactor

---

# 二十、练习（务必亲手做）

今天自己手敲：

1. 创建一个新项目
2. git init
3. 创建 README.md
4. commit
5. gh repo create
6. push 到 GitHub
7. 创建 feature-test 分支
8. 修改文件再 commit
9. push branch
10. 看 git log

不要只复制粘贴。

真正掌握 Git：
= 反复手敲 + 出错 + 修复