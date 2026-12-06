# LeviLauncherUnlocked

基于 [LiteLDev/LeviLauncher](https://github.com/LiteLDev/LeviLauncher) 的 **Minecraft 基岩版（Bedrock Edition）** 启动器二改版本，面向 **Windows**。

在完整保留上游功能的前提下，移除了启动器对微软商店授权的依赖，并让游戏内不再显示试用模式。

本仓库持续维护，会跟随上游更新。所有改动都在本仓库中开源可查。

---

## 目录

- [这个项目做什么](#这个项目做什么)
- [功能](#功能)
  - [上游原有功能（全部保留）](#上游原有功能全部保留)
  - [本版本新增](#本版本新增)
  - [二改改动清单](#二改改动清单)
- [下载与安装](#下载与安装)
- [使用说明](#使用说明)
- [常见问题](#常见问题)
- [从源码构建](#从源码构建)
- [协议](#协议)
- [第三方项目与致谢](#第三方项目与致谢)
- [免责声明](#免责声明)

---

## 这个项目做什么

Microsoft Store 版 Minecraft 基岩版在没有正版授权时会有两层限制：

1. **启动器安装阶段**：拉取游戏包时，微软授权服务返回 `Trial`（试用许可）或 `not_entitled`（未授权），启动器直接中断，游戏装不上。
2. **游戏运行阶段**：即使装上了，游戏进程向 Xbox / Store 服务查询授权时拿到的是试用状态，进游戏后显示「试用版」，功能受限。

本版本针对这两层分别做了处理，让你自己下载和安装的游戏能够正常进入并完整运行。

---

## 功能

### 上游原有功能（全部保留）

- 安装、管理、隔离多个 Minecraft 基岩版实例
- Release / Preview 双通道版本管理
- UWP 与 GDK 两种包类型支持
- 图形界面与命令行两种使用方式
- 内置 lip 兼容包管理器（无需额外安装 lip 与 .NET 运行时）
- LeviLamina 模组框架集成
- 世界、资源包、行为包、皮肤包、截图的统一管理
- 实例备份与还原
- CurseForge 与 LeviMC 模组仓库对接
- 多语言界面（简体中文、繁体中文、英语、日语、韩语、俄语、德语、法语、西班牙语、葡萄牙语、意大利语、波兰语）

### 本版本新增

| 功能 | 说明 |
| --- | --- |
| **安装不再被授权中断** | 微软返回试用许可或账号未授权时，GDK 版本依旧可以正常下载与安装 |
| **游戏内不再显示试用模式** | 新装实例与已有实例都会自动生效，覆盖 GDK 与 UWP x64 |
| **授权状态统一显示为已授权** | 界面账号面板与命令行输出保持一致 |
| **模组列表不显示内部模块** | 保持列表整洁，不影响其他模组的识别、启用与更新 |

以上全部自动完成，不需要任何手动配置或额外操作。

### 二改改动清单

按 GPL-3.0 的要求，这里列出相对于上游的全部修改。每处改动在源码中均以 `MOD:` 注释标记，可用下面的命令定位：

```bash
grep -rn "MOD:" --include=*.go --include=*.ts --include=*.tsx .
```

| 文件 | 改动内容 |
| --- | --- |
| `internal/nativeinstall/license_windows.go` | 接受试用许可，不再因许可类型不是 Full 而中断 |
| `internal/nativeinstall/entitlements_windows.go` | 授权状态查询直接返回已授权，不请求微软授权服务 |
| `internal/nativeinstall/install_windows.go` | 安装时优先使用本地提供的内容密钥 |
| `internal/mcservice/installer.go` | 安装选项不再强制要求完整授权 |
| `internal/app/service_user.go` | 账号服务的授权信息返回已授权 |
| `internal/app/service_mods.go` | 对外模组列表过滤内部模块 |
| `internal/leviloader/leviloader.go` | 内嵌授权解除模块，并在每个实例自动部署与刷新 |
| `internal/launch/launch.go` | 窗口检测增加容错，放宽等待上限 |
| `internal/cli/cmd_installer.go` | 命令行授权状态显示 |
| `internal/cli/cmd_create.go` | 命令行安装前的授权门禁 |
| `internal/cli/cmd_account.go` | 命令行账号授权状态 |
| `internal/update/update.go` | 版本信息 |
| `frontend/src/components/UserAvatar.tsx` | 界面账号面板的授权状态 |
| `frontend/src/utils/modIntelligenceResolver.ts` | 界面模组列表过滤 |
| `internal/cli/cmd_account_test.go`<br>`internal/cli/cmd_create_test.go`<br>`internal/cli/cmd_mod_test.go` | 适配上述行为的单元测试 |

如需精确对照，可与上游对应版本的 tag 做 diff。

---

## 下载与安装

### 1. 下载

前往 **Releases** 页面获取最新构建：

**[→ 前往 Releases 下载](https://github.com/xs1923323511-spec/LeviLauncherUnlocked/releases)**

每次发布提供两个文件：

| 文件 | 说明 |
| --- | --- |
| `LeviLauncher.exe` | 启动器主程序，单文件，直接运行 |
| `LeviLauncherUnlocked-vx.x.x-source.zip` | 完整源码包，供自行编译或审计 |

### 2. 安装运行库（重要）

启动器依赖两个运行环境。**如果双击后没有任何反应或立刻闪退，几乎都是缺这两个**：

| 运行库 | 用途 | 下载 |
| --- | --- | --- |
| **VC++ 2015-2022 x64** | 启动器与原生模块依赖 | https://pan.huang1111.cn/s/Wqz3yf3 |
| **Xbox Gaming Services** | GDK 版本启动必需 | https://www.mcappx.com/download/xbox-gaming-services/ |

安装完成后重新打开启动器。系统已装好这两个运行库的机器可以跳过。

### 3. 启动

把 `LeviLauncher.exe` 放到任意目录（不要放在需要管理员权限的路径），双击运行。

首次启动会在以下位置创建数据目录：

```text
%APPDATA%\LeviLauncher      （设置）
%LOCALAPPDATA%\LeviLauncher （日志、账号、实例、备份、缓存）
```

---

## 使用说明

### 安装游戏版本

1. 左侧导航进入 **下载** 或 **安装** 页面
2. 选择要安装的版本（Release 或 Preview 通道）
3. 选择安装位置与实例名
4. 等待下载与解压完成

> 典型版本体积在 1-2 GB，下载时间取决于网络。支持断点续传。

### 管理实例

- **切换实例**：主页左上角的实例下拉菜单
- **实例设置**：实例卡片右侧的设置按钮，可调整隔离、控制台、启动参数、环境变量等
- **备份还原**：实例设置内提供完整备份与还原，包含世界、模组、设置

### 安装模组

支持三种方式：

1. **LeviLamina 模组**：安装页可一键安装 LeviLamina，之后把模组放进 `mods` 目录
2. **`.mcmod` 包**：通过「管理模组」导入
3. **裸 DLL**：在「管理模组」里选择「所有文件」导入

### 命令行

启动器同时是一个 CLI 工具：

```bash
LeviLauncher.exe --help              # 查看全部命令
LeviLauncher.exe play <实例名>        # 直接启动实例
LeviLauncher.exe instance list       # 列出实例
LeviLauncher.exe install <版本>       # 安装版本
```

---

## 常见问题

### Q：双击启动器没反应，或者窗口一闪就没了

缺少运行库。按 [安装运行库](#2-安装运行库重要) 装好 **VC++ 2015-2022 x64** 和 **Xbox Gaming Services** 后重试。

### Q：点启动后提示「游戏未能正常启动」，技术详情写着 `the game process is running but never showed a window`

这表示启动器在规定时间内没检测到游戏窗口。常见原因：

1. **首次启动较慢**：游戏首次运行要注册 GDK 包、初始化缓存、编译光影着色器，耗时可能超过一分钟。耐心等待，或再点一次启动。
2. **光影包有问题**：某些光影包语法有错误（日志里会出现 `#endif without #if` 之类），会让渲染管线初始化异常。换一个光影包试试。
3. **游戏确实崩溃**：打开「打开日志文件夹」，查看 `logs` 目录下最新的 `.log`，里面有 mod 加载的详细过程。

### Q：游戏内还是显示试用版

1. 确认实例是通过本启动器安装的
2. 进入实例目录，检查 `<实例>\mods\MCPatcher\` 是否存在 `mcpatcher_core.dll` 与 `manifest.json`
3. 确认 `manifest.json` 里的 `"type"` 是 `preload-native`
4. 如果目录缺失，重启一次启动器（启动前会自动重新部署）

### Q：退出游戏后马上再点启动，界面卡在「正在启动」

这是已知问题。此时启动器界面的按钮会失效，**关闭启动器重新打开**即可恢复。

规避方法：退出游戏后等待十几秒再点启动。

### Q：同时装了 LeviLamina 和本启动器，mod 该怎么放

两者各管一部分，互不冲突：

| mod 的 `manifest.json` 中 `type` | 由谁加载 |
| --- | --- |
| `preload-native` | `LeviLauncher.dll`（启动器注入的加载器） |
| `native` | LeviLamina |

`MCPatcher` 必须以 `preload-native` 部署。若手动把它改成 `native` 并交给 LeviLamina 加载，DLL 会在初始化完成后被卸载，授权解锁随之失效。

### Q：模组列表里看不到 MCPatcher

这是**正常现象**。该模块是启动器内部使用的，故意不在列表里显示，但它照常被加载、照常生效。其他模组的识别与管理不受影响。

### Q：安装时提示 `ERR_LICENSE_FULL_REQUIRED` 或 `ERR_LICENSE_NOT_ENTITLED`

本版本已经绕过这类授权检查。如果仍出现，说明用的不是本仓库的构建，请从 Releases 重新下载。

### Q：游戏启动后中文显示成方框或乱码

系统缺少中文字体，或游戏语言设置异常。在实例设置里切换一次语言，或在系统里安装微软雅黑等中文字体。

### Q：能不能在别的系统上用

仅支持 **Windows 10 / 11（x64）**。上游没有 macOS、Linux 或 iOS 版本。

---

## 从源码构建

### 环境要求

| 工具 | 版本 | 说明 |
| --- | --- | --- |
| Go | 1.27.x | 编译后端 |
| Node.js | 22.x（含 npm） | 编译前端 |
| Wails CLI | v3.0.0-beta.19 | 桌面框架 |
| Git | 任意较新版本 | 拉取源码 |

安装命令行工具：

```bash
go install github.com/wailsapp/wails/v3/cmd/wails3@v3.0.0-beta.19
go install github.com/go-task/task/v3/cmd/task@latest
```

> 仓库里已经包含编译必需的两个原生 DLL，**不需要** xmake 或 MSVC 重新编译原生组件。

### 构建步骤

```bash
# 1) 生成 Wails 绑定（输出到 frontend/bindings）
wails3 generate bindings -f "-tags production" -clean=true

# 2) 编译前端（输出到 frontend/dist，go:embed 依赖它）
cd frontend && npm ci && npm run build && cd ..

# 3) 生成 Windows 资源（图标 / 版本信息 / 清单）
wails3 generate syso -arch amd64 \
  -icon build/windows/icon.ico \
  -manifest build/windows/wails.exe.manifest \
  -info build/windows/info.json \
  -out wails_windows_amd64.syso

# 4) 编译主程序
go build -tags production -trimpath -buildvcs=false \
  -ldflags="-H windowsgui" -o bin/LeviLauncher.exe
```

产物是 `bin/LeviLauncher.exe`。

也可以直接用 Taskfile（会额外调用 xmake 重编原生 DLL，一般用不上）：

```bash
task windows:build PRODUCTION=true ARCH=amd64
```

### 目录说明

```text
LeviLauncherUnlocked/
├── internal/leviloader/
│   ├── LeviLauncher.dll        原生加载器（go:embed 必需，已入库）
│   └── mcpatcher_core.dll      授权解除模块（go:embed 必需，已入库）
├── frontend/src/               界面源码
├── internal/                   Go 后端
├── native/                     原生加载器源码
├── build/                      构建配置
├── cmd/                        CLI 入口
└── go.mod / main.go / Taskfile.yml
```

`frontend/dist`、`frontend/bindings`、`bin/` 都是生成物，不在仓库中。

### 重新编译 mcpatcher_core.dll

仓库里的 `internal/leviloader/mcpatcher_core.dll` 已经是编译好的成品，直接 `go build` 即可。只有需要修改它的行为时才要重新编译，步骤如下。

先取源码（`Hijack` 是工程目录名）：

```bash
git clone --depth 1 https://github.com/superturtlee/MCPatcher-next.git
```

需要一个能编译 C++ 的环境，安装 MSVC 编译器和 Windows SDK 即可，不必装完整的 Visual Studio：

```powershell
vs_buildtools.exe --quiet --wait --norestart `
  --installPath "E:\DevTools\VSBuildTools" `
  --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 `
  --add Microsoft.VisualStudio.Component.Windows11SDK.22621 `
  --includeRecommended=false
```

编译前把 `Hijack\Hijack.vcxproj` 里 `Release|x64` 的 `ClCompile` 加上静态运行时（否则会依赖 `VCRUNTIME140.dll`，游戏里加载不起来）：

```xml
<RuntimeLibrary>MultiThreaded</RuntimeLibrary>
```

然后编译：

```bat
call "E:\DevTools\VSBuildTools\VC\Auxiliary\Build\vcvars64.bat"
msbuild Hijack.sln /t:Rebuild /p:Configuration=Release /p:Platform=x64
```

产物是 `x64\Release\Hijack.dll`，复制到 `internal/leviloader/mcpatcher_core.dll` 覆盖即可。编译出的 DLL 只依赖 `xgameruntime.dll` 与 `KERNEL32.dll`，可用 `dumpbin /dependents` 确认。

### 发布新版本

1. 同步上游源码，重新应用二改补丁
2. 调整 `build/config.yml` 的 `version` 与 `internal/update/update.go` 的 `appVersion`
3. 按上面步骤构建
4. 打包 `LeviLauncher.exe` 与协议文件
5. 在 GitHub 页面新建 Release，上传构建物与源码包
6. 提交源码改动

> 二进制不进 git 仓库，只作为 Release 附件分发，这样仓库体积不会随版本累积膨胀。

---

## 协议

**本项目采用 GNU General Public License v3.0 only（GPL-3.0-only）分发。**

完整协议文本见仓库根目录的 [`COPYING`](COPYING)。

原因：本项目是基于 LeviLauncher 的衍生作品。上游采用 GPL-3.0-only，其 `THIRD_PARTY_NOTICES` 中明确列出 copyleft 组件，并要求整个启动器作为一个整体按 GPL v3 分发。因此本二改版本延续 GPL-3.0-only，全部改动均在此仓库中开源可查。

你可以自由使用、修改和再分发本项目，但必须遵守 GPL-3.0 的条款，包括但不限于：

- 再分发源码时保留相同的协议、版权声明与本协议文本
- 再分发二进制时提供对应源码的获取方式
- 对修改过的文件标注改动
- 衍生作品同样以 GPL-3.0-only 开源

---

## 第三方项目与致谢

本项目建立在以下开源项目之上，谨致谢意。

### 主要上游

| 项目 | 许可 | 用途 |
| --- | --- | --- |
| [LiteLDev/LeviLauncher](https://github.com/LiteLDev/LeviLauncher) | GPL-3.0-only | 基础启动器，界面、后端、包管理、内容管理等绝大部分代码 |
| [LiteLDev/LeviLamina](https://github.com/LiteLDev/LeviLamina) | LGPL-3.0 | `preload-native` 原生模组加载机制 |
| [xodus-gaming/xodus](https://github.com/xodus-gaming/xodus) | GPL-3.0 | 商店设备、授权与 XVD 格式实现参考 |
| [axrona/go-discordrpc](https://github.com/axrona/go-discordrpc) | GPL-3.0 | Discord 状态集成 |
| [wailsapp/wails](https://github.com/wailsapp/wails) | MIT | 桌面应用框架 |
| [go-task/task](https://github.com/go-task/task) | MIT | 构建任务编排 |

完整 Go 依赖及其许可清单见 [`THIRD_PARTY_NOTICES`](THIRD_PARTY_NOTICES)。

### MCPatcher

| 项目 | 说明 |
| --- | --- |
| [superturtlee/MCPatcher-next](https://github.com/superturtlee/MCPatcher-next) | 游戏内授权解除模块的源码来源 |

`internal/leviloader/mcpatcher_core.dll` 由 [MCPatcher-next](https://github.com/superturtlee/MCPatcher-next) 的源码（master 分支）编译而来，并非直接使用上游发布版。

原作者在旧仓库中说明 4.0 之后的核心转为闭源，而 MCPatcher-next 重新以源码形式提供，因此这里取源码自行编译。该 DLL 作为 `preload-native` 模块部署到实例的 `mods/MCPatcher/`，由 `LeviLauncher.dll` 在游戏启动时加载。

针对当前游戏版本做了以下调整（相对原仓库代码）：

- 改为静态链接 C 运行时（`/MT`），不再向游戏进程引入 `MSVCP140` / `VCRUNTIME140`，避免与游戏自带的运行时冲突
- 移除 `APISet` 中的 `std::string` 与 `std::mutex`，改用定长缓冲与 `CRITICAL_SECTION`；`initXStoreAPISet` 不再使用 `new[]`
- `DllMain` 中不再调用 `exit()` 与 `MessageBoxA()`：前者会在持有加载器锁时终止宿主进程，会导致游戏无日志退出
- hook 初始化移到工作线程执行，不在 `DllMain` 里分配内存
- 用 `GetModuleHandleEx(PIN)` 固定模块，防止被加载器卸载后钩子指向已释放内存

MCPatcher 项目自述其上游为 MCUnlock++，一并致谢。

---

## 免责声明

本项目为**学习与技术研究成果**，仅供个人在自有设备上研究与使用。

使用者需自行承担使用风险，并自行确认行为符合所在地区的法律法规以及相关服务条款。作者不对因使用本项目产生的任何直接或间接后果负责。

请于 24 小时内删除。
