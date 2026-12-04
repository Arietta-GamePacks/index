# Arietta 游戏包开发指南

> 面向想给 Arietta 接入一个新游戏的人。目标：**加一个新游戏，宿主一行代码都不用改。**
> 如果你发现必须改宿主才能表达某个功能，先提 issue —— 那说明协议缺一个通用能力，不该在包里 hack。
> 协议版本：`1`（`provider.protocol` / `settingsProvider.protocol`，宿主当前不校验取值，声明即可）。
> 现成全能力参考包：<https://github.com/Arietta-GamePacks/Arknights-Endfield>

---

## 1. 红线

**Arietta 宿主不认识任何具体游戏。** 宿主里没有游戏名、端点、账号体系、保底规则、字段映射；这些全部活在包目录里。

所以：

- 宿主负责画通用页面骨架、渲染 JSON 模型、启动进程、管签名与安装；
- 包负责描述清单、提供数据、写自己的逻辑和资源；
- 页面长什么样由宿主决定，页面显示什么由包决定。

浏览器和网页的关系，就是宿主和游戏包的关系。

---

## 2. 五分钟最小包

1. 在 Arietta 数据目录建：`games/<id>/`
2. 放一个正方形 `icon.png`（建议 ≥256×256）
3. 写 `game.json`：

```jsonc
{
  "id": "mygame",
  "names": { "zh-Hans": "我的游戏", "en": "My Game" },
  "exeNames": ["MyGame.exe"],
  "markerDirs": ["MyGame"],
  "launch": { "exe": "MyGame.exe" }
}
```

4. 重启 Arietta：切换器出现卡片 → 扫盘或手动选 exe → 能启动。

规则：

- `game.json` 允许 `//` 注释和尾逗号；
- `id` 只能含小写字母、数字、连字符；
- 清单非法的包会被**静默跳过**（不进切换器、没有报错 UI），不显示就先查 `id` 和 JSON 语法；
- `icon.png` 缺失不致命，回落首字母占位。

之后每加一个能力 = 一行声明 + 一份包内文件，全程不动宿主。

---

## 3. 包目录

```
<id>/
  game.json              必需。清单
  icon.png               建议。缺失回落首字母占位
  signature.json         可选。作者签名（第 8 节）
  assets/ icons/ web/ …  可选。资源目录，名字随你
```

规则：**清单只描述，逻辑放代码，资源放目录**。宿主不会猜读包里的其它 JSON。

---

## 4. game.json 字段

### 4.1 顶层

| 字段 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| `id` | string | ✅ | 小写字母/数字/连字符。目录名、配置键、缺语言时的兜底标题都用它 |
| `names` | object | — | 界面语言 tag → 标题；没有默认语言，当前语言不在表里就显示 `id` |
| `vendor` / `version` | string | — | 发行商 / 包版本（不是游戏版本），仅展示 |
| `order` | int | — | 切换器排序，默认 100 |
| `icon` | string | — | 包内相对路径 |
| `serverCode` | string | — | 单服包区域展示码；声明 `servers` 后由各变体的 `code` 覆盖 |
| `exeNames` | string[] | — | 进程名，「游戏是否在运行」靠它 |
| `markerDirs` | string[] | — | 扫盘匹配的目录名（深度 ≤4） |
| `registryKeys` | string[] | — | 可选，安装路径来源 |
| `launch` / `capabilities` / `servers` / `assets` / `strings` / `sync` / `ui` / `provider` / `settings` / `settingsProvider` | object | — | 各小节说明 |

语言 tag：`zh-Hans` `zh-Hant` `en` `ja` `ko` `fr` `de` `es` `th` `pt-BR`。

### 4.2 launch

| 字段 | 说明 |
| --- | --- |
| `exe` | 相对安装目录的 exe 名；扫盘时当进程名兜底，**不是启动路径** |
| `exePath` | 绝对路径（机器相关，最后兜底） |
| `args` | 启动参数，整串透传 |
| `requireAdmin` | 默认 `true` |
| `decoyParent` | 进阶启动方式，见第 7 节 |

