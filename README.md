# Search

Search 是 [Office Commun](https://officecommun.com) 为 Mac 设计的一款浏览器。体积小，打开快，把窗口里的空间留给网页。

![Search 的标签页排列在窗口左侧，网页占据其余空间](.github/screenshot.png)

**[下载上游 macOS 版](https://searchbrowser.app)** · macOS 14 或更高版本 · 免费 · 下载约 10–11 MB

也可以通过 [Homebrew](https://brew.sh) 安装上游版：`brew install --cask search-browser`。通过旧包名 `driceroland/tap/search` 安装的用户可继续使用自动更新。

本仓库维护 Search 的简体中文界面。要使用本仓库的译文，请参阅[源码构建](#源码构建)。

<a id="what-it-is"></a>

## 认识 Search

窗口里是一排标签页和当前网页。标签页可以排在左侧，也可以移到顶部。输入网址就能访问，输入关键词就能搜索。没有额外的工具栏、起始页或推荐侧栏，也无需登录浏览器账号。

Search 使用 **WebKit**，也就是 Safari 使用的引擎。每台 Mac 都已内置 WebKit，应用在 Apple 芯片机型上约占 19 MB，在 Intel 机型上约占 21 MB，无需另外下载、更新或在内存中保留一份 Chromium。

Office Commun 是一家设计工作室。团队每天都在浏览器里工作，开发 Search 的初衷，就是做一件能随手打开、安静完成手头工作的工具。

<a id="what-it-does"></a>

## 浏览功能

- **地址与搜索共用一个输入框。** 输入网址直接访问，输入关键词即可搜索。网址补全来自本地历史记录。如需边输入边查看搜索建议，可在设置中打开“来自搜索引擎的建议”。
- **标签页。** 把一天里经常用到的页面固定起来，它们会缩成一个字母或网站图标。重启后立即恢复上次的标签页，点开时才加载网页。按 `⌘K` 可以按名称查找已打开的标签页。
- **让重要网站保持运行。** 在“设置 › 标签页”中打开“保持选中的网站处于开启状态”，再到网站信息卡中选择“让这个网站保持活跃状态”。这样即使内存紧张，标签页也会继续运行，内存占用会相应增加。无痕标签页中的选择仅对该标签页生效，仍可随时手动关闭。
- **并排浏览。** 将标签页拖到网页上或按 `⌥⌘N` 即可分屏。通过“标签页 › 将页面加入分屏”可并排显示最多四页。拖动分隔线调整大小，轮廓线标明接收键盘操作的页面。
- **阅读模式。** 按 `⇧⌘R` 只看文章正文。
- **隐藏页面元素。** 按 `⇧⌘H`，再点选 Cookie 横幅、订阅弹窗或相关推荐栏。下次访问该网站时，这些元素会在页面显示前就被隐藏。
- **广告拦截。** 默认在网络层拦截第三方跟踪器和广告请求，页面无需加载这些内容。遇到网站显示异常时，可以只为该网站关闭拦截。
- **画中画。** 按 `⇧⌘P` 将视频移到悬浮小窗，切换到其他应用也能继续观看。
- **密码与通行密钥。** 登录成功后，Search 才会询问是否保存密码。点进登录框时，它会像 Safari 一样列出已保存的账号和此网站可用的 Mac 通行密钥，由你选择填写。默认使用 macOS 钥匙串保存密码。连接 Apple“密码”后，也可以选择将新账号保存到“密码”中。可在本机从 Chrome、Arc、Dia、Brave 或 Edge 一键导入。习惯用 Apple 的“密码”应用，也可以在“设置 › 密码”中启用它，直接在输入框下方选择账号或验证码。
- **浅色与深色外观。** 可以手动选择，也可以跟随 Mac。浏览器窗口和网页随设置切换。
- **空白标签页背景。** 在“设置 › 主题”中选择风景插画、贴纸、纯色、渐变或自己的图片，支持浅色与深色外观。默认关闭。背景只绘制一次，浏览网页时无需反复绘制。
- **书签、历史记录和下载。** 三者各有独立面板，都支持搜索。选择“书签 › 显示书签”查看书签，按 `⌘Y` 查看历史记录，按 `⇧⌘J` 查看下载。
- **Chrome 扩展。** 在“设置 › 扩展”中粘贴 Chrome 应用商店链接，或在 Search 中打开扩展详情页并点“添加”。扩展通过 Safari 同样使用的 WebKit 扩展引擎运行。书签、历史记录、下载、侧面板、离屏文档、字体、通知、语音和 OAuth 登录等 WebKit 缺少的接口，由 Search 补充实现。从拼图按钮管理扩展，也可以固定常用项。开发者可以从文件夹加载未打包的扩展，修改后点“重新加载”。此功能需要 macOS 15.4 或更高版本。
- **自动更新。** 上游发行版启动时检查更新，运行期间约每小时检查一次，下载后验证 Office Commun 的签名，到下次启动时再切换版本，不会打断当前浏览。

<a id="what-it-doesnt-do"></a>

## 默认行为与数据边界

- 广告拦截、隐藏网页元素、阅读模式、画中画和密码管理均已内置，可按需另装扩展。
- Search 无需账号，Office Commun 也不提供存储浏览数据的云服务。历史记录和密码保存在 Mac 上。可选的 iCloud 同步使用你自己的 iCloud，对打开的标签页、固定项、空间、书签和部分设置进行端到端加密。全新安装时可在欢迎页调整开关，默认在完成引导后启用。已有安装须手动开启。
- Search 不收集遥测和分析数据，也不上传崩溃报告。常规联网包括加载你访问的网页及网站图标、定期检查更新，以及已开启的 iCloud 同步和接力。主动订阅邮件或申请测试版时发送的内容见下表。
- 日常浏览围绕一个窗口展开，打开新页面时使用标签页。

<a id="privacy-concretely"></a>

## 隐私与数据存放位置

| 数据 | 存放位置或发送方式 | 谁可以访问 |
|---|---|---|
| 密码 | macOS 登录钥匙串中标记为 `Search` 的标准钥匙串项目 | Office Commun 签名的 Search 可读取其保存的密码。其他应用尝试读取时，系统会请求授权。 |
| 历史记录、书签、打开的标签页、已隐藏的网页元素 | 本机 `~/Library/Application Support/Search/` 内的小型 JSON 文件 | 当前用户。 |
| Cookie 和网站数据 | WebKit 为 Search 分配的网站数据存储区 | 设置这些数据的网站，遵循浏览器的访问规则。 |
| 扩展 | 解包到 `~/Library/Application Support/Search/Extensions/`，扩展数据保存在 WebKit 的扩展存储区。启用“按个人资料分开管理扩展”后，其他个人资料使用独立存储区和 `ProfileExtensions/` 下的专用文件夹 | 各扩展限于你在安装时同意的权限。 |
| 搜索建议 | 默认关闭。开启后，Search 会向搜索引擎发送正在输入的搜索词，无痕标签页除外。它会过滤疑似网址、文件路径、电子邮箱地址和密钥的内容。详见 [EngineSuggest.swift](Sources/Search/EngineSuggest.swift)。 | 搜索引擎的建议服务。 |
| 邮件订阅与 iPhone 测试版申请 | 仅当你在更新卡片、欢迎页或“设置 › 关于”输入邮箱并提交时，才向 searchbrowser.app 发送一次 HTTPS POST。内容包括邮箱、提交入口（`app-whats-new`、`app-welcome` 或 `app-settings`）、所用 Mac 下载版本，以及勾选的测试版意向。本机只保存两个表示选择状态的标记，不保存邮箱。实现见 `OptIn.swift`。 | Office Commun 使用 Resend 发送邮件。每封邮件都有退订链接，也可以联系 hello@searchbrowser.app 删除地址。 |
| iCloud 同步 | 在“设置 › 通用”中控制。启用后，打开的标签页、固定项、空间、书签、搜索引擎（含搜索建议地址）和外观设置会加密后存入你私人 iCloud 数据库中 Search 专用的区域。无痕标签页、历史记录、密码、Cookie 和登录状态均不参与同步。详见 `SYNC.md` 和 `ICloudSync.swift`。 | 登录同一 Apple 账户的个人设备可解密。Office Commun 不运行同步服务器。 |
| 接力（Handoff） | 在“设置 › 通用”中控制。全新安装默认在完成欢迎引导后启用，已有安装须手动开启。Search 会把当前网页的网址和标题交给 macOS，供 iPhone、iPad 和其他 Mac 接续浏览。无痕标签页不参与接力。见 `Handoff.swift`。 | 通过 Apple 接力，仅供登录同一 Apple 账户的设备使用。 |
| 其他数据 | 没有额外的服务器存储。 | — |

用 `⇧⌘N` 打开的**无痕标签页**使用独立的 Cookie 存储，关闭后不会留下本次浏览记录。

在“系统设置 → 隐私与安全性 → 自动化”中获准访问的应用，可通过 AppleScript 读取标签页和小窗中的页面地址、标题，以及各窗口的空间和个人资料名称。无痕标签页始终隐藏；窗口前台为无痕页时，空间和个人资料名称也会隐藏。

<a id="keyboard"></a>

## 键盘快捷键

以下是默认快捷键。可在“设置 › 键盘与鼠标 › 快捷键”中修改菜单快捷键。

| 快捷键 | 操作 | 快捷键 | 操作 |
|---|---|---|---|
| `⌘N` / `⇧⌘W` | 新建 / 关闭窗口 | `⇧⌘N` | 新建无痕标签页 |
| `⌘L` | 定位到地址栏 | `⌘K` | 切换标签页 |
| `⌘T` | 新建标签页 | `⌘W` / `⇧⌘T` | 关闭 / 重新打开标签页 |
| `⌘[` / `⌘]` | 后退 / 前进 | `⇧⌘[` / `⇧⌘]` | 上一个 / 下一个标签页 |
| `⌘1`–`⌘9` | 跳转到对应标签页 | `⇧⌘S` | 在左侧和顶部标签栏之间切换 |
| `⌘S` | 收起侧栏 | `⇧⌘B` | 将此页加入书签 |
| `⇧⌘R` | 阅读模式 | `⇧⌘P` | 视频画中画 |
| `⇧⌘H` | 隐藏页面元素 | `⇧⌘U` | 查看本站已隐藏的元素 |
| `⌘F` | 页内查找 | `⌘D` | 创建标签页副本 |
| `⇧⌘C` | 复制网址 | `⇧⌘V` | 粘贴并前往 |
| `⌘Y` | 历史记录 | `⇧⌘J` | 下载 |
| `⌘,` | 设置 | `⌥⌘L` | 密码 |

启用相应功能后，可在“设置 › 快捷键”中修改空间切换键（默认为 Control + 1–9），以及预览链接时按住的修饰键。

`⌘R` 重新载入当前页面。`⌥⌘R` 会向原站重新验证缓存内容，与 Safari 从源站重新载入页面的行为一致。右键点按重新载入按钮也能找到此操作。

`⌃Tab` 和 `⌃⇧Tab` 在标签页切换器中向前或向后切换。`Tab` 留给网页，可用于移动表单焦点。`Esc` 收起当前打开的面板或浮层。

开启分屏后，按 `⌥⌘N` 将当前页面分屏，按 `⌃⌘←` / `⌃⌘→` 左右切换焦点。`⌘W` 关闭焦点所在的标签页。要保留所有页面并退出分屏，再按一次 `⌥⌘N` 或选择“标签页 › 将分屏拆为独立标签页”。

<a id="for-developers"></a>

## 开发者指南

<a id="why-the-source-is-here"></a>

### 为什么公开源码

浏览器经手密码和历史记录，读者可以在源码里查看 Search 如何处理这些数据，也可以自行构建、修复问题。上游 README 记载的代码规模约为 169,000 行 Swift，按功能分文件组织，依赖均由 Apple 随 macOS 提供。

<a id="building-it"></a>

### 源码构建

需要 macOS 14 或更高版本，以及 Xcode 16 / Swift 6 工具链。在仓库根目录执行：

- `swift build --product Search` 编译浏览器，`swift run Search` 编译并启动浏览器。
- `./build.sh` 在 `build/` 中生成可双击启动的 `Search.app`，本机可使用临时签名运行。
- `SEARCH_DEV=1 ./build.sh` 构建带黄色图标的开发版。应用名取自分支，例如 `claude/split-view-4a6927` 对应 `Search-split-view`，也可用 `SEARCH_FEATURE=name` 指定。开发版与已安装的 Search 共用设置和应用标识符，因此两者同时运行时，来自其他应用的链接可能在任一版本中打开。

自行构建的应用没有 Office Commun 的 Developer ID 签名及 Apple 公证。首次启动可能需要右键点按后选择“打开”，或前往“系统设置 › 隐私与安全性”允许运行。钥匙串会按签名区分应用，因此自建版与上游签名版分别保存密码。

`./build.sh release dmg` 还会生成 `Search.dmg` 和 `Search.zip`。`./build.sh release ship` 会进一步提交 Apple 公证，并将公证凭据附加到发行包。这一步需要 Developer ID 证书和 Apple 凭据，供上游正式发布时使用。

<a id="how-its-put-together"></a>

### 代码结构

- **界面和网页。** 界面主要用 SwiftUI 绘制。标题栏、从标签栏空白区域拖动窗口等操作由 AppKit 实现，网页使用 `WKWebView`。
- **标签页。** 每页对应一个 `Tab`，切换到它时才创建网页视图。因此，即使上次留有二十个标签页，启动时也无需立即创建二十个进程。WebKit 可以让多个网页共用同一个内容进程。关闭标签页时会释放相应资源。
- **拦截与隐藏。** 广告规则在启动时编译为 `WKContentRuleList`，由 WebKit 的网络层在请求发出前执行，省去逐页运行拦截脚本的开销。要隐藏的元素按站点保存为选择器列表，在文档开始加载时作为样式表注入，因此不会先显示再消失。
- **外观。** `Design.swift` 为每种颜色定义浅色和深色值，由窗口外观决定使用哪个值，其他代码无需判断当前模式。
- **扩展。** macOS 15.4 及以上版本使用 `WKWebExtension`。`Crx.swift` 从 Chrome 应用商店的公开更新地址获取扩展，解包前按扩展 ID 验证 CRX3 签名。`Extensions.swift` 处理标签页、窗口、权限和弹窗。`ExtensionShims.swift` 在安装时向扩展的工作线程、页面和内容脚本注入兼容代码，将 `userScripts`、`privacy`、`browsingData`、`sessions`、旧版 FileSystem API 等接口交给 Search 原生实现。它也处理 WebKit 与 Chrome 的行为差异，包括页面未回复消息、工作线程启动后才注册的监听器、WebKit 丢失工作线程引用，以及缺少的成员和常量。扩展页面沿用 `chrome-extension://<id>/` 地址，方便网站和服务识别。可用 `./bench ext-*` 在终端测试扩展。`ExtensionNative.swift` 实现 Chrome 原生消息协议，与注册在 Chrome 的 `NativeMessagingHosts` 目录中的宿主程序通信。
- **源码导航。** `Sources/Search/` 按职责拆分。`Vault.swift` 管理钥匙串，`Shield.swift` 拦截广告，`Curtain.swift` 隐藏网页元素，`Session.swift` 恢复上次会话，`Updater.swift` 处理更新，`Bench.swift` 提供测试套接字。

<a id="testing-it-without-closing-it"></a>

### 在浏览器运行时测试

在“设置 › 关于 › 开发者”中允许脚本控制 Search，然后点按“复制令牌”。在终端提示输入时粘贴令牌。重启 Search 或重新启用该选项后需要新的令牌。测试模式（`./bench --test` 或 `./bench --world NAME`）使用独立套接字，无需令牌。下面的命令只关闭刚创建的标签页。

```sh
read -rs SEARCH_BENCH_TOKEN
export SEARCH_BENCH_TOKEN
tab_id=$(./bench open https://example.com)
./bench wait "$tab_id"             # 等待页面加载完成
./bench text "$tab_id"             # 读取网页文本
./bench shot "$tab_id" out.png     # 保存页面截图
./bench click "$tab_id" a          # 点击页面中的链接
./bench close "$tab_id"            # 保留其他标签页
```

测试标签页不会抢占焦点，也不进入会话或历史记录，由脚本关闭。因此可以在日常使用 Search 的同时运行测试。

编码智能体可以通过 `./bench-mcp` 控制独立的 Search 测试实例。这个 MCP 服务与 `./bench` 共用套接字协议。先在仓库根目录运行 `./build.sh`，再选用对应客户端的注册命令：

```sh
claude mcp add search-bench -- "$PWD/bench-mcp"
codex mcp add search-bench -- "$PWD/bench-mcp"
agy mcp add --type stdio search-bench "$PWD/bench-mcp"
```

每次会话都会在隔离的测试环境中隐藏启动当前仓库的 `build/Search.app`，结束后清理测试数据。工具可以按角色和名称读取页面元素，也可以先读章节大纲，再逐节展开，还支持发送鼠标事件、输入并核对字段值，以及等待指定条件满足。遇到已失效的元素引用或被遮挡的按钮会明确报错。运行 `python3 Tests/bench_mcp.py` 可执行端到端检查。

要让智能体使用日常打开的 Search，可在“设置 › 关于 › 开发者”中启用智能体访问，然后注册 `./search-mcp`：

```sh
claude mcp add search -- "$PWD/search-mcp"
```

每次连接时，Search 都会在窗口内询问是否允许。连接期间会显示“停止”按钮，智能体只能操作自己创建的标签页。具体规则见 `Sources/Search/AgentControl.swift`，可用 `python3 Tests/agent_control.py` 在隐藏的测试实例中验证。

如果新建或唤醒的标签页有时会空白几秒，请[检查自动发现代理时是否有延迟](CONTRIBUTING.md#a-tab-sometimes-stays-blank-for-several-seconds)。

构建后运行 `python3 Tests/split_view.py`，可通过应用本身的数据模型测试分屏。测试使用独立的设置和文件，全程不创建窗口，完成后清理数据。拖到网页边缘的效果、指针下的分隔线和动画等仍需在候选发行版上手动检查。

<a id="contributing"></a>

### 参与贡献

欢迎报告问题、提交拉取请求。请保持改动小而集中，沿用现有依赖，避免引入向外部回传数据的行为。评审方式见[贡献指南](CONTRIBUTING.md)。如发现安全问题，请按[安全报告指南](SECURITY.md)私下反馈。

<a id="license"></a>

### 许可证

源码采用 [MIT 许可证](LICENSE)。“Search”名称及应用图标归 Office Commun 所有。以自己的名义分发衍生版本前，请先更改应用名称。

### macOS 自建更新源

客户端从 `https://io.orevx.com/update/Browser/Search/current/appcast.json.zip` 获取签名清单，Intel 使用 `/update/Browser/Search/current/intel/appcast.json.zip`。清单由与客户端相同团队的 Developer ID Application 证书签名，标识符为 `browser.search.orevx.appcast`。

正式包经 `./build.sh release ship` 签名、公证后，运行 `./publish.sh /path/to/staging/Search` 可生成站点目录。Intel 构建和发布时均设置 `SEARCH_ARCH=x86_64`。暂存文件位于 `Search/<版本>/`，Intel 文件位于同一版本的 `intel/`。内网发布器在 NAS 核验文件后更新 `Search/current/` 和 `Search/manifest.json`。
