# 一键签到 / One-click check-in

> 给 Magpie 加一个页面：点一次，给所有**已登录**、且供应商提供每日签到入口的账号领取免费积分。

Magpie 官方已经提供 `magpie accounts checkin`，但它藏在命令行里。这个插件把同一件事做成一个页面和一颗按钮：不新增签到协议、不碰登录凭据，也不绕过验证码。

![一键签到页面](docs/screenshot.png)

截图使用虚构的演示账号与演示数据。

> Magpie 自带的 Usage 页也有 **Check in all**。这个插件不替代它，而是提供一个独立的、按账号归类的签到页。建议只从其中一个入口签到；两个按钮同时点会产生不必要的并发请求。

## 功能

- **一次点击，检查全部账号**：依次运行 Magpie 官方的 `magpie accounts checkin --json`。
- **覆盖内置与插件供应商**：WorkBuddy、Trae CN、MiniMax Code、Qoder，以及任何通过 `auth.checkin` 声明了签到的供应商插件（例如 CodeArts、ZCode、书生·端砚、豆包工作）。
- **结果说人话**：区分“本次新领”和“今日已到账”，并按供应商列出今日到账数值；新签到、今日已签、需要验证码/官方客户端、暂时不可参与都分开展示。
- **不重复领取**：同一个账号当天已经领过的，会标成“今日已签到”，不会重复请求领取。
- **不自动重试**：失败不会循环打供应商接口；处理完网络或客户端后，再点一次即可。
- **只在本机运行**：本地服务只监听 `127.0.0.1`，每次启动生成随机令牌；不读取、不保存、不上传登录凭据。

## 安装

### 从 GitHub 安装

仓库带 `magpie-plugin` topic 后，会出现在 Magpie 的 **插件 → 发现 → 非官方插件 · GitHub**。也可以直接：

```powershell
magpie plugin add github:TheFold060629/magpie-one-click-checkin
```

或使用本地文件夹开发：

```powershell
magpie plugin add .\magpie-one-click-checkin
```

安装后，在 Magpie 侧边栏的“插件”分组里打开 **一键签到**。

### 要求

- Magpie `>= 0.1.5452`（已在 `0.1.5452` 验证页面服务和 `MAGPIE_EXE`；更旧版本没有验证）。
- 至少一个已登录、且供应商提供签到入口的账号。
- 插件运行在 Magpie 的插件宿主里；不需要额外安装 Node 或 Bun。

## 使用

1. 确认要签到的供应商账号已经在 Magpie 里登录。
2. 打开 **一键签到** 页面。
3. 点击 **一键签到**。
4. 看结果：
   - **本次新领取**：这次真正领到的账号与积分数值。
   - **今日已到账**：今天早些时候已领、这次只读回的结果；按供应商拆开，因为不同供应商的单位可能不同。
   - **需要你处理**：验证码、必须在官方客户端签到、网络失败等。
   - **今日已签到**：今天已经领过，不会再领一次。
   - **暂时不可参与**：当前没有活动，或账号不符合条件。

按钮运行期间会锁定；完成后有 15 秒冷却，避免误触导致连续请求供应商。冷却结束后可以“再检查一次”，用于重试之前失败的账号。

## 状态说明

| 状态 | 含义 | 需要做什么 |
|---|---|---|
| `claimed` | 本次签到成功并领取了积分 | 无 |
| `done` | 今天已经签过 | 无 |
| `captcha` | 供应商要求验证码 | 到供应商自己的应用里完成签到；插件不会代解 |
| `own-app` | 供应商只允许在自家 App 内签到 | 打开对应客户端签到 |
| `ineligible` | 账号不能参加当前活动 | 查看供应商提示；有时需要先开通免费套餐 |
| `inactive` | 当前没有签到活动 | 等活动开放 |
| `failed` | 没有成功 | 看供应商提示；确认网络/客户端后再试 |

`captcha` 和 `own-app` 不是 bug，也不应该由插件绕过。Magpie 的签到契约明确要求把这两种情况交给用户。

## 安全与隐私