exe 解析顺序：**用户配置（自动扫盘/手动选，配置键 `PackExePath_<id>`）→ `launch.exePath` → 无**。

### 4.3 servers（多服变体）

一份清单展开成多个可切换条目：切换器合成一张卡，各变体独立 exe 路径与选中状态。

| 变体字段 | 用途 |
| --- | --- |
| `code` | 徽章码；传给 provider 的 `server` 参数就是这个值 |
| `id` | 配置键 slug；第一个/主变体保留 manifest 原 id，其余为 `<id>-<slug>` |
| `names` / `serverIcon` | 展示名 / 角标 |
| `markerDirs` / `exeNames` / `registryKeys` | 按变体覆盖 |
| `launch` | 仅 `exe` / `args` 可覆盖 |
| `provider` / `strings` | 整体继承或覆盖 |

### 4.4 capabilities

| 键 | 默认 | 宿主行为 |
| --- | --- | --- |
| `launch` | `true` | 主启动按钮恒有 |
| `gacha` | `false` | 出「抽卡」导航，走 `gacha-model` |
| `settings` | `false` | 声明 `settings` 或 `settingsProvider` 任一即出「游戏设置」导航 |
| `update` | `false` | 更新入口实际由索引版本比对决定 |
| `accounts` | `false` | 不声明则隐藏账号切换器 |
| `community` | `false` | 出「社区」导航，走 `community-model` |
| `communityAutoSign` | `false` | 宿主启动时静默执行 `community-action` 的 `signin` |

### 4.5 assets

| 键 | 说明 |
| --- | --- |
| `background` | 官方动态背景取不到时的渲染兜底，图片或视频 |
| `accentColor` | `#RGB` / `#RRGGBB` / `#AARRGGBB`，宿主直接给强调控件上色 |
| `logo` | 切换器卡片字标；单字符串或 `{tag: 路径}` 按语言挑；缺省回落 `icon.png` |

### 4.6 strings（宿主 UI 文案覆盖）

键优先级：`lang:<Lang键>.<tag>` → `<Lang键>.<tag>` → `lang:<Lang键>` → 裸键。空白值视为未覆盖。

```jsonc
"strings": {
  "lang:GamePackPage_OpenFolder": "打开目录",
  "lang:GamePackPage_Launch.en": "Launch"
}
```

作用域：所有走宿主翻译表的文案（导航名、空态、Toast……），含格式化模板——包值必须保留 `{0}`。切到你的包时全局生效。

### 4.7 sync（云同步搭车，可选）

```jsonc
"sync": ["gacha-*.json"]
```

声明宿主数据目录里哪些文件搭 WebDAV 云同步的车；通配只支持 `*`、平目录、忽略大小写。可再生的缓存不声明 = 只留本机。

---

## 5. 能力提供者：插件优先，进程兜底

包内逻辑有两条通道，宿主按方法优先级选择：

1. **C# UI 插件**：进程内直调，推荐。适合新包。
2. **进程 provider**：stdin 一行请求、stdout 一行响应。老包和跨语言实现仍可用。

同一个方法，插件声明接管就走插件；没接管才启动 provider 进程。

### 5.1 C# UI 插件

插件 DLL 放在 `<LocalFolder>/Plugins/<Id>.Plugin.dll`，实现 `IPackPlugin`：

| 成员 | 说明 |
| --- | --- |
| `PackId` | 必须等于包 `id`，否则跳过 |
| `ApiVersion` | 当前为 `1` |
| `Version` | 插件版本 |
| `PageTypeNames` | 接管页面：`gacha` / `community` / `settings` |

插件项目引用 `Arietta.PluginApi`、宿主 `Arietta.dll`（`Private=false`）和同版本 WindowsAppSDK。不要复制宿主 DLL 到插件目录。

**XAML 限制**：编译期 XAML 在动态加载的外部 DLL 里无法初始化。插件必须把布局 XAML 作为 `EmbeddedResource`，运行时用 `XamlReader.Load` 解析；`x:Bind` 不可用，改传统 `{Binding}` 或代码挂接。控件仍是原生 WinUI 控件。

### 5.2 进程 provider 协议 v1

