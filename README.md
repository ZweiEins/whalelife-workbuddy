# WorkBuddy · WhaleLife 插件

在 WhaleLife 里查看 WorkBuddy 账号的积分余额、积分包到期时间、消耗走势和每日签到。

作者：艾汐　协助者：勘

## 它做什么

- 自动发现本机 `~/.waygate/wb/credential.json` 和 `~/.waygate<数字>/wb/credential.json`（每个目录一个账号；`.waygate.bak` 这种备份目录不算，编号按目录里的数字，`.waygate2` 就是「号 2」）。也可以自己在 `data/config.json` 里写 `accounts` 列表：
  ```json
  {
    "accounts": [
      { "id": "wb1", "label": "号 1", "credentialPath": "C:\\Users\\你的用户名\\.waygate\\wb\\credential.json" },
      { "id": "wb2", "label": "号 2", "credentialPath": "C:\\Users\\你的用户名\\.waygate2\\wb\\credential.json" }
    ]
  }
  ```
- 打开页面 `http://127.0.0.1:9270/plugins/buddy-credits/`（或 WL 左侧导航的「WorkBuddy」）就能看到：
  - 顶部一条汇总：合计积分、几个号、几个包、今日消耗、近 7 天消耗、7 天内到期多少分
  - 每个账号一张卡片：昵称、可用积分、反代端口在不在线、登录态到期、近 24 小时走势
  - 积分包排成网格，每个包带占比条和「剩 N 天」，7 天内到期的描黄边
- 右上角刷新按钮；60 秒内用缓存。
- 顶部「签到」按钮跑 `wb checkin`（签到领积分 + 跑成长任务），旁边显示今日是否已签、连续天数。
- 顶部「启动反代 / 停止反代」和卡片右上角的「反代 8786 在线」按钮能直接起停本机 wb（`wb --port N`）。停之前先查端口是谁在听，只有命令行里带 `waygate` 的进程才会被结束；端口被别的程序占着就报错、不动它。反代不在跑时顶部会红条提示「WL 调模型会失败」。
- 「提醒线」输入框存进 `data/config.json` 的 `lowThreshold`（默认 300）：任一账号总分低于它，页面顶部冒红条，卡片上也标红。
- 每次查询往 `data/history.json` 记一条采样，页面画余额折线；同一分钟内只留最后一条，保留 7 天。
- 反代在线状态按「号 1 = 8786、号 2 = 8787…」探端口（只连一下，不读 key），跟 `反代开关.ps1` 的顺排一致；离线时卡片右上角标红，那通常意味着 WL 调模型会失败。
- 今日 / 近 7 天消耗由 `data/history.json` 的采样算出（正数是掉的分，负数是签到领回来的）。
- **定时签到**：积分页顶栏下面一行，勾上「自动签到」、填个时间（默认 08:00），插件每分钟看一眼，到点且今天还没签过就把所有带凭证的号各签一遍。今天已经签过的号不重复敲上游（缓存里今天都显示已签就直接记「跳过」）；失败了隔 30 分钟再试一次，不会每分钟重试。上次自动签到的日期、时间、每个号的结果都记在 `data/checkin.json` 的 `auto` 里，页面上直接看得到。
- **「消耗」页签**：按天、按模型看积分花在哪儿。数据来自上游 `/billing/meter/get-user-request-usage`（国内版、国际版同一条路径，不带 `/v2`），翻最近 7 天、每页 500 条，按号汇总成「今日 N 分 / M 次」「近 7 天 N 分 / M 次」、7 天柱状图和每个模型的分数与次数。结果缓存在 `data/usage.json`，2 分钟内不重查；点「刷新」才会真去上游翻一遍。
- 注册了一个只读工具 `workbuddy_credits`，在 WL 对话里可以直接问「我还剩多少分」。

## 前置条件

- WhaleLife（0.1.30 实测通过），插件放在 `D:\WhaleLife\whalelife\plugins\buddy-credits\`。
- 凭证来自 [waygate-workbuddy](https://github.com/zhanghaojie513/waygate-workbuddy)（MIT）：先在整机上 `npm i -g waygate-workbuddy`，再 `wb login` 登录 WorkBuddy 账号。默认凭证在 `~/.waygate/wb/credential.json`；要挂第二个号时用 `WAYGATE_HOME` 换目录再登录一次即可：
  ```bat
  set WAYGATE_HOME=%USERPROFILE%\.waygate2
  wb login
  set WAYGATE_HOME=%USERPROFILE%\.waygate3
  wb login
  ```
  装了反代之后在 WL 里加一个 `openai-compatible` provider 指向它的 `http://127.0.0.1:8786/v1` 就能当模型用。插件只读这些凭证，不修改它们；凭证续期由 waygate-workbuddy 自己负责，所以请让 `wb` 保持运行。

