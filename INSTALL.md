# 安装和配置（给分享包）

作者：艾汐　协助者：勘

## 0. 一键脚本（推荐）

包里这几个脚本就是干这事的：

| 文件 | 用途 |
| --- | --- |
| `安装.bat` | 装 waygate-workbuddy（没装的话）→ 没登录就 `wb login` → 调 `setup.mjs` 装插件、写账号表、接模型 |
| `setup.mjs` | 真正的安装脚本，可单独跑，参数见下 |
| `反代开关.bat` / `反代开关.ps1` | 按凭证起停反代（端口从 8786 顺排），起完顺手跑一次签到 |
| `反代开关.vbs` | 同上，全程无黑窗；登录过国际版时也管 8377 的起停和签到 |
| `intl\国际版.bat` / `intl\国际版签到.bat` | 国际版单独起反代（端口 8377）/ 单独签到 |
| `checkin.bat` / `checkin.ps1` | 只跑每日签到 |
| `add-wl-provider.mjs` | 只把反代接进 WL 模型配置 |

要求：Node ≥ 20。WL 目录自动找（`--wl-dir` 可指定）。

```bat
安装.bat
:: 或者手动
node setup.mjs --wl-dir D:\WhaleLife\whalelife --qwen --test
```

`setup.mjs` 参数：

- `--wl-dir <路径>`：WL 根目录（含 `core` 和 `plugins`）。不给就按 `WHALELIFE_DIR` → 脚本位置往上两级 → 常见盘符下的 `WhaleLife\whalelife`、`whalelife-main` 依次试。
- `--no-provider`：只装积分面板，不接模型。
- `--qwen`：额外加 `qwen4-max`（看图用）。
- `--bind`：把 WL 的对话用途绑到第一个 WorkBuddy 模型。**默认不改绑定**。
- `--test`：存完让 WL 跑一次模型测试。

它会做三件事：把 `index.ts`/`plugin.yaml`/`README.md` 复制进 `<WL>\plugins\buddy-credits`（发现目标就是脚本所在目录时跳过复制）、给面板写 `data/config.json` 账号表（**合并写**，已有的条目不动）、把每个已登录的号接成 `http://127.0.0.1:8786/v1`、`8787`… 的 provider。

## 1. 装反代（不在这个包里）

这个插件只负责在 WhaleLife 里显示积分，不负责代理模型请求。模型反代用开源的 waygate-workbuddy：

```bash
npm i -g waygate-workbuddy
wb login
wb
```

- `wb login` 会打印一个浏览器授权链接，用要挂的 WorkBuddy 账号点完授权即可，凭证会落在 `~/.waygate/wb/credential.json`。
- `wb` 默认监听 `http://127.0.0.1:8786/v1`（OpenAI 兼容），启动时打印一个 `sk-wb-…` 的密钥。
- 想挂第二个号：用另一个目录登录再起第二个端口：
  ```bat
  set WAYGATE_HOME=%USERPROFILE%\.waygate2
  wb login
  wb --port 8787
  ```

## 2. 接进 WL 当模型

`add-wl-provider.mjs` 可以直接帮你写进 WL 模型配置（不带 `--apply` 只打印要改什么）：

```bash
node add-wl-provider.mjs --key sk-wb-你的密钥 --apply --test
# 第二个号的端口 8787、额外加 qwen4-max 看图模型：
node add-wl-provider.mjs --key sk-wb-第二个密钥 --port 8787 --label "WorkBuddy 本地反代 2" --qwen --apply --test
```

- 默认连 `http://127.0.0.1:9270`，WL 设了密码就加 `--pw 你的密码`。
- 已有同 `base_url` 的 provider 时**会更新它的 api_key**（wb 重启换了新密钥就靠这个），不再假装跳过；新 provider 的 id 撞车会自动加后缀。
- 加 `--bind` 才会把 WL 的对话模型绑到这个新模型（默认不改绑定）。

