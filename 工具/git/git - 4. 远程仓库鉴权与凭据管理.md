---
id: 20261125-001
tags: [Git, GitHub, HTTPS 鉴权, credential, SSH]
aliases: [GitHub token, Personal Access Token, credential.helper]
created: 2026-11-25
updated: 2026-11-25
source: ""
status: draft
---

# Git 远程仓库鉴权与凭据管理

## 背景
GitHub 已禁用账号密码做 HTTPS 认证，"密码"位需填 PAT：

```text
remote: Invalid username or token. Password authentication is not supported for Git operations.
致命错误：'https://github.com/xxx/xxx.git/' 鉴权失败
```

## 鉴权方案
### PAT
- 创建：GitHub → Settings → Developer settings → Personal access tokens → Generate new token，勾选 `repo` 权限
- token 只显示一次；Expiration 到期失效，需重新生成
- push 时 Username 填用户名，Password 填 token

### SSH（一劳永逸）
```bash
ssh-keygen -t ed25519 -C "邮箱"
# 公钥添加到 GitHub → Settings → SSH and GPG keys
git remote set-url origin git@github.com:用户名/仓库.git
git push origin main
```

## credential.helper
helper 的值是**辅助程序名**，不是 token 本身。常用：

| helper | 存储 | 特点 |
| --- | --- | --- |
| `osxkeychain` | macOS 钥匙串 | 加密，macOS 首选 |
| `store` | `~/.git-credentials` | 明文，注意 chmod 600 |
| `cache` | 内存 | 默认缓存 15 分钟 |

Ubuntu 正确配置：

```bash
git config --global --unset-all credential.helper   # 清掉写错的配置
git config --global credential.helper store
git push origin main                                 # 输入一次用户名和 token，之后免输
```

反例：

```bash
git config --global credential.helper ghp_xxxx
# push 报错：git: 'credential-ghp_xxxx' is not a git command
```

## 查看与清除凭据（macOS）

```bash
printf "protocol=https\nhost=github.com\n" | git credential-osxkeychain get     # 查看，password 行即 token
printf "protocol=https\nhost=github.com\n" | git credential-osxkeychain erase   # 清除旧凭据
```