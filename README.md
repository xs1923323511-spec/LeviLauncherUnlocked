# LeviLauncherUnlocked

基于 [LiteLDev/LeviLauncher](https://github.com/LiteLDev/LeviLauncher) **v1.1.0** 的二改版本。

在保留上游启动器全部功能的基础上，做了两处二次开发：

1. **安装与账号层面的授权检查绕过**：不再因微软返回 `Trial` 许可或账号未授权而中断 GDK 版本的安装与启动。
2. **游戏内授权解除**：把 MCPatcher 作为 `preload-native` 模块自动部署到每个实例，使游戏内不再显示试用模式。

本项目是**学习与技术研究成果**，仅供个人在自有设备上使用。请自行评估并遵守所在地区的法律法规与服务条款。

---

## 下载

预编译构建发布在 **Releases** 页面，不占用仓库体积：

**[→ 前往 Releases 下载](https://github.com/xs1923323511-spec/LeviLauncherUnlocked/releases)**

每个版本提供：

| 文件 | 说明 |
| --- | --- |
| `LeviLauncherUnlocked.zip` | 便携包，解压即用（含 exe 与协议文件） |
| `LeviLauncherUnlocked.exe` | 单文件，直接运行或替换旧版 |

该版本已包含：

- 完整的授权检查绕过
- 内嵌的 MCPatcher 4.1 核心 DLL（安装实例时自动部署）
- 全部界面资源与语言包

> 二进制为 x64 单文件，无需额外运行库；仍需要系统已安装 Microsoft Edge WebView2 Runtime（Windows 10/11 通常自带）。

如果你想自己编译，见下方 [构建](#构建)。

---

## 目录

- [下载](#下载)
- [功能](#功能)
- [二改内容](#二改内容)
- [全部改动文件清单](#全部改动文件清单)
- [构建](#构建)
- [协议](#协议)
- [第三方项目与致谢](#第三方项目与致谢)
- [构建产物校验](#构建产物校验)

---

## 功能

上游 LeviLauncher 的全部功能均保留，包括：

- Windows 上 Minecraft Bedrock Edition（GDK / UWP）的安装、管理、隔离、模组与启动
- Release / Preview 版本管理
- 图形界面与命令行两种使用方式
- 内置 lip 兼容包管理器、LeviLamina 集成、内容管理、备份与还原等

二改新增：

- 安装 GDK 版本时不再因 `ERR_LICENSE_FULL_REQUIRED` / `ERR_LICENSE_NOT_ENTITLED` 中断
- 账号面板与 CLI 的授权状态显示为已授权
- 所有由此启动器安装的实例自动解除游戏内试用模式，覆盖 GDK 与 UWP x64

---

## 二改内容

所有改动在源码中以 `MOD:` 注释标记，便于与上游 diff 对照。核心改动如下：

### 授权检查绕过

| 文件 | 改动 |
| --- | --- |
| `internal/nativeinstall/entitlements_windows.go` | `checkGameLicenses` 直接返回 `authorized`，不查询微软授权服务 |
| `internal/nativeinstall/license_windows.go` | 接受 `Trial` 许可，取消 full-license 门槛 |
| `internal/mcservice/installer.go` | `RequireFullLicense` 改为 `false` |
| `internal/app/service_user.go` | 账号服务的授权查询直接返回已授权 |
| `internal/cli/cmd_installer.go` | CLI 授权状态固定为 `authorized` |
| `internal/cli/cmd_create.go` | 跳过安装前的账号/授权门禁 |
| `internal/cli/cmd_account.go` | CLI 账号状态显示双通道已授权 |
| `frontend/src/components/UserAvatar.tsx` | 界面固定显示授权成功 |

### 界面隐藏 MCPatcher

MCPatcher 会作为原生模块出现在模组列表里。为保持列表干净，在展示层做了过滤，但不影响它被加载：

| 文件 | 改动 |
| --- | --- |
| `internal/app/service_mods.go` | `ModsService.GetMods` 过滤掉 `MCPatcher` |
| `frontend/src/utils/modIntelligenceResolver.ts` | `filterVisibleMods` 同步过滤 |

底层 `mods.GetMods()` 保持原样，因此启动加载逻辑（`PatchAndActivate` / `uwpNativePreparation`）仍能识别并加载该模块。其他模组识别不受任何影响。

### 游戏内授权解除

| 文件 | 改动 |
| --- | --- |
| `internal/leviloader/leviloader.go` | 内嵌 `mcpatcher_core.dll`，在 `EnsureForVersion` 中自动部署到 `<实例>/mods/MCPatcher/` |

`EnsureForVersion` 是 GDK 安装、UWP 安装、启动激活与全量迁移的公共路径，因此新装和已装实例都会被自动处理。部署是幂等的：文件缺失或被改动时重写，不影响同目录下的其他模组。

部署后的目录结构：

```
<实例目录>/mods/MCPatcher/
├── mcpatcher_core.dll
└── manifest.json
```

`manifest.json` 内容：

```json
{
  "name": "MCPatcher",
  "entry": "mcpatcher_core.dll",
  "type": "preload-native"
}
```

> 说明：MCPatcher 为 x64 原生模块，仅对 x64 实例生效；x86 / ARM64 的 UWP 包仍可正常启动纯净游戏。

### 其他修正

- `internal/update/update.go`：应用版本从内置占位值改为 `1.1.0`
- 补充了编译所需的 `internal/leviloader/LeviLauncher.dll`（上游未纳入 git，由官方 v1.1.0 发行包提取）
- 调整了若干与上述行为冲突的单元测试

---

## 全部改动文件清单

共 **15 个源码文件、22 处改动**，全部以 `MOD:` 注释标记，可直接 grep 审计：

```bash
grep -rn "MOD:" --include=*.go --include=*.ts --include=*.tsx .
```

| 文件 | 标记数 |
| --- | --- |
| `internal/nativeinstall/license_windows.go` | 1 |
| `internal/nativeinstall/entitlements_windows.go` | 1 |
| `internal/nativeinstall/install_windows.go` | 2 |
| `internal/mcservice/installer.go` | 1 |
| `internal/app/service_user.go` | 2 |
| `internal/app/service_mods.go` | 1 |
| `internal/leviloader/leviloader.go` | 2 |
| `internal/cli/cmd_installer.go` | 1 |
| `internal/cli/cmd_create.go` | 1 |
| `internal/cli/cmd_account.go` | 3 |
| `frontend/src/components/UserAvatar.tsx` | 2 |
| `frontend/src/utils/modIntelligenceResolver.ts` | 1 |
| `internal/cli/cmd_account_test.go` | 1 |
| `internal/cli/cmd_create_test.go` | 2 |
| `internal/cli/cmd_mod_test.go` | 1 |

> 若需精确 diff，可与上游 tag `v1.1.0`（commit `1fd8d09d86de8438444b789dde75094df2a4a012`）对比。

---

## 构建

仓库已包含编译所需的两个原生 DLL（`LeviLauncher.dll` 与 `mcpatcher_core.dll`），因此**无需 xmake / MSVC 重新编译原生组件**。

> `frontend/dist` 与 `frontend/bindings` 是生成物，不在仓库中，首次构建会自动生成。

工具链：

- Go 1.27.3
- Node.js 22.x（含 npm）
- Wails CLI v3.0.0-beta.19：`go install github.com/wailsapp/wails/v3/cmd/wails3@v3.0.0-beta.19`
- Go Task：`go install github.com/go-task/task/v3/cmd/task@latest`

推荐的手动构建步骤（跳过 xmake 原生重编）：

```bash
# 1) 生成 Wails 绑定（输出到 frontend/bindings）
wails3 generate bindings -f "-tags production" -clean=true

# 2) 构建前端（输出到 frontend/dist，go:embed 需要它）
cd frontend && npm ci && npm run build && cd ..

# 3) 生成 Windows 资源
wails3 generate syso -arch amd64 \
  -icon build/windows/icon.ico \
  -manifest build/windows/wails.exe.manifest \
  -info build/windows/info.json \
  -out wails_windows_amd64.syso

# 4) 编译主程序
go build -tags production -trimpath -buildvcs=false \
  -ldflags="-H windowsgui" -o bin/LeviLauncher.exe
```

产物为 `bin/LeviLauncher.exe`（`bin/` 已被 gitignore）。

也可用 Taskfile（会额外调用 xmake 重编原生 DLL，通常不需要）：

```bash
task windows:build PRODUCTION=true ARCH=amd64
```

### 发布新版本

1. 改 `build/config.yml` 的 `version` 与 `internal/update/update.go` 的 `appVersion`
2. 按上面步骤构建
3. 打包 `LeviLauncher.exe` + `LICENSE` / `COPYING` / `THIRD_PARTY_NOTICES` / `README.md` 为 zip
4. 在 GitHub 页面新建 Release，上传 zip 和 exe 作为附件
5. 提交源码改动（只有源码会进 git，仓库体积不会随版本膨胀）

---

## 协议

**本项目采用 GNU General Public License v3.0 only（GPL-3.0-only）分发。**

完整协议文本见仓库根目录的 [`COPYING`](COPYING)。

原因：本项目是基于 LeviLauncher v1.1.0 的衍生作品。上游 LeviLauncher 采用 GPL-3.0-only，其 `THIRD_PARTY_NOTICES` 中明确列出 copyleft 组件，并要求"整个启动器作为一个整体按 GPL v3 分发"。因此本二改版本延续 GPL-3.0-only，并保持所有 `MOD:` 改动开源可查。

你可以自由使用、修改和再分发本项目，但必须遵守 GPL-3.0 的条款，包括但不限于：

- 再分发源码时保留相同的协议、版权声明与本协议文本
- 再分发二进制时提供对应源码获取方式
- 对修改过的文件标注改动
- 衍生作品同样以 GPL-3.0-only 开源

---

## 第三方项目与致谢

本项目站在以下开源项目与作品的肩膀上，谨致谢意。

### 主要上游

| 项目 | 许可 | 用途 |
| --- | --- | --- |
| [LiteLDev/LeviLauncher](https://github.com/LiteLDev/LeviLauncher) v1.1.0 | GPL-3.0-only | 本项目的基础启动器，界面、后端、包管理、内容管理等绝大部分代码 |
| [LiteLDev/LeviLamina](https://github.com/LiteLDev/LeviLamina) | LGPL-3.0（见上游声明） | `preload-native` 原生模组加载机制 |
| [xodus-gaming/xodus](https://github.com/xodus-gaming/xodus) | GPL-3.0 | `internal/nativeinstall` 中的商店设备、授权与 XVD 格式实现参考 |
| [axrona/go-discordrpc](https://github.com/axrona/go-discordrpc) | GPL-3.0 | Discord 状态集成 |
| [wailsapp/wails](https://github.com/wailsapp/wails) v3.0.0-beta.19 | MIT | 桌面应用框架 |
| [go-task/task](https://github.com/go-task/task) | MIT | 构建任务编排（构建工具） |

完整 Go 依赖及其许可清单见 [`THIRD_PARTY_NOTICES`](THIRD_PARTY_NOTICES)。

### MCPatcher

| 项目 | 说明 |
| --- | --- |
| [superturtlee/MCPatcher](https://github.com/superturtlee/MCPatcher) 4.1 | 游戏内授权解除的核心 DLL 来源 |

`mcpatcher_core.dll`（SHA256 `E37CC6F5E4FCFB3996CD696D298EB15A92B36706730A0F969F9856E888FA8434`）来自该项目 4.1 发行版。根据作者 README，其 4.0 之后的核心为**闭源实现，未声明开源许可**，仓库未提供 LICENSE 文件，因此它作为**单独分发的第三方二进制组件**随本项目附带，作者的著作权归其所有。本项目未包含也没有分发 MCPatcher 的源码，仅按其 README 中描述的方式作为 `preload-native` 模块引用该二进制文件。若权利人有任何异议，请通过 issue 联系，我们会及时处理。

MCPatcher 项目自述其上游为 MCUnlock++，本项目对此一并致谢。

---

## 构建产物校验

仓库只存放源码；预编译构建物发布在 [Releases](https://github.com/xs1923323511-spec/LeviLauncherUnlocked/releases) 页面。

这样做的原因：每个版本的 exe 约 40 MB，若纳入 git，1.2.0、1.3.0 每发一次都会在历史中再存一份，仓库会不断膨胀。二进制走 Releases，源码走 git，两边都干净。

### 仓库结构

```text
LeviLauncherUnlocked/
├── internal/leviloader/
│   ├── LeviLauncher.dll        # 原生加载器（go:embed 必需，已入库）
│   └── mcpatcher_core.dll      # MCPatcher 4.1 核心（go:embed 必需，已入库）
├── frontend/src/               # 界面源码（dist 与 bindings 为生成物，不入库）
├── internal/ cmd/ build/ native/ scripts/
├── README.md / LICENSE / COPYING / THIRD_PARTY_NOTICES
└── go.mod / go.sum / main.go / Taskfile.yml
```

> 上游启动器的功能说明见 [docs.levimc.org/LeviLauncher](https://docs.levimc.org/LeviLauncher/)（本仓库不含上游文档站源码）。

> 两个 DLL 是有意入库的：它们通过 `go:embed` 编译进 exe，缺了就无法构建。

### v1.1.0 校验值

| 文件 | SHA256 |
| --- | --- |
| `LeviLauncherUnlocked.exe` | `4E403AEEFF2018E1B2003B0FCFFDC81B84B575915A1830C60695B157D80F48EF` |
| `LeviLauncherUnlocked.zip` | `30AC1EFAF74529CDDC04AD1966DD7478588B3D18F97EBECFCF75F52E6F853FDA` |
| `internal/leviloader/mcpatcher_core.dll` | `E37CC6F5E4FCFB3996CD696D298EB15A92B36706730A0F969F9856E888FA8434` |
| `internal/leviloader/LeviLauncher.dll` | `E8C7C15BC7010CDBB1288FE62E1C7BA9C46E68BE07E7BF242FA76AF623E1E4FF` |

### 验证方式

```powershell
# 从 Releases 下载后校验
Get-FileHash .\LeviLauncherUnlocked.zip -Algorithm SHA256
# 应与上表一致

# 版本信息
.\LeviLauncherUnlocked.exe --version
# 应输出: LeviLauncher 1.1.0
```

构建特征：

- 生产构建（`-tags production -trimpath -buildvcs=false -ldflags="-H windowsgui"`）
- 内嵌的 `mcpatcher_core.dll` 与 MCPatcher 4.1 官方发行版逐字节一致
- 源码中所有二次开发处均以 `MOD:` 注释标记，便于审计
