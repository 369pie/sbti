# HANDOFF — 换机接手说明

> 生成于 **2026-12-11**，内容全部来自对 git 状态的实查，不是回忆。
> 写给下一台机器上的 AI agent（也写给人类）。读完这一页再动代码。

---

## 0. 一句话现状

主线是 **`main` @ `247d179`（2026-10-22）**，远程 `https://github.com/369pie/sbti.git`（**public**，默认分支 `main`）。截至生成日，仓库内没有任何未推送的本地提交，工作区干净。

产品定位：**「懂你的女生私人顾问」**——从一个准到想截图的人格测试开始，测完得到一份越用越懂你的「我」，每天一张今日卡，帮你看好看、看懂他。技术栈 Next.js 16.2.3（App Router，注意有破坏性变更）+ Supabase + Vercel。

---

## 1. 先跑起来

```bash
git clone https://github.com/369pie/sbti.git && cd sbti
git log -1 --oneline          # 期望 247d179
pnpm install                  # pnpm 10.15.1，已由 packageManager 字段锁定
pnpm dev                      # 端口 3006
```

- Node 需要 **20+**（Next 16 要求）。
- `pnpm dev` / `pnpm build` 会**先跑两个图片生成脚本**（`generate-gallery-thumbnails.mjs`、`generate-medium-images.mjs`）再启动，首次会慢。
- `public/` 静态资源已全部入库（1861 个文件），clone 下来是完整的；`out/` 是构建产物，已忽略。

### 唯一会卡住你的坑：`.env.local`

`.gitignore` 的 `.env*` 规则把它排除了，**clone 不会带过来**。当前开发机上有 29 个变量，必须手工迁移，且**永远不要提交**：

```
NEXT_PUBLIC_SUPABASE_URL / NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY / NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SECRET_KEY / SUPABASE_SERVICE_ROLE_KEY / SUPABASE_JWT_SECRET
POSTGRES_URL / POSTGRES_URL_NON_POOLING / POSTGRES_PRISMA_URL / POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_HOST / POSTGRES_DATABASE
NEXT_PUBLIC_SITE_ORIGIN
ADMIN_USER_IDS / ADMIN_FUNNEL_TOKEN / CREATOR_ADMIN_TOKEN
APIMART_API_KEY / APIMART_API_BASE / APIMART_IMAGE_RESOLUTION / APIMART_OFFICIAL_FALLBACK / RUNNINGHUB_API_KEY
NEXT_PUBLIC_VAPID_PUBLIC_KEY / VAPID_PRIVATE_KEY / VAPID_SUBJECT / PUSH_CRON_SECRET / CRON_SECRET
VERCEL_OIDC_TOKEN
```

`.env.example` / `.env.local.example` 只有占位符，别照着它以为就够了。

---

## 2. 分支现实（重要，容易踩错）

| 名字 | 真实身份 |
|---|---|
| `main` | **唯一主线**，GitHub 默认分支。所有 PR 用 squash 合入，提交信息带 `(#编号)` |
| `refocus-p0` | 2026-10 女性向重构的工作线，**已通过 PR #7 squash 并入 main**，是 main 的子集。不要再用它继续开发 |
| `backup/snapshot-2026-10-16` | 旧「线上生产版本存档」的保底引用，仅历史价值 |
| `sbti-p1` … `sbti-p3c`、`sbti-fx1` … `sbti-fx6` 等 23 个目录 | **历史并行开发遗留的 git worktree**，全部已并入 main，目录还在磁盘上。不要把它们当活分支，也不要基于它们开新工作 |

新增工作请从 `main` 切 `feat/*` 或 `fix/*`，走 PR。

---

## 3. 代码地图

```
src/app/            约 250 个 page.tsx。主线页面在根级目录，测试宇宙在 /xpti /cpti /soulti /mysti /wtfti 前缀下
src/components/     按宇宙/模块分目录；HerNav 是底栏「测试·今日·我和他·美我·我」
src/lib/            supabase 客户端、埋点、各模块业务逻辑（xpti/ cpti/ mysti/ soulti/ mirror/ …）
db/migrations/      33 个按日期命名的 .sql，无自动迁移脚本，按序在 Supabase SQL Editor 手工执行
scripts/            76 个 .mjs：图片生成、构建导出、smoke 检查、数据修复
docs/               按决策层组织（01-strategy / 02-modules / 03-universes / 04-design-growth / 05-operations）
vercel.json         cron 列表：push 派发、邮件日报、过期订单清理等
```

---

## 4. 接手必读（按这个顺序）

