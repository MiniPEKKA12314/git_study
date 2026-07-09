# <font color='orange'>我将在这里写关于git的学习</font>

黑客入侵了黑客入侵了黑客入侵了黑客入侵了黑客入侵了黑客入侵了黑客入侵了黑客入侵了


> **占位符说明**  
> - `<path>`：文件/目录路径（如 `src/app.py`）  
> - `<branch>`：分支名（如 `main`, `feature/login`）  
> - `<remote>`：远程名（通常是 `origin`）  
> - `<commit>`：提交 ID（如 `a1b2c3d`，通常写前 7 位即可）  
> - `--`：分隔符，后面都当作路径，避免路径被当

---

## 一、本地常用命令（不联网）

### 1）初始化仓库：`git init`
```bash
git init
git init -b main
```

* `-b <branch>`：初始化时指定默认分支名（如 `main`）

---

### 2）查看状态：`git status`

```bash
git status
git status -sb
```

* `-s`：short，简洁输出
* `-b`：branch，显示分支信息（ahead/behind 等）

---

### 3）查看差异：`git diff`

```bash
git diff
git diff --staged
git diff --name-only
git diff --stat
git diff -- <path>
```

* `git diff`：工作区 vs 暂存区（未 `add` 的改动）
* `--staged`：暂存区 vs HEAD（已 `add` 未 `commit`）
* `--name-only`：只显示变动文件名
* `--stat`：显示增删统计
* `-- <path>`：只看某个文件/目录

---

### 4）暂存改动：`git add`

```bash
git add <path>
git add .
git add -A
git add -u
git add -p
```

* `<path>`：只暂存指定文件/目录
* `.`：暂存当前目录下改动（新增/修改；对“删除”不如 `-A` 稳）
* `-A`：all，暂存所有变化（新增/修改/删除）——**删文件最推荐**
* `-u`：update，只暂存已跟踪文件的修改/删除（不包含新文件）
* `-p`：patch，分块选择性暂存（交互式 y/n）

---

### 5）提交：`git commit`

```bash
git commit -m "message"
git commit
git commit -a -m "message"
git commit --amend
```

* `-m`：直接写提交说明
* `-a`：自动暂存已跟踪文件的修改/删除后提交（不包含新文件）
* `--amend`：修改/重写上一次提交（会改历史；已 push 慎用）

---

### 6）查看历史：`git log`

```bash
git log
git log --oneline --graph --decorate --all -20
git log -n 5
git log -- <path>
```

* `--oneline`：每条提交一行
* `--graph`：显示分叉/合并图
* `--decorate`：显示分支/标签指向
* `--all`：显示所有分支
* `-n <N>`：最近 N 条
* `-- <path>`：只看某文件的提交历史

---

### 7）分支查看/删除：`git branch`

```bash
git branch
git branch -a
git branch -r
git branch -vv
git branch <branch>
git branch -d <branch>
git branch -D <branch>
```

* `-a`：本地 + 远程跟踪分支
* `-r`：只列远程跟踪分支（如 `origin/main`）
* `-vv`：显示跟踪关系 + ahead/behind
* `<branch>`：新建本地分支（不切换）
* `-d`：安全删除（未合并会阻止）
* `-D`：强制删除（不管是否合并）

---

### 8）切换/新建分支：`git switch`（推荐）

```bash
git switch <branch>
git switch -c <new-branch>
git switch -
```

* `-c`：create，新建并切换
* `-`：切回上一个分支

> 老教程等价写法：
>
> * `git checkout <branch>` ≈ `git switch <branch>`
> * `git checkout -b <new-branch>` ≈ `git switch -c <new-branch>`

---

### 9）合并：`git merge`

```bash
git merge <branch>
git merge --no-ff <branch>
git merge --ff-only <branch>
git merge --abort
```

* `<branch>`：把该分支合到当前分支
* `--no-ff`：即使能快进也生成 merge commit（保留“合并点”）
* `--ff-only`：只允许快进，不能快进就失败
* `--abort`：放弃本次 merge，回到 merge 前状态

---

### 10）变基：`git rebase`（会重写历史）

```bash
git rebase <base>
git rebase -i <base>
git rebase --continue
git rebase --abort
```

* `<base>`：把当前分支提交“搬到”base后面
* `-i`：interactive，交互式整理提交（改顺序/合并/squash 等）
* `--continue`：解决冲突后继续
* `--abort`：放弃 rebase 回到开始前