也可以手动在 WL 控制台 → 模型配置里加一个提供商：协议 `openai-compatible`，Base URL `http://127.0.0.1:8786/v1`，API Key 填 `wb` 启动时打印的 `sk-wb-…`；再加一个模型填 `deepseek-v4.1-flash`（`wb models` 能看全部）。

**思考等级**：WL 模型配置里每个模型都有「思考等级」下拉，改完保存就生效，不用改源码包。实测默认：国内 `deepseek-v4.1-flash` 默认不思考，选了等级才会思考；国内 `qwen4-max` / `hy4flash-free` / `hy4std` 和国际版 `hy4.1-flash` / `kimi-k3.2-flash` / `hy4-flash` 默认就思考。

> 长期用把 `wb` 做成开机自启，凭证会自动续期；关掉 `wb` 进程不影响账号本身。

## 3. 装这个积分面板插件

先跑 `node setup.mjs --wl-dir <你的 WL 目录>`（或双击 `安装.bat`），它会把这整个目录装到 `<WL>\plugins\buddy-credits\`；也可以手动把本目录里的文件放进 `<WL>\plugins\buddy-credits\`。重启 WhaleLife，左侧导航出现「WorkBuddy」。

插件自动认 `~/.waygate/wb/credential.json`、`~/.waygate<数字>/wb/credential.json`（`.waygate.bak` 这类备份目录不算号）。凭证放别处就在 `buddy-credits/data/config.json` 里写：

```json
{
  "accounts": [
    { "id": "wb1", "label": "号 1", "credentialPath": "C:\\Users\\你的用户名\\.waygate\\wb\\credential.json" },
    { "id": "wb2", "label": "号 2", "credentialPath": "C:\\Users\\你的用户名\\.waygate2\\wb\\credential.json" }
  ]
}
```

## 4. 反代开关与签到

```bat
反代开关.bat            :: 起（已在跑就停）
反代开关.bat -Stop      :: 强制停
反代开关.bat -NoCheckin :: 起，但不跑签到
checkin.bat             :: 只签到
```

端口从 8786 起顺排；**被别的程序占着的端口会跳过并打印 PID 和进程名，不会误杀**；只有确认命令行里带 `waygate` 的进程才会被结束。

## 5. 其他平台（千问办公 / Qoder / MiniMax）要另外装的东西

这三家不是这个积分面板自带的，面板只读它们在本机的登录态；要用得先装下面这些：

- **千问办公**：需要 [magpie](https://github.com/yetone/magpie) 和社区插件 [magpie-plugin-qwenwork](https://github.com/harwinvoid/magpie-plugin-qwenwork)。本机 magpie 装在 `G:\麻雀\magpie`，插件在 `G:\麻雀\plugins\qwenwork`。装插件：`magpie plugin add G:\麻雀\plugins\qwenwork`，再 `magpie plugin login qwenwork` 走设备码授权；登录态写在 `~/.config/magpie/plugin-auth.json` 的 `qwenwork` 里。用千问模型时 **magpie 和 qwenwork 插件都要开着**（网关 `http://127.0.0.1:3425/v1`），关掉后登录态没人续、额度读不到、模型也调不了。
- **Qoder（Qoder CN）**：`npm i -g waygate-qoder`，然后 `qoc login` 设备授权登录，凭证在 `~/.waygate/qoc/credential.json`。
- **MiniMax（MiniMax Code）**：`npm i -g waygate-mmcode`，然后 `mmcode login` 设备授权登录，凭证在 `~/.waygate/mmcode/credential.json`。MiniMax 同一账号同时只有一个有效会话，给它用专用账号，别再拿这个号登官方客户端。

面板里的三家账号卡有「重新登录」按钮，点了会跑上面这些命令并把授权链接显示在卡片里。签到在积分页顶部「签到（全部）」按钮，跟定时签到一起走。

## 6. 说明

- 积分接口走 WorkBuddy 网页登录态，不是官方公开 API，官方升级后可能失效；失效时页面上会显示错误。
- 凭证只在本机被读取，积分查询请求直接发给腾讯官方接口，不经过第三方。
- 请只用自己的账号和本机部署。