一次调用一个进程，无常驻、无会话：

```
启动 command + args（工作目录 = 包目录）
  → stdin 写一行 UTF-8 JSON 请求
  → stdout 读一行 UTF-8 JSON 响应
  → 进程退出
```

请求 / 响应：

```json
{"id": 1, "method": "notice", "params": {"lang": "zh-Hans", "server": "CN"}}
{"id": 1, "ok": true,  "result": {}}
{"id": 1, "ok": false, "error": {"message": "给人看的中文提示"}}
```

- `params` 由宿主自动注入 `ui_lang`（界面语言 tag）；
- `error.message` 是唯一透传给用户的字符串：写人话，别写堆栈；异常细节写 stderr；
- 成败以 `ok` 为准，退出码只用来判断异常终止；
- Windows 上 `command` 填 `py` 不要填 `python`（Store 应用执行别名坑）。

`ok:true` 响应可带顶层 `toast`：

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `severity` | `informational` | `informational` / `success` / `warning` / `error` |
| `title` | — | 截断到 200 字符 |
| `message` | — | 截断到 1000 字符；title/message 全缺则忽略 |
| `duration` | `5000` | 毫秒，clamp 0..30000；`0` = 不自动关闭 |

### 5.3 常用方法

| method | params | result |
| --- | --- | --- |
| `notice` | `{lang, server}` | `{banners:[{url,jump_url}], groups:[{header,items:[{title,date,link}]}]}` |
| `background` | `{server}` | `{video, poster}` |
| `gacha-model` | `{data_dir, mode, lang, credential?}` | 通用抽卡模型 |
| `gacha-url` | `{}` | 本机客户端页面链接 |
| `gacha-export` / `gacha-import` | `{ugf}` / `{}` | UGF 文档导入导出 |
| `community-model` | `{credential, server}` | 社区页模型 |
| `community-action` | `{action, …}` | 登录、签到等动作 |
| `settings-model` | `{}` | 设置页行模型 |

`gacha-model` / `community-model` 都是**通用渲染模型**：宿主只认 `cards` / `blocks` / `calendar` / `bars` / `tone` / `label` / `value` 这类结构词，不认识游戏语义。

---

## 6. 设置页

两条路，二选一或都给：

**A. 静态 JSON 表**（`settings` 字段）：适合无联动、直写注册表的行。`store.type` 只支持 `registry`（仅 HKCU）；行 `type`：`enum` / `int` / `toggle` / `slider`；条件 `visibleIf` / `enabledIf`。

**B. 设置 provider / 插件**（`settingsProvider` 或插件接管 `settings-model`）：要联动、模式互换、按机器过滤、读环境就走这条路。

```jsonc
{ "store": "HKCU\\Software\\YourGame", "groups": [ { "label": "显示", "rows": [ … ] } ] }
```

行键：`key` / `label` / `control` / `value` / `exists` / `on`+`off` / `min`+`max`+`step`+`scale` / `options` / `writes` / `uiOnly` / `mirrorTo` / `visibleWhen` / `enabledWhen` / `hint` / `join`。

注册表写入全部由宿主执行：只写 HKCU，游戏运行中拒绝应用，点「应用」统一写。

---

## 7. 社区页与 WebView 面板

`capabilities.community` 打开原生社区容器，`community-model` 返回：

- `account` / `accountSwitcher` / `credential`；
- `items[]`：侧栏条目，外链或 `community-action`；
- `panels:{<id>: 块}`：块类型 `cards` / `blocks` / `calendar` / `links` / `note` / `placeholder`，或 `web:"<ui键>"` 转 WebView 面板；
- 登录走 `community-action` 子动作：`login-send-code` / `login-password` / `login-phone` / `login-qrcode-create` / `login-qrcode-poll`。

**WebView 面板**：`"ui": { "crisis": "web/crisis.html" }`。宿主把包目录映射成虚拟主机，注入 `window.Arietta`：

| 页面调用 | 行为 |
| --- | --- |
| `Arietta.call(method, params)` | 跑 provider / 插件，自动附加 `credential` + `server` |
| `Arietta.state.get(key)` / `set(key, value)` | 宿主数据目录 KV 持久化，不写包目录 |

