# 开发

安装与用法看 [README](../README.md)，决策依据看[决策笔记](../.agents/notes/AGENTS.md)
（[internals.md](internals.md) 是按主题的索引），界面与文案规格看 [design.md](design.md)。

## 目录

| 路径 | 作用 |
| --- | --- |
| `src/index.ts` | Host 接线：活动事件、启动种子、排序队列、注册置顶列表路由 |
| `src/protocol.ts` | 两端共用的契约：路由路径、命令与响应形状、解析函数 |
| `src/order.ts` | 纯排序规则（`orderByActivity` / `nextMove`），不碰任何服务 |
| `src/pins.ts` | `PinStore`：置顶列表的内存状态、状态接口、过滤、幂等切换、老文件迁移 |
| `src/spec.ts` | 存储领域声明：`workspace_recency_order` 领域、`pins` 表、`pinnedAt` 记录 schema |
| `src/route.ts` | 置顶列表的 HTTP 处理函数（不依赖 Cordis，测试直接调） |
| `src/options.ts` | 配置解析与默认值 |
| `src/types.ts` | Host 侧用到的最小服务面（不 import DSH 包） |
| `src/client/index.ts` | Web Client 接线：菜单项、提示、刷新时机 |
| `src/client/pins.ts` | 页面侧置顶列表：读、发命令、可订阅快照 |
| `src/client/types.ts` | 客户端侧用到的最小服务面 |
| `test/order.test.ts` | 纯排序规则 |
| `test/protocol.test.ts` | 共享契约的解析与坏输入 |
| `test/pins.test.ts` | `PinStore`：读状态、过滤、切换、写失败、老文件迁移 |
| `test/spec.test.ts` | 领域声明的名字、版本、布局与记录 schema |
| `test/fake-pin-state.ts` | 内存假状态与假 `storageDomain`（给上面几份测试用，不是用例） |
| `test/route.test.ts` | 路由：读、写、幂等、400/405/503 |
| `test/host.test.ts` | Host 接线：活动排序、启动种子、路由注册、置顶与活动的相互作用 |
| `test/options.test.ts` | 配置解析 |
| `test/notes.test.ts` | 决策笔记格式（进类型检查） |
| `test/client.test.mjs` | 页面侧：菜单项、命令、失败提示与刷新（要浏览器全局） |
| `test/artifact.test.mjs` | 构建产物冒烟：经典脚本契约、基线模块、Host 导出面 |
| `test/run-all.mjs` | 进程内测试 runner（原因见[笔记](../.agents/notes/implemented/testing/2026-11-14-tests-run-in-one-process.md)） |
| `scripts/check-package.mjs` | 打包自检：导出路径、classic script 契约、基线模块、语言资源、`files` |
| `tsdown.config.ts` | 三份构建：Host（ESM）、类型声明、客户端（classic script） |
| `docs/` | 机制文档；表格见 [docs/AGENTS.md](AGENTS.md) |
| `.agents/notes/` | 决策笔记：为什么这么做、放弃了什么 |

## 命令

```sh
pnpm install            # 或 npm install（见「装进真实 profile」）
pnpm run build          # tsdown：lib/index.js + lib/types/** + lib/client.js
pnpm test               # = node test/run-all.mjs（进程内跑全部用例）
pnpm run typecheck      # Host（含测试）与 Web Client 两个工程各查一遍
pnpm run check          # typecheck + test（不构建）
pnpm run check:package  # 打包自检，需要先 build
```

单边重建：`pnpm run build:host` / `build:types` / `build:client`。三份配置共用 `lib/`，所以单独重建
一端不会删掉另一端（`clean` 关着，清理只在 `prebuild` 里做一次）。

`pnpm run test:runner` 是 `node --test` 的原生入口，留着给能起子进程的环境用；本项目自己的口径是
`pnpm test`。

`package.json` 的 `packageManager` 决定各台机器用哪个 pnpm；pnpm 12 会把它自己记进
`pnpm-lock.yaml` 的 `packageManagerDependencies`（含各平台二进制的哈希），那段是自动生成的，不要手改。

## 两份类型工程

| 工程 | 覆盖 | 为什么分开 |
| --- | --- | --- |
| `tsconfig.json` | `src`（不含 `src/client`）+ `tsdown.config.ts` | Host 侧不该看到 DOM：`lib` 里没有浏览器 API，让它在类型层面就「能」引用 browser API 是隐患 |
| `tsconfig.client.json` | `src/client` | 要 DOM 与 `react-jsx`；`"types": []` 连 node 的类型都不加载 |
| `tsconfig.test.json` | `src` + `test` + `scripts`（继承 Host 那份） | 测试与源码一起查；`.mjs` 不进（理由见下） |

`.test.ts` 进类型检查，`.test.mjs` 不进：后者要 `globalThis.window` 或构建产物，硬塞进没有 DOM 的
工程只会逼出一堆断言。这条分工写在
[测试跑在一个进程里](../.agents/notes/implemented/testing/2026-11-14-tests-run-in-one-process.md)。

## 运行时依赖

Host 端真的 import 的包只有两个：`@deepseek-ai/dsh-storage-domain`（领域声明要用它的
`defineDomain()` / `domainTable()`）与 `zod`（记录 schema 必须是 zod 类型）。两者的声明方式不同。

