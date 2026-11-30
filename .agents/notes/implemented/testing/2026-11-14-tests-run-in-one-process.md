# Agent Note: 测试在同一个进程里跑，不靠 node --test 的进程隔离

Status: implemented

## Problem

`node --test test/*.test.ts` 会为**每个**测试文件起一个子进程，用管道读它的输出。在 DSH 的
Windows 沙箱里，子进程不能通过命名管道捕获输出，于是这条命令必然失败在 `spawn EPERM`——与测试写了
什么无关，整套测试一条都跑不起来。

## Decision

`pnpm test` 是 `node --test --test-isolation=none "test/**/*.test.ts" "test/**/*.test.mjs"`：
这个旗标让全部文件在同一个进程里依次跑，`node:test` 照旧注册与执行用例，只是不经过子进程隔离。

测试文件本身是 `.ts`，靠 node 自带的类型擦除运行，同一个文件也进 `tsconfig.test.json` 的类型检查。
碰浏览器全局的两份保持 `.mjs`：

- `test/client.test.mjs`：它要 `globalThis.window` / `document` / `fetch`，而 Host 侧的类型工程没有 DOM。
- `test/artifact.test.mjs`：它要加载构建产物 `lib/client.js`，在浏览器语义下执行。


## Alternatives considered

**只在 Linux/macOS 上跑测试，Windows 上就不验证。** 开发机就是这台 Windows，等于把「改完不验证」
写成常态。

**自己写一个进程内 runner**（本仓库 2026-11 之前就是这么做的）：把每个文件 `import()` 一遍、逐个
`try/catch` 汇总。能用，但等于自己维护一个启动器，而且它旁边那条 `test:runner` 原生入口在本机根本跑
不起来。Node 24 的 `--test-isolation=none` 把这层自己写的代码省掉了，于是换成旗标。

**换 vitest / jest。** 它们同样按文件开 worker（jest）或依赖 worker 线程与子进程（vitest）；为了绕开
沙箱限制引一整套测试框架，代价比一个旗标大得多。

**把测试都写成 `.mjs`，靠 JSDoc 类型。** 那就失去「测试也进类型检查」这一半——测试里传错参数、写错
字段名不会被 tsc 拦住。

## Consequences

- 测试文件之间不隔离：某个文件在模块顶层抛错会影响同进程的其余文件的执行环境。因此模块顶层只做
  「读文件、拼假对象」这类不会失败的事。
- 全套用例在同一进程里不到 1 秒跑完；没有按真实时间等窗口的用例，定时器都调到 0。
- `.mjs` 的两份不进类型检查，这是有意的：它们借浏览器/产物的真实语义，硬塞进 tsconfig 只会逼出一堆
  `as unknown as` 断言。
