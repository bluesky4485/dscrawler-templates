# dscrawler-templates

DsCrawler 桌面端「模板社区」的社区投稿仓库（kolehank 组织）。结构、工作流与启动脚本由上游 GeeFox 模板社区改造而来，协议与桌面端 `geefox-desktop/template-*.mjs` 完全匹配。

> **投稿与订阅协议沿用上游标记**：Issue 标题前缀 `DsCrawler template submission:` / `DsCrawler template update:`，数据库内协议标记 `geefox-template-submission-v1` / `update-v1`，bot 回执 `geefox-template-result-v1` 与重试 `geefox-template-retry-v1`（与桌面端代码一致，**不要改动**）。

## 快速启用（仓库初始化顺序）

1. **打开 Issues 与 GitHub Actions**（仓库 Settings → General → Features）。
2. **合并本仓库默认分支（main）**：将 `.github/workflows/`、`scripts/`、`templates/` 提交到 main。
3. **配置 Pages**：Settings → Pages → Source 选 **GitHub Actions**（`publish-templates.yml` 负责发布 `index.json`）。
4. （可选）**配置 Review App**：见下文「审核」。
5. 桌面端侧：注册 GitHub OAuth App（回调 `http://127.0.0.1/oauth/callback`，GitHub 允许 127.0.0.1 回环任意端口），并在 `kolehank/geefox` 仓库的 Actions `vars`/`secrets` 配置 `DSCRAWLER_GITHUB_OAUTH_CLIENT_ID` / `DSCRAWLER_GITHUB_OAUTH_CLIENT_SECRET`，然后把桌面端 `geefox-desktop/src/templateCommunity.ts` 的 `TEMPLATE_COMMUNITY_ENABLED` 置为 `true`。

## 发布模板社区索引

合并模板到 `main` 后，**Publish template catalog** 工作流会生成并发布 `index.json`（也可在 Actions 手动运行）。索引包含当前提交 SHA、模板信息、首次合入日期与下载量；下载量按模板内容指纹汇总 GitHub Release 附件，每六小时同步一次。桌面端预览用仓库文件，点击「使用模板」才请求 Release 附件。

本地生成索引元数据：

```sh
node scripts/publish-catalog.mjs --metadata-only
```

## 投稿与重复检测

- 桌面端按流程内容指纹识别重复投稿；首次投稿用指纹生成模板 ID，上架后目录与 ID 固定。
- 更新模板：版本号自动递增；同一模板已有待审更新时返回已有 PR。
- 手工提交请递增 `manifest.json` 的 `version`，流程内容变化时同步 `fingerprint`。合并检查（**Check duplicate workflows** 设为 main 的必需状态检查）会重新计算指纹，发现相同流程时拒绝合并：

```sh
node scripts/check-workflow-duplicates.mjs HEAD
```

## 桌面端投稿受理

投稿工作流使用仓库的短期令牌核验模板、保存投稿记录，并以 `github-actions[bot]` 身份向 Issue 写回 `geefox-template-result-v1` 回执。想让同仓审核 PR 自动运行现有必需检查，可安装专用 GitHub App：

1. 创建组织的 GitHub App：仓库权限选 **Pull requests → Read and write**，Metadata 保持 **Read-only**；仅安装到本仓库，生成私钥。
2. 在仓库 Settings → Environments 创建 `dscrawler-template-review`，Deployment branches 选 `main`；在环境 secrets 保存 `DSCRAWLER_REVIEW_APP_PRIVATE_KEY`（PEM）。
3. 在 Settings → Secrets and variables → Actions → Variables 创建仓库变量 `DSCRAWLER_REVIEW_APP_ID`。

## 目录结构

```
.github/workflows/      受理 / 重复检查 / 目录发布 / 审核同步 / 手动审核
scripts/                受理与治理脚本（含测试）
templates/<模板ID>/     投稿数据：manifest.json、workflow.gflow.json、README.md、icon.*
```

模板目录 `templates/<id>/` 文件约束：`manifest.json` ≤ 8KB、`workflow.gflow.json` ≤ 2MB、`README.md` ≤ 48KB、`icon.webp`/`icon.png` ≤ 256KB；`manifest.json` 支持 `minimumDsCrawlerVersion`（兼容读取旧版 `minimumGeeFoxVersion`）。

## 投稿约定（内容红线）

模板由社区作者贡献、按 GitHub 仓库的无许可默认（保留作者权利）托管；提交即授权 DsCrawler 社区展示与分发，`author` 字段保留署名。审核按此清单人工把关：

- 禁止证卡/支付类目标、验证码绕过、隐私与个人信息批量采集、恶意/钓鱼脚本、破解类内容；
- 遵守目标站点服务条款与 robots；
- 使用模板风险自担，社区页与投稿弹窗均含免责声明。