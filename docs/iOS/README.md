# 神游万里 iOS · 公开静态页

放给用户 / App Store 审核 / 链接回流的静态页面。可直接部署到 GitHub Pages 或任何静态托管。

## 文件清单

- `privacy.html` — 隐私政策完整版
  - 入口: App 内 设置 → 关于 → 隐私声明 顶部"查看完整版"按钮
  - 也可作为 App Store 隐私政策 URL 提交

## 部署

仓库根目录 `Settings → Pages → Source` 选 `main` 分支 + `/docs` 目录,
则 `docs/iOS/privacy.html` 会发布到:

```
https://<your-github-username>.github.io/<repo-name>/iOS/privacy.html
```

App 内 `PrivacyView.externalURL` 字段需对应改成实际线上地址。