## 其他平台（千问办公 / Qoder / MiniMax）

积分页除了 WorkBuddy 的号卡，还会有千问办公、Qoder、MiniMax 三张平台卡；账号、模型、消耗三个页签也各带它们一块。这块的数据都来自本机已有的登录态，**插件自己不负责登录、也不起反代**，凭证过期了要去对应的工具里重新登录。

- **千问办公（QwenWork）**：**必须借助别人的插件和网关才能用**，本插件只读它的登录态和额度，不自己接千问。
  - 网关本体是 [magpie](https://github.com/yetone/magpie)（本机装在 `G:\麻雀\magpie`，配置在 `~/.config/magpie/`）。
  - 千问这一路靠社区插件 [magpie-plugin-qwenwork](https://github.com/harwinvoid/magpie-plugin-qwenwork)，本机在 `G:\麻雀\plugins\qwenwork`。装插件：`magpie plugin add G:\麻雀\plugins\qwenwork`，再 `magpie plugin login qwenwork` 走设备码授权；登录态写在 `~/.config/magpie/plugin-auth.json` 的 `qwenwork` 里。
  - 使用千问模型要让 **magpie 和 qwenwork 插件都开着**（网关 `http://127.0.0.1:3425/v1`）；关掉后登录态没人续，面板读不到额度，模型也调不了。
  - 面板读额度走 `https://gateway.qwenwork.cn/api/v1/adapter/user/account-context`。千问的签到接口目前 404，卡上会写「签到接口未开放」，要签到请到千问客户端里手动签。
- **Qoder（Qoder CN）**：靠 [waygate-qoder](https://github.com/zhanghaojie513/waygate-qoder)（`npm i -g waygate-qoder`，命令 `qoc`）。`qoc login` 浏览器设备授权登录，凭证在 `~/.waygate/qoc/credential.json`；面板读 `openapi.qoder.com.cn` 的 `/sash/api/v2/me/usage` 和活动接口，模型清单优先用 `qoc models`（免费档目前解析出 0 个，面板会如实写出来）。签到活动现在免费账号领不到，会显示「当前没有可领取的活动」，需要 Pro 试用或付费订阅。
- **MiniMax（MiniMax Code）**：靠 [waygate-mmcode](https://github.com/zhanghaojie513/waygate-mmcode)（`npm i -g waygate-mmcode`，命令 `mmcode`）。`mmcode login` 浏览器设备授权登录，凭证在 `~/.waygate/mmcode/credential.json`；面板读 `agent.minimax.cn` 的 `get_membership_info` 和 `credit/details`，模型清单来自 `mmcode models` + `model_display` 的可用状态。每日签到领积分（400，连签第 4、7 天各 1000），积分 30 天有效，只限 MiniMax Code 里用；免费积分目前能选 `MiniMax-M3`、`MiniMax-M3.1-Flash`，另外两个要订阅或买积分。**注意同一账号同时只有一个有效会话**：给 mmcode 用专用账号，别再用它登官方客户端，不然会被踢下线。

> 这三家和 WorkBuddy 不一样：面板上的「令牌到期」是 access token 的到期时间，带刷新令牌的会自动续期，不用每天重登；只有显示「没有刷新令牌」或者持续报登录态过期，才需要回去重跑一次登录命令。

## 安装

### 一键脚本（包里自带）

```bat
安装.bat
```

它会：没装 waygate-workbuddy 就先 `npm i -g` → 没登录态就 `wb login` → 跑 `setup.mjs` 把插件装进 WL 插件目录、写账号表、把每个号接成 WL 的模型 provider。

单独跑 `setup.mjs` 也行，参数：`--wl-dir <WL 根目录>`、`--no-provider`（只装面板）、`--qwen`（额外加 qwen4-max）、`--bind`（把 WL 对话绑到第一个号，默认不改）、`--test`（存完跑模型测试）。详细见 [INSTALL.md](INSTALL.md)。

起停反代用 `反代开关.bat`（已在跑就停，`-Stop` 强制停，`-NoCheckin` 跳过签到），只签到用 `checkin.bat`。想全程无黑窗就用 `反代开关.vbs` 双击：它管国内号的起停和签到，登录过国际版的话也会一起管 8377 的起停和签到。端口从 8786 顺排，被别的程序占着的端口会跳过并报出 PID，不会误杀。

### 手动装

1. 先跑 `node setup.mjs --wl-dir <你的 WL 目录>`（或双击 `安装.bat`），它会把这整个目录装到 `<WL>\plugins\buddy-credits\`；也可以手动把本目录里的文件放进 `<WL>\plugins\buddy-credits\`。
2. 重启 WhaleLife（新顶层插件只有重启才会被扫到）。
3. 刷新 WL 控制台，左侧导航出现「WorkBuddy」，点开即可。

## 积分口径

- 可用积分：每个积分包取 `CycleCapacityRemainPrecise` 求和（官方客户端「可用积分」的口径）。
- 到期时间：`CapacityType === 4`（按月发的体验版）取 `CycleEndTime`；其余一次性积分包取 `DeductionEndTime`。
- 剩余为 0 的积分包不显示。
- 页面上的「登录态到期」来自凭证里的 `expiresAt`，和积分包到期无关。

## 接口

- `POST /plugins/buddy-credits/state`：返回 `{ at, lowThreshold, usage: { today, week, hasToday, hasWeek }, summary: { accounts, loggedIn, total, pkgCount, lowCount, expireSoonPoints, expireSoonCount }, checkin: { ok, todayCheckedIn, streak, todayCredit, totalCredits, activityName, error }, accounts: [{ id, label, nickname, loggedIn, total, port, relayOnline, packages: [{ name, remain, expireAt, expireMs, daysLeft, share, type }], samples: [{ t, total }], tokenExpiresAt, tokenExpiresInHours, error }] }`。
- POST body `{"force": true}`：忽略缓存立即查（页面那个「刷新」走这条）。
- `POST /plugins/buddy-credits/settings`，body `{"lowThreshold": 300}`：存提醒线，返回新的 state。
- `POST /plugins/buddy-credits/checkin`：跑一次 `wb checkin`，返回 `{ ok, code, output, error, status }`。
- `POST /plugins/buddy-credits/relay`，body `{"id": "wb1", "action": "start"}`（或 `"stop"`）：起停这个号的反代，返回 `{ ok, port, online, already?, pid?, error? }`。同一次只能有一个起停进行中（并发返回 429）。
- `POST /plugins/buddy-credits/account-add`，body `{"name": "3"}`（也收 `waygate3`、`.waygate3`）：建 `~/.waygate3/wb` 目录，返回新的账号列表。
- `POST /plugins/buddy-credits/account-remove`，body `{"id": "wb3", "confirm": true}`：停掉该号反代 → 删 `~/.waygateN` 整个目录 → 清 config/history/checkin/relay/login 里的记录。**不带 confirm 一律不删**；号 1、主目录外的路径、目录名不合 `.waygate2–9` 的都拒绝。
- `POST /plugins/buddy-credits/auto-checkin`，body `{"enabled": true, "time": "08:00"}`：存定时签到的开关与时间（时间格式不对回 400），返回 `{ ok, autoCheckin: { enabled, time, last } }`。
- `POST /plugins/buddy-credits/usage`：返回 `{ at, ttlMs, accounts: [{ id, label, kind, ok, error, nickname, uid, today: { credit, requests }, week: { credit, requests }, days: [{ date, credit, requests }], byModel: [{ model, credit, requests }], at }] }`（days 是最近 7 天，从今天往前排）。body `{"force": true}` 忽略缓存。失败的单号 `ok: false` 并带 `error`，不影响其他号。
- `state` 里多了 `autoCheckin: { enabled, time, last: { day, at, ok, text } }` 和 `wlFix: { at, wl, core, pond, changed, error }`。
- 页面：`/plugins/buddy-credits/`（导航名 WorkBuddy）。
- 工具：`workbuddy_credits`（参数 `force: boolean`，只读）。

## 开发工具

```
node tools/ui-shot.mjs out.png [--path=/plugins/buddy-credits/] [--wait=2500] [--width=1280] [--eval="<js>"]
node tools/reload.mjs          # 拿本机控制台 cookie 重载插件，然后核对页面/state/accounts
node tools/acc-test.mjs        # 假 ctx 跑一遍所有路由，看注册与页面字节
node tools/remove-test.mjs     # 建假 .waygate4，验移除账号的 11 项（含拒绝路径）
node tools/ui-pill-test.mjs    # 无头 Chrome 点账号页 pill：确认态 / 4 秒退回 / 可选真停一次
node tools/new-features-test.mjs   # 定时签到配置 + 消耗明细 + 补丁状态，17 项（会真打网络）
node tools/ui-failure-test.mjs     # 失败路径审查：无头 Chrome 全新配置目录，把每个接口打成 500 / 断网 / 垃圾 JSON
node tools/pack.mjs                # 打 release 包 + 对比作者 0.3.0 的 PR 补丁包，放到桌面
```

无头 Chrome 截插件页：先 `POST /api/login {}` 拿本机控制台的 `whale` cookie，塞进无头 Chrome，再整页截图（可截到视口以下）。用来改完页面自己核对渲染。只读，不点按钮、不改配置，截完就把 Chrome 收掉。

## 思考等级

每个反代模型在 WL 控制台 → 模型配置里都有一个「思考等级」下拉（跟随服务默认、极低、低、中、高、更高、最高），改完保存就生效，不用动源码包。各模型实测的默认行为：

- 国内反代 `deepseek-v4.1-flash`：默认不思考，选一个等级（传 `reasoning_effort`）才会出 reasoning。
- 国内 `qwen4-max`、`hy4flash-free`、`hy4std`：默认就思考。
- 国际版 `hy4.1-flash`、`kimi-k3.2-flash`、`hy4-flash`：默认就思考；带 `reasoning_effort` 也能传进去，只是思考量差别不大。

想要哪个模型开思考，就在 WL 里给它选个等级即可。

## 注意

- 它调用的是 WorkBuddy 的网页登录态接口 `https://copilot.tencent.com/v2/billing/meter/get-user-resource`，不是官方公开 API，可能随官方升级而失效；失效时页面会显示具体错误。
- 凭证文件只在本机被读取，插件不会把凭证或积分数据发到别的地方（除了这个官方接口本身）。
- 查询的是你自己的登录态，请只在自己的机器上部署。

## 本机 WL 侧补丁

`apply-wl-fixes.mjs` 给 WhaleLife 本体打两处补丁（幂等、先备份、`--dry-run` 只看不改、`--only core|pond` 只打一处）：

- `core/model-response-error.ts`：反代流式返回的空串 `finish_reason` 也按 `missing` 处理，否则带工具的请求会整批被拒（日志「工具调用不完整或结束状态异常」）。
- `plugins/pond-letter/main.js`：鱼塘唤醒失败从固定 1 秒重试改成指数退避（1s 起翻倍，上限 30 分钟），成功一次清零。`main.js` 是构建产物，插件更新会覆盖这两行，到时重跑脚本。

定位顺序是 `<WL>/core` → 更新器里 `active` 的版本 → 最新发布目录，先认正在跑的工作区；作者原版在本机 `state.json` 的 `active` 为 `null` 时会去改没在用的 `releases/0.1.6`。

## 更新

### 0.1.15

- 积分页多了三张平台卡：**千问办公、Qoder、MiniMax**。每张卡跟号卡同一套结构：顶部光溜的摘要、可用积分、令牌到期（自动续期）、签到状态、按「包」排的积分明细；按钮收进顶部「签到（全部）」，跟定时签到一起也会带这三家。
- 顶部合计改成**跨平台总分**（含三家的积分），后面跟一行分平台明细；三家的数字不参与 WorkBuddy 的走势、提醒线和到期统计。
- 账号、模型、消耗三个页签也各加了三家的只读卡片：账号页有凭证路径、uid、令牌到期（含刷新令牌提示）、签到状态，以及「重新登录 / 签到 / 标签 / 存」；模型页列三家的模型清单和可用状态（Qoder 免费档清单解析出 0 个会如实写）；消耗页 Qoder 有近 7 天柱状图和累计消耗，MiniMax 是积分批次账本，千问只有余额（上游不给按天/按模型明细）。
- 千问办公必须配合 [magpie](https://github.com/yetone/magpie) 和 [magpie-plugin-qwenwork](https://github.com/harwinvoid/magpie-plugin-qwenwork) 才能用（见「其他平台」一节）；Qoder 靠 [waygate-qoder](https://github.com/zhanghaojie513/waygate-qoder)，MiniMax 靠 [waygate-mmcode](https://github.com/zhanghaojie513/waygate-mmcode)。
- 三家当前状态：Qoder 免费档 0 分、没有可领的签到活动；MiniMax 免费 400 分、每日签到 400；千问 2989 分、签到接口 404 未开放。

### 0.1.14

- **定时签到**：积分页顶栏下面多一行「自动签到 + 时间」，存进 `data/config.json` 的 `autoCheckin`（默认开、08:00）。插件每分钟看一眼，到点且今天没签过就跑一遍所有带凭证的号；缓存里今天都显示已签时记「跳过」而不重复请求；失败隔 30 分钟再试。上次结果（日期 + 每号结果）存在 `data/checkin.json` 的 `auto`，页面直接显示。
- **「消耗」页签**：按天、按模型的积分消耗。上游 `/billing/meter/get-user-request-usage`（国内 `copilot.tencent.com`、国际 `www.workbuddy.ai` 同一条路径，作者 0.3.0 的写法少了这个前缀会 404）。翻 7 天、每页 500；卡片给今日/近 7 天的分数与次数、7 天柱状图、每个模型的分数与次数；缓存 `data/usage.json` 2 分钟，`force` 才重查。
- **WL 两处补丁改成幂等的**：`apply-wl-fixes.mjs` 加 `--json`（静音，末尾一行 `###{wl,core,pond,changed}`），插件加载 8 秒后自动跑一次并把结果存 `data/wlfix.json`，页面顶栏显示「WL 补丁：core ✓ · 鱼塘 ✓」，`core`/`pond` 任何一处对不上就在红条里提示；每 30 分钟复查一次——鱼塘 `main.js` 是构建产物，插件更新冲掉后会被自动补回来。
- `setup.mjs` 装插件改成**整目录复制**（index.ts、plugin.yaml、README.md、intl/、tools/ …，跳过 `data`/`.git`/`node_modules`）。以前只拷三个文件，0.1.11 起的 `intl/wb-proxy.mjs` 会被漏掉，装完国际版就找不到脚本。
- `tools/new-features-test.mjs`（17 项，含真打 7 天用量）与 `tools/ui-failure-test.mjs`（18 项：接口 500 / 断网 / 垃圾 JSON / 空对象 / 缺字段卡片 / 按钮失败恢复 / 全程无 JS 异常）。
- `tools/pack.mjs`：打 release 包和对比 0.3.0 的 PR 补丁包（diff -u，文件对文件）。

### 0.1.13

- 新页签「模型」：每个号列出能选哪些模型、倍率（`x0.29` = 每次调用按 0.29 倍扣积分）、徽标（限时免费 / 夜间折扣）和默认模型。
  - 国内版：清单来自上游 `GET /v2/enterprises/personal/models`（按账号返回，自带 `credits` 倍率），列出来的就是能选的。
  - 国际版：wb-proxy 只有一张静态表、没有清单接口；点「探测可用性」对每个模型发一次最小请求（max_tokens 8），200 即可选，回 `not allowed for user type [xxx]` 记为不可选，并把账号类型（订阅）记下来。
- 订阅不同、可用模型不同：可用性按**账号**分开缓存在 `data/models.json`（含账号类型 `plan`），换订阅后点一下「重新探测」就行，不会串到别的号。
- 新接口 `POST /plugins/buddy-credits/models`、`POST /plugins/buddy-credits/models-probe`；移除账号时一并清掉该号的模型记录。

### 0.1.12

- 账号页「新增账号」区分**国内版 / 国际版**：国内版建 `.waygateN`（反代 8786 起顺排），国际版建 `.wb-proxyN`（8377 起顺排，凭证是 `auth.json`）。
- 国际版不再固定只有一个号：`.wb-proxy` 是号 1，`.wb-proxy2…9` 依次往后，各有独立目录、端口、登录态、签到与移除按钮（号 1 不在页面里删）。
- 国际版卡的 `uid` 从 JWT 的 `sub` 解（凭证里没有 uid 字段，之前显示「uid ?」）。
- 修：登录成功后旧的授权链接还挂在卡片上（现在只在登录中或失败时显示）。
- 插件不再硬编码国际版单号那套常量之外的东西；`data/login.json`/`relay.json`/`history.json`/`checkin.json` 都按号 id 分开记。

### 0.1.11


- **国际版（workbuddy.ai）接进来**：收作者 0.3.0 包里那套自带的 `intl/wb-proxy.mjs`（自家 OpenAI 兼容反代，含 `/v1/responses`、token 自动 refresh、DoH 解真 IP）和 `intl/wb-intl-checkin.mjs`。插件里加 `kind: "intl"` 这一路：凭证读 `~/.wb-proxy/auth.json`，uid 从 JWT 的 `sub` 解，接口换 `www.workbuddy.ai`，端口固定 8377。不依赖 waygate。
- 页面上多一张「海外版」卡：独立登录（授权链接直接显示在卡里）、独立起停反代、独立签到。没登录也列出来，点卡上的「登录」就行。
- 修 `wb-proxy.mjs` 在 Windows 上的一个真会崩的地方：登录成功后用 `exec('open <url>')` 开浏览器，`open` 是 macOS 的命令，Windows 上直接失败且没人接，整个进程会退掉。改成 `cmd /c start`，两种都吞错。
- 国际版凭证里没有昵称字段（JWT 只有 `sub`，`get-user-resource` 里也只有 Uin），卡标题兜底显示「国际版 + uid 前 8 位」，不再顶着一个空名字。
- 修 state 的 60 秒缓存：以前会把「反代离线」一起冻住，reload 后那 60 秒一直红条报离线，其实自愈早就把反代拉起来了。现在积分数据照旧缓存，`relayOnline` 每次请求实时探端口。

### 0.1.10

- **账号页能移除号**：卡片右下多一个「移除」按钮（只出现在 `.waygate2`–`.waygate9` 这些号上，号 1 不显示）。要连点两次才动，第一次只提示「再点一次…」；点了先停该号反代，再删目录（`rm -rf ~/.waygateN`），然后从 `data/config.json`、`history.json`、`checkin.json`、`relay.json`、`login.json` 里清掉它的记录。接口 `POST /plugins/buddy-credits/account-remove`，**不带 `confirm: true` 一律不删**；号 1、主目录之外的路径、名字不合 `.waygate2–9` 的都拒绝。
- 修一处点了没反应的 bug：卡片右上角的「反代 8786 在线」按钮只写了 `data-acc-relay`，前端却把 `dataset.accRelay2` 当 action 发出去，于是拿到空 action、返回「action 只能是 start 或 stop」。现在两个属性都认。
- `tools/remove-test.mjs`：假目录走一遍 缺 confirm → 号 1 → 真删 的 11 项自测。

### 0.1.9

- 新增账号不再要求带前导点：填 `3`、`waygate3`、`.waygate3` 都认，统一建成 `.waygate3`。后端同一套规范化；号 1（`.waygate` 本身）和已存在的号会明确拒绝并说明原因。输入框改成固定前缀 `.waygate` + 只填数字，回车即提交。
- 结果提示和「更新于」分开了：新增 / 签到 / 反代的结果写在独立的提示行，不会再被列表刷新（`paintAcc`）冲掉。
- 修账号页卡片右上「反代 N 在线」点了没反应：模板写的是 `data-acc-relay`，处理函数只认 `data-acc-relay2`。
- 签到改成按号存：`data/checkin.json` 变成 `{ at, byId: { wb1: {...} } }`，老格式能直接读。顶部「签到（全部号）」逐号跑 `wb checkin` 并逐个报结果；每张卡也有自己的「签到」和「今日已签 · 连续 N 天」。`POST /checkin` 带 `id` 只签那一个号；`wb status / checkin` 通过 `WAYGATE_HOME` 指向对应目录。
- 顶部工具条分组（刷新 / 签到 · 启动 / 停止反代 · 今日签到 pill · 提醒线 · 更新于）；账号页顶部拆成「一行控件 + 一行提示」。

### 0.1.8

- 反代不再弹控制台窗口：根因是 `detached: true`（Windows 会给它单开一个控制台），改成直接 `node` 跑 waygate 入口、`windowsHide` + 不 detached。
- wb 的输出改走 `data/logs/relay-<端口>.log` 的**文件句柄**（不是管道）——管道在父进程退出时会断，wb 再写日志就 EPIPE；文件句柄不依赖父进程。账号页可看「反代日志」「登录日志」。
- 新增账号页（插件页里的第二个页签，不另开导航项）：按号列目录/端口/反代/凭证/登录态，支持新增目录（`.waygateN`）、改标签、每号登录/重新登录、起停反代、看日志。
- `POST /plugins/buddy-credits/accounts`、`/account-add`、`/account-label`、`/login`、`/log`。
- 登录：插件起 `wb login`，从日志里捞授权链接给页面点；成功后凭证由 wb 自己写回该号目录，页面轮询到就变绿。登录进程记录在 `data/login.json`，插件重载后标「上次登录被中断」。
- 号列表改为以磁盘目录为准（`.waygate`、`.waygate2`…），`data/config.json` 只存标签；编号仍是 `wb<N>`，历史采样不断。

### 0.1.7

- 「停止反代」和卡片上的「反代 N 在线」都改成**两次点击**：第一次只变成「再点一次确认」（4 秒不点自动退回），第二次才真停。
- 起停互斥：任一动作进行中，顶部「启动反代 / 停止反代」和所有卡片按钮一律禁用，做完再放开——同一时刻只有一个起停请求在飞。
- 新增 `tools/ui-relay-test.mjs`：无头 Chrome 真点按钮，逐条核确认态、超时退回、互斥禁用、真停真起，最后走 state 接口核对。

### 0.1.6

- 页面加「启动反代 / 停止反代」：管所有号，按号序 8786、8787 顺排。
- 卡片右上「反代 N 在线」变成按钮，点一下停、离线点一下起；反代不在跑时顶部冒红条。
- 停之前先看端口是谁在听、再读进程命令行，只有带 `waygate` 的才结束；端口被别人占着就报错不动。起完最多等十秒看端口通没通；多号同时点返回 429。

### 0.1.5

- 顶部汇总条：合计分、号数、包数、今日/近 7 天消耗、7 天内到期合计。
- 积分包改网格排列，每包一条占比条 + 「剩 N 天」，7 天内到期的描黄边；包名去掉重复的「Buddy AI」前缀。
- 整页收成 1240 宽居中；新增 `tools/ui-shot.mjs`（无头 Chrome 整页截图）。
- 提醒线、昵称、走势、签到沿用 0.1.4。

### 0.1.4

- 插件名从「Buddy 积分」改成「WorkBuddy」，页面里不再重复写一遍名字。
- 页面加昵称、近 24 小时走势、提醒线红条、签到按钮和今日签到状态。
- 新增 `POST /plugins/buddy-credits/settings`、`POST /plugins/buddy-credits/checkin` 和只读工具 `workbuddy_credits`。
- 采样落在 `data/history.json`（保留 7 天）；签到状态缓存在 `data/checkin.json`（5 分钟）。

### 0.1.3

- 接口改 POST（跟宿主 `ctx.web.api` 注册的 method 一致），页面请求带 body；原来的 GET 会 404。
- 收进 `apply-wl-fixes.mjs`（修好定位，加 `--dry-run` / `--only`）。
- 保留编号与积分口径两处修复，不收作者 0.1.0(2) 里退步的 `startsWith(".waygate")` + `found.length + 1`。

### 0.1.2

- 接收作者的 `setup.mjs` / `安装.bat` / `反代开关` / `checkin` 四个脚本，并修掉它们的坑：
  - `setup.mjs`：WL 目录不再写死 `E:\`/`D:\`，按 `--wl-dir` → 环境变量 → 脚本位置 → 常见盘符依次找；账号表**合并写**，不覆盖手改的条目；密钥先找 `wb/key` 再扫 `wb` 目录里的 `sk-wb-…`；端口占用会跳过；插件目录是 junction 时用 realpath 判断、不重复复制。
  - `反代开关.ps1`：不再 `taskkill /F` 见谁杀谁——只有命令行里带 `waygate` 的进程才结束，别人的端口只报告并跳过。
  - `checkin.bat`：中文路径和 `.waygate.bak` 的处理挪进 PowerShell（`checkin.ps1`），只认 `.waygate` 与 `.waygate<数字>`。
- 三个 bug 沿用 0.1.1 的修法：体验包口径（先取 `CycleCapacityRemainPrecise` 再判 0）、号编号、已有 provider 更新 api_key。