`ui` 的值只支持包内本地文件，不支持 `https://`。

---

## 8. 进阶：需要绕过启动校验时

有些客户端检查「父进程是不是官方启动器」。`launch.decoyParent` 做法：

1. 填一个与游戏 exe **同证书签名**的 asInvoker exe（通常游戏目录里就有；路径相对游戏 exe 目录，缺省名 `PlatformProcess.exe`）；
2. 宿主校验签名者一致后，把它复制成挂起进程，**永不恢复**；
3. 用 `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` 让游戏认这个挂起进程为父；
4. 游戏退出后宿主清理替身进程并删目录。

宿主提权路径才走替身；游戏要求管理员时宿主自我提权重启一次。

---

## 9. 签名（可选，强烈建议）

签名算法：`ecdsa-p256-sha256`。

载荷 = 包内每个文件的 `相对路径\nsha256\n` 按路径排序，仅排除 `signature.json` 自己；**空占位文件 `.keep` 也算**。

```json
{ "alg": "ecdsa-p256-sha256", "author": "…", "publicKey": "<SPKI base64>", "signature": "<base64>" }
```

- 改任何文件都要重新签，否则宿主显示「未签名（本地修改）」且不显示作者名；
- 签名只证明来源与完整性，不防反编译；
- 想藏实现就把脚本编译成 exe，协议不变。

---

## 10. 发布与更新

1. **打 zip**：`game.json` 必须在 zip 根（平铺，无前缀目录），宿主解到 `games/<id>/` 即用；签名要在打包前生成好，打完别再动文件。
2. 传到自己仓库的 GitHub Release，tag `v<版本>`，zip 作资产。
3. **首次**提 PR 把条目加进索引仓库 `index.json`；之后发 Release 即发布 —— 宿主对带 `repo` 字段的条目运行时取 `releases/latest` 的第一个 `.zip` 资产和 GitHub digest，不用改索引。

`index.json` 条目（`version: 1`）：`id` / `names` / `author` / `icon` / `publicKey` / `version` / `api` / `capabilities` / `repo` / `download` / `sha256`。`repo` 存在时 `version` / `sha256` 只是 releases/latest 失败的回退。

索引地址：<https://arietta-gamepacks.github.io/index/index.json>

宿主更新链校验（失败即中止、旧包不动）：sha256（索引值或 GitHub digest）→ zip 根有 `game.json` → 签名 valid → 解包出的 `publicKey` 必须等于索引登记的 `publicKey` → 换目录。

本地测试：设置页「导入游戏包」拖 zip 即装；根没 `game.json` 直接拒；本地导入不强制签名。

---

## 11. 用户怎么获取游戏包

Arietta 设置 → 游戏包 →「获取游戏包」。宿主直接列出索引里的包，显示名称、版本、作者和本地状态：

- 未安装 →「下载」
- 已安装且有新版 →「更新」
- 已安装且最新 →「已安装」

点下载/更新后走同一条下载 → 验签 → 安装链路。索引里没有的包不会出现；想加入索引按第 10 节提 PR。

窗口底部还有「开发游戏包」链接，指向本文档。

---

## 12. 踩坑速查

- 签名 payload 覆盖包目录**每个文件**（含 `.keep`），改任何文件都要重签；
- 签名哈希对字节敏感，仓库打 zip 前钉死换行（`.gitattributes` 写 `* -text`，autocrlf 会毁签名）；
- zip 文件集必须等于签名文件集，别解压后手工补文件；
- `error.message` 写人话，stderr 是唯一日志通道；
- `command` 用 `py` 不用 `python`；
- 插件 XAML 必须嵌入资源 + `XamlReader.Load`，不能用 `x:Bind`；
- 本地导入不验签，正式分发一定要签。

---

## 13. 参考

- 全能力参考包：<https://github.com/Arietta-GamePacks/Arknights-Endfield>
- 索引仓库：<https://github.com/Arietta-GamePacks/index>
- 在线索引：<https://arietta-gamepacks.github.io/index/index.json>
