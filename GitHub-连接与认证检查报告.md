# GitHub 连接与认证检查报告

- **生成时间**：2026-12-30 16:24 (GMT+8)
- **检查环境**：WorkBuddy 沙箱（Linux，`/usr/bin/gh`）
- **检查命令**：`gh auth status`、`gh api user`、`gh api user/orgs`、`gh repo list`、`gh api rate_limit`

---

## 一、总体结论

**认证已通过，命令行为正常；但你的 GitHub 账号目前是「空账号」——0 仓库、0 组织，所以「仓库权限」没有可验证的对象。**

| 维度 | 状态 |
|---|---|
| 命令行认证（`gh` 登录态） | ✅ 通过 |
| 双向认证（mTLS） | ⚠️ 不适用（GitHub 公开服务不支持 mTLS，实际为单向 HTTPS + OAuth 令牌） |
| 仓库权限获取 | ❌ 无对象：账号下 0 个仓库、0 个组织 |
| 令牌权限范围 | ⚠️ 基础可用，缺少 `user:email`、`admin:org` 等扩展范围 |

---

## 二、检查明细

| 检查项 | 结果 | 状态 | 备注 |
|---|---|---|---|
| GitHub CLI 版本 | 2.103.3 | 已安装 | `/usr/bin/gh` |
| 网络连通性 | `api.github.com` / `github.com` 均 200 | 通过 | TLS 握手正常（单向 HTTPS） |
| 认证方式 | OAuth Device Flow（`gh auth login --web`） | 通过 | 非 mTLS |
| 登录账号 | `20041020zgx`（id 375491469） | 通过 | 头像 `https://github.com/20041020zgx`，粉丝 0 / 关注 0 |
| 账号创建时间 | 2026-12-30 07:37:21 UTC（15:37 GMT+8） | 通过 | 全新账号 |
| 令牌存储 | `/root/.config/gh/hosts.yml`（权限 600） | 通过 | 明文保存，已脱敏 |
| Git 协议 | https | 通过 | `gh config set git_protocol https` |
| OAuth Scopes | `gist`, `read:org`, `repo` | 部分 | 缺 `user:email`、`admin:org`、`workflow` |
| 仓库数 | 0（公开 0 / 私有 0） | 无权限可验证 | `gh repo list` 返回空 |
| 组织数 | 0 | 无 | `gh api user/orgs` 返回空 |
| 已加星标 | 0 | 无 | — |
| API 速率 | 5000/h，剩余 4994 | 通过 | 认证态 core limit |
| 双因素认证（2FA） | 无法确认 | 未知 | API 返回 `null`；需在 Settings 中人工确认 |
| SSH 密钥 | 0 个 | 未配置 | `/root/.ssh` 为空 |

---

## 三、关于「双向认证」的说明

GitHub 的公开服务**不使用双向 TLS（mTLS）**。实际发生在你这条链路上的认证是两段：

```
① TLS 单向握手：客户端校验 github.com 服务器证书（无客户端证书）
        ↓
② OAuth 2.0 Device Flow 令牌：你授权后 GitHub 下发 user-to-server token（gho_...）
        ↓
③ 后续每次 API 调用：Authorization: Bearer <token> + TLS 加密通道
```

所以本报告中被问到的「双向认证」在 GitHub 场景下应理解为**「令牌认证是否通过」**——答案是 **是**。若你的真正需求是 mTLS（例如企业 SSH 证书、GitHub Enterprise），那属于另一套配置，需要另行搭建。

---

## 四、令牌权限说明

已授予的 scope 及含义：

| Scope | 含义 | 是否已授予 |
|---|---|---|
| `repo` | 读写你名下所有公开/私有仓库（代码、issue、PR、对钩） | ✅ |
| `read:org` | 只读你的组织成员关系 | ✅ |
| `gist` | 读写 gist（代码片段） | ✅ |
| `workflow` | 修改 GitHub Actions 工作流文件 | ❌ 缺 |
| `user:email` | 读取你的邮箱地址 | ❌ 缺 |
| `admin:org` | 管理组织 / 团队 | ❌ 缺 |
| `write:packages` | 发布 GitHub Packages | ❌ 缺 |

> 如后续要在 CI 里改 `.github/workflows`，需要再授权 `workflow`：
> `gh auth refresh -h github.com -s workflow`

---

## 五、建议补充的配置（可选）

你当前是刚注册的全新账号（15:37 注册，15:37~16:22 完成首次 CLI 授权）。如果要正常用起来，建议补这些：

1. **确认 Gmail 已绑定并设为 primary email**
   Settings → Emails → 确认 Gmail 存在 → 设为 Primary
2. **开启 2FA**
   Settings → Password and authentication → Two-factor authentication
   （可用 Google Authenticator / 1Password / 硬件密钥）
3. **配置 SSH 密钥**（需要 `git clone/push` 时）
   `ssh-keygen -t ed25519 -C "你的邮箱"` → 把 `~/.ssh/id_ed25519.pub` 贴到 Settings → SSH keys
4. **建第一个仓库后再复检仓库权限**
   现在仓数为 0，任何「权限是否获取」都无从验证

---

## 六、复检命令清单

后续想自己一键复检，跑这组即可：

```bash
gh auth status
gh api user --jq '{login, public_repos, created_at}'
gh api -i user 2>&1 | grep -i x-oauth-scopes
gh repo list --limit 50
gh api user/orgs --jq '.[].login'
gh api rate_limit --jq '.resources.core'
```

---

## 七、复检结果（建仓后，2026-12-30 16:26 GMT+8）

按建议创建首个仓库后，仓库权限已可验证并通过。

| 检查项 | 结果 | 状态 |
|---|---|---|
| 新建仓库 | `20041020zgx/gh-connection-report`（public） | ✅ |
| 仓库地址 | https://github.com/20041020zgx/gh-connection-report | ✅ |
| 默认分支 | `main`，已推送 1 个提交（`a88e85d`） | ✅ |
| 仓库内容 | `GitHub-连接与认证检查报告.md` | ✅ |
| 权限矩阵 | `admin: true, maintain: true, push: true, pull: true, triage: true` | ✅ 拥有完整所有者权限 |
| `gh repo list` | 已能列出 1 个仓库 | ✅ |
| 写操作验证 | 建仓 + push 均成功 | ✅ |
| 组织权限 | 仍为 0（未加入任何组织） | — 无对象 |

**结论：命令行的仓库读写权限确认可用，账号已从「空账号」变为「有 1 个公开仓库」。**

### 初始化本地仓库时用到的 git 配置

```bash
git config user.name  "20041020zgx"
git config user.email "20041020zgx@users.noreply.github.com"
```

> 注意：`user.email` 用了 GitHub 提供的 noreply 地址，不暴露真实邮箱。
> 如想改用真实邮箱，先执行 `gh auth refresh -h github.com -s user:email` 再查看。
