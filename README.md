# Pros And Cons — Legal & Support

Public legal pages for the **Pros And Cons** iOS app (Bundle ID `ai.prosandcons.app`),
published with GitHub Pages.

| Page | URL |
|---|---|
| Hub | https://jackygu2006.github.io/prosandcons-legal/ |
| Privacy Policy | https://jackygu2006.github.io/prosandcons-legal/privacy.html |
| Terms of Service | https://jackygu2006.github.io/prosandcons-legal/terms.html |
| Support | https://jackygu2006.github.io/prosandcons-legal/support.html |
| EULA | https://jackygu2006.github.io/prosandcons-legal/eula.html |

Localized (简体中文 / 繁體中文):

| Page | 简体中文 | 繁體中文 |
|---|---|---|
| Hub | `…/index.zh-Hans.html` | `…/index.zh-Hant.html` |
| Privacy Policy | `…/privacy.zh-Hans.html` | `…/privacy.zh-Hant.html` |
| Support | `…/support.zh-Hans.html` | `…/support.zh-Hant.html` |

The English Terms of Service and EULA are shared by all three languages for now.

## App Store Connect 填什么

| 字段 | 填 |
|---|---|
| Privacy Policy URL | `…/privacy.html` |
| Support URL | `…/support.html` |
| EULA | `…/eula.html`（或留空使用 Apple 标准 EULA） |
| App Privacy（营养标签） | 见 Privacy Policy 第 12 节的表格 |

App Privacy 建议选择（均为 **Data linked to you**，用途 **App Functionality**，**不用于跟踪**）：

- Contact Info → Email Address
- Contact Info → Name
- Identifiers → User ID
- Identifiers → Device ID (RevenueCat / IDFV)
- Purchases → Purchase History
- Usage Data → Product Interaction
- User Content → Other User Content

不收集：位置、通讯录、浏览历史、健康、财务信息（支付由 Apple 处理）、诊断/崩溃数据。

## 运营主体 / 联系方式

- Operator: QianfengGu
- Email: guqianfeng@gmail.com
- Governing law: State of California

## 修改文档

这些页面是纯静态 HTML（无构建步骤），直接改对应的 `.html` 文件，然后：

```bash
git add -A
git commit -m "Update legal pages"
git push
```

GitHub Pages 会自动重新发布（约 1 分钟）。

修改后请同步更新页面顶部的 `Effective` / `Last updated` 日期。

## 与产品保持一致

文档里的数字和做法来自 `ios_server` 的实现，改动产品时要同步改文档：

| 文档中的说法 | 对应的实现 |
|---|---|
| 试用 3 天 / 每天 30 次 | `TRIAL_DAYS` / `TRIAL_DAILY_LIMIT` |
| 订阅每天 500 次 | `SUBSCRIBER_DAILY_LIMIT` |
| 00:00 UTC 重置 | `app/services/quota.py` |
| 登录码 15 分钟有效、记录 30 天内删除 | `MAGIC_LINK_TTL_MINUTES` + `purge_expired_tokens()` |
| 删除账号会删除账号记录与数据 | `app/services/users.py::delete_user()` |
| 无广告 / 无分析 / 无跟踪 SDK | 客户端依赖列表 |
| 服务端日志最多保留 30 天 | **需要运维侧配置日志轮转**（如 `docker compose` 日志限制），否则请改文档 |

> 如果线上服务器日志保留超过 30 天，请修改 `privacy.html` 第 6 节的日志保留期限，
> 或配置日志轮转使其符合文档。
