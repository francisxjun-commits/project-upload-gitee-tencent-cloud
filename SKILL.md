---
name: project-upload-gitee-tencent-cloud
description: 将项目代码推送到 Gitee 并自动部署到腾讯云服务器。适用于：代码已完成、需要上线时。触发词：上线、部署、推送、上传到 Gitee、更新服务器。
---

# 项目上线：Gitee 推送 + 腾讯云部署

本 Skill 定义了一套标准化的上线流程：本地代码 → Gitee → 腾讯云服务器。

---

## 流程概览

```
本地修改 → git commit → git push Gitee → SSH 腾讯云 → bash deploy.sh
```

---

## 步骤 1：收集必要信息

在开始之前，**逐个询问**用户以下信息（缺什么问什么，已有的不要重复问）：

### 需要的信息

| 信息 | 用途 | 示例 |
|------|------|------|
| Git 远程地址 | 推送代码 | `git@gitee.com:user/repo.git` |
| 是否需要代理访问 Gitee | 国内服务器可能需要 | `是/否` |
| 代理地址 | Git 推送时代理 | `http://127.0.0.1:7897` |
| 服务器 IP 或域名 | SSH 连接目标 | `101.43.27.248` |
| SSH 用户名 | 登录服务器 | `root` |
| 服务器密码 | 密码认证登录 | — |
| 部署脚本路径 | 在服务器上执行的部署脚本 | `/opt/project/deploy.sh` |

### 询问方式

```
我需要以下信息来完成部署：
1. Git 远程仓库地址（如 git@gitee.com:user/repo.git）
2. 服务器 IP 地址
3. SSH 用户名（默认 root）
4. 服务器密码
5. 服务器上的部署脚本路径（如 /opt/project/deploy.sh）
6. 推送 Gitee 是否需要代理？（是/否）

请依次提供。
```

---

## 步骤 2：本地检查与提交

### 2.1 检查 Git 状态

```bash
git status
git diff --stat
```

向用户展示变更的文件列表，确认要提交的内容。

### 2.2 确认提交信息

向用户询问 commit message。如果用户没有特别说明，根据变更内容自动生成符合 [约定式提交](https://www.conventionalcommits.org/zh-hans/) 格式的提交信息：

```
<类型>: <简短描述>
```

类型选择：`feat`(新功能)、`fix`(修复)、`refactor`(重构)、`docs`(文档)、`chore`(杂项)、`style`(样式)、`perf`(性能)

### 2.3 提交变更

```bash
git add <specific-files>   # 精确添加文件，不用 git add -A
git commit -m "<message>"
```

### 2.4 推送到 Gitee

**需要代理时：**
```bash
export https_proxy=<代理地址> http_proxy=<代理地址> && git push origin main
```

**不需要代理时：**
```bash
git push origin main
```

如果推送失败：
- 检查代理是否正常（`curl -I https://gitee.com`）
- 检查远程仓库是否正确（`git remote -v`）
- 检查是否有未拉取的远程更新（`git pull --rebase`）

---

## 步骤 3：部署到腾讯云

### 3.1 SSH 连接

使用 `sshpass` 进行密码认证登录：

```bash
sshpass -p '<password>' ssh -o StrictHostKeyChecking=no <user>@<ip> "bash <deploy-script-path>" 2>&1
```

关键参数：
- `sshpass -p '<password>'`：非交互式密码输入
- `-o StrictHostKeyChecking=no`：跳过首次连接的 host key 确认
- `2>&1`：合并 stderr 到 stdout 方便查看输出

### 3.2 密码中的特殊字符

如果密码包含 `$`、`!`、`'`、`"` 等特殊字符，使用单引号包裹：

```bash
sshpass -p '密码含$特殊字符' ssh ...
```

如果密码本身包含单引号 `'`，换用双引号并转义：
```bash
sshpass -p "密码含'单引号" ssh ...
```

### 3.3 SSH 连接失败的处理

| 错误 | 原因 | 解决 |
|------|------|------|
| `Permission denied (publickey)` | 服务器不接受密码认证 | 要求用户提供 SSH 私钥路径，改用 `ssh -i` |
| `Connection refused` | 端口 22 未开放 | 检查服务器安全组规则 |
| `Connection timed out` | 网络不通 | 检查服务器是否在线、IP 是否正确 |
| `Host key verification failed` | 首次连接未确认 | 已通过 `-o StrictHostKeyChecking=no` 处理 |

### 3.4 部署脚本预期行为

部署脚本通常执行以下步骤（因项目而异）：
1. `git pull` — 拉取最新代码
2. `pnpm install` / `npm install` — 安装依赖
3. `prisma generate` — 生成 Prisma Client（如适用）
4. `prisma db push` — 同步数据库 schema（如适用）
5. `npm run build` — 生产构建
6. `pm2 restart <app-name>` — 重启应用

### 3.5 监控部署输出

密切关注输出中的关键内容：
- `git pull` 结果（Fast-forward / merge）
- 依赖安装是否成功
- 构建是否通过（`✓ Compiled successfully`）
- PM2 重启状态（`status: online`）

任何步骤出现错误，立即停止并向用户报告。

---

## 步骤 4：验证部署

### 4.1 检查服务状态

```bash
sshpass -p '<password>' ssh root@<ip> "pm2 status" 2>&1
```

确认应用状态为 `online`，restart 次数没有异常增加。

### 4.2 测试 HTTPS 访问

```bash
curl -sI --max-time 10 https://<域名> 2>&1 | head -5
```

预期返回 `HTTP/2 200` 或 `HTTP/1.1 200 OK`。

### 4.3 测试 HTTP 跳转

```bash
curl -sI --max-time 10 http://<域名> 2>&1 | head -5
```

预期返回 `301 Moved Permanently`（跳转到 HTTPS）。

---

## 步骤 5：结果报告

部署完成后，向用户报告：

```
=== 部署结果 ===
Git 提交: <commit-hash> — <message>
Gitee 推送: ✅ 成功
服务器部署: ✅ 成功
  - git pull: Fast-forward
  - 依赖安装: 完成
  - 构建: ✓ Compiled successfully
  - PM2: online
网站: https://<域名>
```

---

## 常见问题

### 手机端无法访问但桌面端正常

检查 Nginx HTTP→HTTPS 跳转配置。如有 `if` + `return 404` 模式，替换为：
```nginx
server {
    listen 80;
    listen [::]:80;
    server_name <域名>;
    return 301 https://$host$request_uri;
}
```

### 构建失败

1. 读取构建错误信息
2. 本地复现：`npm run build`
3. 修复后重新走流程：commit → push → deploy

### 部署后功能异常

1. 检查 PM2 日志：`pm2 logs <app-name> --lines 50`
2. 检查 Nginx 错误日志：`tail -20 /var/log/nginx/error.log`
3. 确认环境变量无误（`.env` 文件）