1. **`AGENTS.md`** — 仓库的工程约束：Next.js 16 破坏性变更（写代码前读 `node_modules/next/dist/docs/`）、Karpathy 式最小改动纪律、UI 品牌规范（Editorial Atelier × 暮光博物笔记）。`CLAUDE.md` 只有一行 `@AGENTS.md`，等价。
2. **`docs/01-strategy/wtfti-global-audit-2026-10-20.md`** — **当前产品方向唯一有效的文档**。全局审计 + 阶段 1–4 路线图 + 7 个已拍板的决定（取消 /start 分流、底栏五 tab、XPTI+CPTI 合并成「我和他」、唯一 ¥19 会员、下线神域孤儿页、先修埋点、首测选型）。
3. ⚠️ 上面那份审计文档的「执行状态」表**只更新到 PR #18（2026-10-21 01:10）**。之后 #21–#31 又推进了阶段 3 的一部分和「我和他」收尾。**判断已完成范围请以 `git log` 为准，不要信那张表。**
4. `docs/README.md` 里推荐的 2026-04 战略文档是**历史基线**，与 10 月重构冲突的地方一律以后者为准（那些文档还在描述「人格宇宙图鉴平台 / 270 张卡牌收集 / UGC 入驻」的旧定位）。

---

## 5. main 上已经上线的东西

- **P0 女性向重构**：新定位首页、奶油日记皮肤、五 tab 导航、路由收敛（28 个前缀 308）、出生年份与 14 岁门槛、注册登录改版
- **阶段 1 · 修正门**（#15/#16）：首测 v3、结果页一键建档、`/start` 改测试大厅、统一 `test_start`/`test_finish`、修匿名双建号
- **阶段 2 · 合并**（#17/#18）：CPTI 并入「我和他」（入口 `/xpti/couple/`，`test_id: wohe`）、唯一 ¥19/月会员 `/member/`，¥9.9 首月 / 季卡 / 年卡下线
- **阶段 3 · 部分**：#28 CPTI 配对与偷偷测并入「我和他」（旧 CPTI 路由 308，保留分享链接与付费访问）；#29 结果页/内容页统一 journal token、底栏按流量排序
- **付费链路**：#25 付费点收敛、#26 微信内支付引导 + 过期订单 cron、#27 深度报告服务端鉴权（付费内容不再进前端包）、#30 cron 修复、#31 幂等履约 `fulfillPaidOrder`（notify 与 reconcile 共用）

---

## 6. 下一步（阶段 3 剩余 + 收尾）

1. `/cpti/result/*`、`/cpti/scenarios/*` 正式重写（目前是 token 桥接，SEO 页换外壳但不改 URL）
2. `/xpti` 单人结果 → `/soulti` → `/mysti`（灵鉴命名与旧风格）→ 法务页/页脚
3. 长落地页从 6000–9000px 压到 ≤3 屏：一个 hero + 「测完你会得到什么」+ 开始按钮
4. 埋点复核：确认所有测试都上报 `test_finish`，`first_look_finish` 只在真实测试完成时上报——**在埋点对齐之前，漏斗数（22–39% / 11–19%）不能拿来当决策依据**
5. 阶段 4：每 2 周上一个小型女生向短测；清理约 110 个已 308 的源码页（单独 PR）

---

## 7. 红线

- **仓库是 public**。代码、`db/migrations`、`docs/` 全部对外可见。密钥只走 `.env.local` 和 Vercel 环境变量，任何情况下不进 diff、不进日志、不进示例文件。
- **支付、鉴权、RLS 一律服务端判定**。历史教训：couple 报告的付费部分、会员权益、深度报告都曾只在前端 gate，已逐个改成服务端（#17/#27/#31）。新功能别重复这个错误。
- **改表要写迁移文件**。`db/migrations/` 没有自动执行机制，人工在 Supabase SQL Editor 按序跑；涉及回填的要写清幂等性和跳过条件（参考 `fix/membership-migration-guard`）。
- **最小改动**。`AGENTS.md` 明确禁止顺手重构、重命名、重排相邻模块；发现无关问题就记录，不要一起改。

---

## 8. 验证命令

```bash
pnpm lint              # ESLint
pnpm build             # 生产构建（含图片生成 + 静态导出）
pnpm db:schema-smoke   # 校验数据库 schema 与代码预期一致
pnpm dev:turbo         # 需要复现 Turbopack 行为时
```

---

## 9. 这份文档的维护

任何一次大范围改动（合并阶段、换主线、改部署方式）之后更新本文第 0/5/6 节。它和 `AGENTS.md` 是给下一个 agent 的入口，别让它腐烂。