- 插件只运行固定的 `MAGPIE_EXE accounts checkin --json`，不拼接用户输入，不经过 shell。
- 本地 HTTP 服务绑定 `127.0.0.1`，随机令牌校验，校验 `Host` 与来源；页面运行在 Magpie 的沙盒里。
- 插件不读取 token、cookie、`plugin-auth.json` 或其他登录文件；只解析 CLI 的标准输出。
- 结果只保存在内存中，供当前页面和 `/api/status` 使用；Magpie 或插件重启后清空。
- 不自动签到、不在后台定时运行；只有你点击按钮才会执行。

## 工作原理

```text
Magpie 页面（沙盒）
   │  token + POST /api/checkin
   ▼
本机服务 127.0.0.1:3485
   │  spawn(MAGPIE_EXE, ["accounts", "checkin", "--json"])
   ▼
Magpie CLI
   ├─ 内置签到：WorkBuddy / Trae CN / MiniMax Code / Qoder
   └─ 插件签到：所有声明 auth.checkin 的供应商
```

CLI 的退出码可能因为部分账号失败而非零，但 stdout 仍然是有效 JSON。插件会保留并展示这些部分结果，而不是把整次签到判为失败。

## 常见问题

**为什么结果里没有某个供应商？**

该供应商没有登录，或没有声明每日签到入口。签到不是“所有供应商都有”的能力；插件只处理 Magpie 能识别到签到入口的账号。

**为什么豆包工作显示“需在官方客户端”？**

豆包工作要求在其客户端窗口打开时签到。这是供应商的限制；打开客户端后再点一次即可。

**为什么 CodeArts 显示登录过期，但之前签到成功？**

签到使用的登录状态与用量读取可能是不同链路。以 CLI 返回的签到结果为准；如果持续失败，请在 Magpie 里重新登录该供应商。

**可以自动每天签到吗？**

Magpie 自己可以在设置里每天自动签到。这个插件刻意只做“用户点击一次”的入口，不额外增加后台定时任务。

**端口 3485 被占用怎么办？**

在 Magpie 的插件选项里把 `port` 改成其他值，然后重新打开页面。插件会优先复用同版本的服务；端口被其他程序占用时会在插件日志里说明。

## 开发与测试

```powershell
npm test
npm run check
```

测试覆盖：

- CLI 输出中混入日志、ANSI、BOM、字符串里的括号；
- 空数组、非法 JSON、非对象条目；
- 成功、部分失败、非零退出码、超时、缺少 `MAGPIE_EXE`；
- HTTP 令牌、Host/Origin 校验、并发点击合并、冷却、状态读取；
- 页面模板、CSP、令牌注入、主题变量转义；
- 清单字段与运行时文件完整性。

本地端到端验证使用真实的 Magpie CLI；测试记录见仓库的 `docs/verification.md`。

同类项目调研、采用与拒绝的设计见 `docs/prior-art.md`。

## 发布

- GitHub topic：`magpie-plugin`
- npm（可选）：`npm publish`
- 推荐列表（可选）：向 [magpie-community/plugins](https://github.com/magpie-community/plugins) 的 `registry.json` 提 PR

Magpie 没有公开的插件收入/分成计划；本插件按 MIT 许可证免费发布。若未来有官方计划，以 Magpie 的公开规则为准。

## 验证范围

已在 Windows 11、Magpie `0.1.5452` 上完成：

- 46 项自动化测试（CLI 解析、进程超时、HTTP 鉴权与 CORS、服务接管、并发、冷却、模板与清单）；
- 通过本地 Magpie 宿主安装，并使用真实的 `magpie accounts checkin --json` 端到端签到；
- 1440×900 浅色/深色与 390×844 移动视口的 Playwright 检查，无脚本异常、请求失败或横向溢出。

完整记录和已知限制见 `docs/verification.md`。验证不等于覆盖所有供应商的所有服务端状态。

## English

One-click check-in for Magpie. It runs Magpie's own `accounts checkin --json` command once, then shows every account's result: newly claimed credits, already checked in, captcha, vendor-app-only, inactive, or failed. It never bypasses a captcha, never stores credentials, and only listens on loopback with a per-launch token.

```powershell
magpie plugin add github:TheFold060629/magpie-one-click-checkin
```

Requires Magpie `>= 0.1.5452` and at least one signed-in account whose provider offers a daily check-in.

## License

MIT © 2026 TheFold060629