| 包 | 声明 | 版本 | 为什么 |
| --- | --- | --- | --- |
| `@deepseek-ai/dsh-storage-domain` | `peerDependencies`（+ `devDependencies` 供类型检查与构建） | `>=0.2.2-rc.3 <0.3.0` | 它本来就在宿主安装的依赖图里，一份就够；跟着宿主升级，不把两份 zod / 两份领域实现带进同一个进程 |
| `zod` | `dependencies` | `4.6.6`（精确） | `domainTable()` 要的 `ZodType` 必须与 storage-domain 自带那份 zod 同一版本；`^4.6.6` 会装成 4.6.7，两份 zod 的类型名义不兼容，`tsc` 当场报 `ToJSONSchemaParams is not assignable` |

为什么 peer 在 DSH 里解析得到：宿主启动时装了一层包映射（`dsh-app-boot` 的
`createRuntimeResolution()` 扫描整个安装目录的依赖图，再由 `installRuntimeInterception()` 装进
Node 的 ESM/CJS 加载器）。这份安装的映射表有 588 条，含
`@deepseek-ai/dsh-storage-domain@0.2.2-rc.3`、`@deepseek-ai/dsh-storage@0.2.2-rc.3`、
`@deepseek-ai/cordis@4.1.0`、`zod@4.6.6`。同一生态里的 `dsh-context` 就是这个写法：`@deepseek-ai/*`
全放 peer，只有 `zod` 放 `dependencies`。

边界与代价：**映射只在 DSH 进程里装**。脱离宿主、用纯 Node 直接 `import lib/index.js` 会
`MODULE_NOT_FOUND`（`createRequire(...).resolve('@deepseek-ai/dsh-storage-domain')` 在宿主外实测失败）。
这与本仓库其它 peer 约定一致，`devDependencies` 只为类型检查与构建存在。

`@deepseek-ai/dsh-storage` 与 `@deepseek-ai/cordis` 都不在这里声明：本插件没有 import 它们，它们只是
`dsh-storage-domain` 的（多层）peer，由宿主那份 `dsh-storage-domain` 自己解析——同一层映射里有它们。
放进 `dependencies` 也能修好，但会在 profile 里多出副本、改变同 profile 其它插件的解析结果。

理由与实测见[笔记](../.agents/notes/implemented/architecture/2026-11-19-pins-live-in-a-storage-domain.md)。

## 产物契约

`pnpm run build` 出三个产物，各自有硬约束：

- `lib/index.js`：ESM，导出 `apply` / `inject`，外部依赖一律不打包（`deps.neverBundle`）。
- `lib/types/**`：按源码模块拆开的 `.d.ts`，不含 `src/client`（那里要 React 与 DOM）。
- `lib/client.js`：**经典脚本**，以 `window.__ModuleLoader__.load(` 开头、模块 id 等于包名，只有
  `react` / `react/jsx-runtime` 保持 `require`，其余内联。理由见
  [笔记](../.agents/notes/implemented/architecture/2026-11-14-client-artifact-is-a-classic-script.md)。

`scripts/check-package.mjs` 与 `test/artifact.test.mjs` 就是从这两侧盯这份契约的：前者只读文本，
不需要构建环境也能跑；后者真的按宿主方式执行一遍产物。

## 装进真实 profile

装发布版：在 DSH 的「设置 → 插件」里用「添加插件」填包名
`@he0119/dsh-workspace-recency-order`，或让 agent 用插件管理器的 `install_bundle` 指向这个包名。npm 上的
包自带 `lib/`（发布时由 `prepare` 现场构建），装完刷新页面——客户端那一半是新加载的模块，不刷新看不到
菜单项。升级同样走 npm：改 `package.json` 里那个版本范围，或者让插件管理器做一次更新。

装本目录（改这个插件时）：先在源码目录构建，再把它 `link:` 进 profile。装本地目录时 pnpm **不会**替你跑
构建，所以顺序是 `pnpm install`（会跑 `prepare`：prebuild + build）之后
`pnpm add link:<本目录的绝对路径>`。`link:` 是软链（`file:` 是复制一份快照，改完要重装），之后只要重新
`pnpm run build`（客户端那一半只需 `build:client`）就生效，不用重装。

改完源码之后：Host 侧改动要重启 DSH（宿主进程里跑的是 `lib/index.js`）；只改客户端的话，重新
`pnpm run build:client` 再刷新页面即可。

## GitHub 上的检查与发布

五份配置各管一件事：

| 文件 | 干什么 |
| --- | --- |
| [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) | push 到 `main` 与每个 PR 跑：install → typecheck → build → check:package → test，与本地跑的顺序一致 |
| [`.github/workflows/publish.yml`](../.github/workflows/publish.yml) | 推 `v*` 标签时先把 `ci.yml` 那套检查跑一遍，通过后发 npm、再建 GitHub Release |
| [`.github/workflows/autolabeler.yml`](../.github/workflows/autolabeler.yml) | 按 PR 标题（约定式提交）给 PR 补标签 |
| [`.github/autolabeler.yml`](../.github/autolabeler.yml) | 上面那条规则表：`feat:` → `enhancement`、`fix:` → `bug`、`docs:` → `documentation`，其余维护类 → `chore`，带 `!` 的额外打 `breaking-change` |
| [`.github/release.yml`](../.github/release.yml) | Publish 建 Release 时按标签分节 |

发布只在推 `v*` 标签时发生：版本号与标签怎么对齐、首版为什么必须手动发、Publish 的三道校验与失败后
怎么重试，都写在 [releasing.md](releasing.md)。

## 没有浏览器控制时

只能在命令行做到：类型检查、单元测试、产物自检与 `test/artifact.test.mjs` 的加载冒烟。**菜单项有没有
出现在工作区行上、图标画出来是什么样、提示语位置对不对，都必须在真实页面上看**——没有看过就照实说
「未验证」，不要从「测试全绿」推断界面正常。