---

### 11）恢复/撤销文件：`git restore`

```bash
git restore <path>
git restore --staged <path>
git restore --source=<commit> <path>
```

* `<path>`：恢复工作区文件到 HEAD
* `--staged`：从暂存区撤回（取消 `add`）
* `--source=<commit>`：从指定提交恢复文件

---

### 12）重置指针/暂存区：`git reset`

```bash
git reset
git reset --soft <commit>
git reset --mixed <commit>
git reset --hard <commit>
```

* 默认（`--mixed`）：移动 HEAD + 重置暂存区；工作区保留
* `--soft`：只移动 HEAD；暂存区/工作区都保留
* `--hard`：HEAD + 暂存区 + 工作区全回退（**会丢未提交内容**）

---

### 13）临时保存现场：`git stash`

```bash
git stash
git stash push -m "msg"
git stash list
git stash pop
git stash apply
git stash drop
```

* `push -m`：带说明保存
* `pop`：恢复并删除该 stash
* `apply`：恢复但不删除
* `drop`：删除某条 stash

---

### 14）清理未跟踪文件：`git clean`（危险）

```bash
git clean -nfd
git clean -fd
```

* `-n`：dry-run 预演（强烈建议先用）
* `-f`：force 真删
* `-d`：包含未跟踪目录

---

### 15）忽略文件：`.gitignore`

* 在项目根目录创建/编辑 `.gitignore`，写规则如：

```gitignore
__pycache__/
*.pyc
.env
.venv/
.vscode/
```

* 检查某文件是否被忽略及原因：

```bash
git check-ignore -v <path>
```

> **注意**：`.gitignore` 只对“未跟踪文件”生效；已被跟踪的文件需先取消跟踪：

```bash
git rm --cached <path>
```

---

## 二、与远程仓库交互命令（GitHub/Gitee）

### 1）首次下载远程仓库：`git clone`

```bash
git clone <url>
git clone -b <branch> <url>
git clone --depth 1 <url>
```

* `-b <branch>`：克隆后直接检出某分支
* `--depth 1`：浅克隆（只要最近历史，速度快但历史不完整）

---

### 2）管理远程地址：`git remote`

```bash
git remote -v
git remote add <remote> <url>
git remote set-url <remote> <url>
git remote remove <remote>
```

* `-v`：显示远程读/写地址
* `add`：新增远程（常用 `origin`）
* `set-url`：修改远程地址（如 HTTPS ↔ SSH）
* `remove`：删除远程

---

### 3）只拉取更新不合并：`git fetch`

```bash
git fetch <remote>
git fetch --all
git fetch --prune
git fetch --tags
```

* `fetch`：下载远程新增提交 + 更新 `origin/*` 指针；**不改工作区/本地分支/HEAD**
* `--all`：抓取所有远程
* `--prune`：清理远程已删除分支对应的本地引用
* `--tags`：抓取标签

---

### 4）拉取并合入当前分支：`git pull`

```bash
git pull
git pull <remote> <branch>
git pull --rebase
git pull --ff-only
```

* 默认：`pull = fetch + merge`（对当前分支的上游）
* `--rebase`：`fetch + rebase`（常用于个人功能分支保持历史直线）
* `--ff-only`：只允许快进，不允许合并提交

---

### 5）推送到远程：`git push`

```bash
git push
git push -u <remote> <branch>
git push <remote> --delete <branch>
git push --tags
git push --force-with-lease
```

* `push`：把本地新增提交推到远程（正常情况下是“快进”，不是覆盖）
* `-u`：set-upstream，设置上游分支（以后可直接 `push/pull`）
* `--delete <branch>`：删除远程分支
* `--tags`：推送标签
* `--force-with-lease`：更安全的强推（仍需谨慎，公共分支尽量别用）

---

### 6）查看远程分支

```bash
git branch -r
git branch -a
git branch -vv
```

* `-r`：远程跟踪分支（origin/*）
* `-a`：本地+远程
* `-vv`：显示跟踪关系与 ahead/behind

---

### 7）标签（版本号）：`git tag`

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "release"
git push origin v1.0.0
git push origin --tags
```

* `-a`：annotated tag（带信息）
* `-m`：标签说明

---

## 三、三条自检命令（最常用）

```bash
git status -sb     # 当前状态 + 分支
git branch -vv     # 跟踪关系 + ahead/behind
git remote -v      # 远程地址
```

11111111
