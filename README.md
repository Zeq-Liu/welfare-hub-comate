# AI 福利社 · WPS CoMate

把 WPS CoMate 的智点额度接入 Agent2API。

## 装什么

CoMate 是 WPS 的编程助手，模型走 `https://comate.wps.cn` 的 OpenAI
兼容接口，鉴权靠浏览器 Cookie 里的 `wps_sid`。这个插件把这条链路
适配成 Agent2API 的 provider。

## 登录

从浏览器里复制 `wps_sid` 的值：

1. 浏览器登录 [comate.wps.cn](https://comate.wps.cn)
2. 打开开发者工具 → 网络 → 任一请求 → 请求头里的 Cookie
3. 找到 `wps_sid=...`，复制等号后面那段
4. 粘进 Agent2API 的添加账号窗口

整条 Cookie 也可以直接粘，插件会自己抠出 `wps_sid` 的值。

`wps_sid` 本身不过期，但上游随时可能让它失效。失效时插件报
「登录态已失效」并冷却账号，重新粘贴一个新的即可。CoMate 不支持自动续期。

## 模型

走 `https://comate.wps.cn/llmproxy/v1/user/models` 拉实时目录，不做内置快照。

## 余额

智点余额，界面显示：

- 主读数：`可用 X 智点`
- 明细：每日 / 月度已用与总量，带进度条
- 月度总量为不限量时，只显示月度已用

## 权限

| 项 | 值 |
| --- | --- |
| 出网域名 | `https://comate.wps.cn` |
| 内存 | 128 MiB |
| 并发 | 8 |

完整声明见 `wasm.json`。

## 构建

需要 Rust 与 `wasm32-unknown-unknown`：

```bash
rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown --release
```

产物在 `target/wasm32-unknown-unknown/release/agent2api_wasm_comate.wasm`。

SDK 用 [`ProvidersPlugin/Agent2Providers`](https://github.com/ProvidersPlugin/Agent2Providers)
的 `wasm/sdk`，走 git 依赖，不需要额外准备。

## 打包

```bash
node build.mjs
```

打成 `welfare-hub-comate-0.1.3-wasm32-unknown-unknown.zip`，同目录附 `.sha256`。

## 安装

「插件 → 更多操作 → 从文件安装」，选打包出来的 zip。

## 许可

AGPL-3.0-only。
