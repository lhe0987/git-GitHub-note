# Git 学习笔记

一份系统整理的 Git & GitHub 学习笔记，涵盖从基础操作到分支管理、远程协作的完整流程。

> 📖 参考资料：[Pro Git](https://git-scm.com/book/zh/v2)（项目内附 PDF）

---

## 目录

- [一、核心概念](#一核心概念)
- [二、环境配置](#二环境配置)
- [三、基础操作](#三基础操作)
- [四、撤销操作](#四撤销操作)
- [五、分支管理](#五分支管理)
- [六、远程仓库](#六远程仓库)
- [七、标签管理](#七标签管理)
- [八、GitHub 协作流程](#八github-协作流程)

---

## 一、核心概念

### 三区模型

Git 的工作流围绕三个区域展开：

| 区域 | 说明 |
|------|------|
| **工作目录** | 你实际编辑文件的地方 |
| **暂存区** | 下一次提交的蓝图，可逐步添加或移除变更 |
| **Git 仓库** | 保存项目所有版本快照的数据库 |

流程：`工作目录` → `git add` → `暂存区` → `git commit` → `Git 仓库`

### 文件状态

```
未追踪 (Untracked)
已追踪 (Tracked)
  ├── 未修改 (Unmodified)
  ├── 已修改 (Modified)
  ├── 已暂存 (Staged)
  └── 已提交 (Committed)
```

`git status` 会显示三类关键状态：**未追踪**、**已修改未暂存**、**已暂存待提交**。

### 版本快照结构

每次提交由三种对象组成：

- **blob 对象** — 存储文件内容
- **tree 对象** — 记录目录结构（哪些 blob 属于哪个目录）
- **commit 对象** — 记录提交信息、指向 tree 对象及父提交

---

## 二、环境配置

### 用户信息

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

### 初始化仓库

```bash
git init                # 在当前目录初始化一个新的 Git 仓库
```

### .gitignore

在项目根目录创建 `.gitignore` 文件，列出不需要 Git 追踪的文件或目录，例如：

```
*.log
node_modules/
.env
```

### Git 别名

为常用命令设置简写，提高效率：

```bash
git config --global alias.ci commit   # 之后用 git ci 代替 git commit
git config --global alias.st status
git config --global alias.br branch
git config --global alias.co checkout
```

### Vim 基本操作

Git 默认使用 Vim 编辑提交信息：

- **编辑**：直接输入内容
- **保存退出**：`Esc` → 输入 `:wq` → `Enter`
- **放弃退出**：`Esc` → 输入 `:q!` → `Enter`

---

## 三、基础操作

### 查看状态

```bash
git status          # 查看文件状态
git status -s       # 简洁模式输出
```

### 暂存文件

```bash
git add <file>      # 暂存指定文件（新增或修改都用此命令）
git add .           # 暂存当前目录下所有变更
```

### 提交更改

```bash
git commit -m "提交说明"     # 提交暂存区的内容
git commit -a -m "提交说明"  # 跳过暂存，直接提交所有已追踪文件的修改
```

> `-a` 只对**已追踪**的文件生效，未追踪的新文件仍需先 `git add`。

### 查看提交历史

```bash
git log                    # 查看完整提交历史
git log -2                 # 只看最近 2 次提交
git log --oneline          # 每次提交显示为一行
git log -p                 # 显示每次提交的具体差异
git log --stat             # 显示每次提交的简略统计信息
```

### 移动与删除文件

```bash
git mv <旧文件名> <新文件名>   # 重命名/移动文件，直接进入已暂存状态
git rm <file>                  # 删除文件并暂存该删除操作
```

> 如果用系统命令 `rm` 手动删除文件，该变更会处于"已修改未暂存"状态，还需 `git add` 后提交。

---

## 四、撤销操作

### 修补上一次提交

```bash
git commit --amend
```

用新的提交**替换**上一次提交（可修改提交信息或补充遗漏的文件）。旧提交不会出现在历史中。

### 撤销暂存

```bash
git restore --staged <file>   # 将文件从暂存区移回"已修改未暂存"状态
```

### 撤销工作目录中的修改

```bash
git restore <file>            # 丢弃工作目录中的修改，恢复到上次提交的状态
```

> ⚠️ 此操作不可逆，未提交的修改将永久丢失。

---

## 五、分支管理

### 基本操作

```bash
git branch                    # 查看所有本地分支
git branch <分支名>           # 创建新分支
git checkout <分支名>         # 切换分支
git checkout -b <分支名>      # 创建并切换到新分支（常用）
```

切换分支时，Git 会做两件事：
1. 将 `HEAD` 指针指向目标分支
2. 将工作目录恢复为该分支最后一次提交的状态

> 切换前请确保当前工作已提交或暂存，否则未保存的更改可能丢失。

### 合并分支

```bash
git checkout master           # 先切到要合并进的目标分支
git merge <被合并的分支名>     # 将指定分支合并到当前分支
```

- **快进合并（Fast-forward）**：如果目标分支是被合并分支的直接祖先，Git 只需移动指针，不产生新的合并提交。
- **三方合并**：如果两个分支各自有独立的提交，Git 会找到共同祖先，创建一个新的合并提交。

### 冲突解决

当两个分支对**同一文件的同一位置**做了不同修改时，会产生合并冲突。

解决流程：

1. Git 标记冲突文件，手动编辑解决冲突（或使用 `git mergetool` 图形化工具）
2. `git add <冲突文件>` — 标记冲突已解决
3. `git commit` — 完成合并

冲突触发规则：
- 同一位置两个分支做了不同修改 → **冲突**
- 一个分支删除、另一个修改 → **冲突**
- 一个分支删除、另一个未改动 → **不冲突**，自动删除

### 分支查看与删除

```bash
git branch -v                 # 查看各分支最后一次提交
git branch --merged           # 查看已合并到当前分支的分支
git branch --no-merged        # 查看未合并到当前分支的分支
git branch --no-merged master # 查看未合并到 master 的分支（无需切换）
git branch -d <分支名>        # 删除已合并的分支
git branch -D <分支名>        # 强制删除未合并的分支（丢弃其工作）
```

---

## 六、远程仓库

### 克隆远程仓库

```bash
git clone <仓库URL>                    # 克隆到同名目录
git clone <仓库URL> <自定义目录名>      # 克隆到指定目录
```

克隆会自动将远程仓库命名为 `origin`。

### 查看与管理远程仓库

```bash
git remote                             # 列出远程仓库简写名
git remote -v                          # 列出简写名 + URL
git remote show <远程名>               # 查看远程仓库详细信息
git remote add <简写名> <URL>          # 添加远程仓库
git remote rename <旧名> <新名>        # 重命名远程仓库
git remote remove <远程名>             # 移除远程仓库
```

### 拉取数据：fetch vs pull

| 命令 | 作用 |
|------|------|
| `git fetch` | 下载远程最新数据到本地，**不自动合并** |
| `git pull` | 相当于 `git fetch` + `git merge`，拉取并合并 |

```bash
git fetch origin                # 获取 origin 所有分支的增量更新
git fetch origin <分支名>       # 只获取指定分支的更新
git pull                        # 拉取并合并（需先设置上游分支）
git pull origin <分支名>        # 拉取指定远程分支并合并到当前分支
```

> `git fetch` 不会重新下载整个项目，Git 会智能对比差异，只下载本地缺失的增量数据。

### 推送数据

```bash
git push -u origin <分支名>     # 首次推送，设置上游分支（-u = --set-upstream）
git push                        # 后续推送，Git 自动识别目标（需已设置上游）
git push origin <分支名>        # 推送到指定远程分支，不建立长期绑定
```

> 使用 `-u` 后，后续的 `git push` 和 `git pull` 都可以省略远程名和分支名。

### 删除远程分支与强制推送

```bash
git push origin --delete <分支名>   # 删除远程分支
git push -f origin main             # 强制推送，覆盖远程历史（⚠️ 慎用）
```

---

## 七、标签管理

### 创建标签

```bash
git tag -a v1.0 -m "版本说明"   # 附注标签（推荐，包含完整信息）
git tag v1.0-lw                 # 轻量标签（仅一个指针，无附加信息）
```

### 查看标签

```bash
git tag                         # 列出所有标签
git show <标签名>               # 查看标签详情及对应的提交信息
```

### 推送与删除标签

```bash
git push origin <标签名>        # 推送单个标签到远程
git push origin --tags          # 推送所有本地标签到远程
git tag -d <标签名>             # 删除本地标签
```

---

## 八、GitHub 协作流程

GitHub 上参与开源项目的标准流程：

```
1. Fork    — 派生目标项目到自己的账号下
2. Branch  — 从 master 创建功能分支
3. Commit  — 在功能分支上提交修改
4. Push    — 将功能分支推送到自己的 GitHub 仓库
5. PR      — 在 GitHub 上创建 Pull Request
6. Review  — 项目维护者审查，讨论并继续修改
7. Merge   — 维护者合并或关闭 PR
8. Sync    — 将上游更新同步到自己的 Fork
```

### 常用辅助命令

```bash
echo "内容" > file.txt          # 覆盖写入文件
echo "内容" >> file.txt         # 追加写入文件
```

---

## 许可

本仓库为个人学习笔记，仅供参考。
