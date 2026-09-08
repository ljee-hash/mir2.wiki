# Legend of Mir 2 — 构建与产物说明

> 本文档解释这个仓库是什么、怎么构建、CI 会产出哪些 `.7z` 包，以及每个包里的东西各自给谁用。

---

## 项目是什么

**Crystal** 是 1999 年 ActozSoft / Wemade Entertainment 出品的 MMORPG *The Legend of Mir 2*（传奇 2）的开源服务端 + 客户端引擎，由 LOMCN 社区维护，用纯 C# 编写。它是目前全世界大部分「传奇 2 私服」的技术底座。

一句话概括：**要跑起来一个「传奇 2」私服，需要的所有代码都在这个仓库里** —— 玩家用的客户端、GM 用的服务端、编辑素材的工具、发补丁的工具，全套齐了。

- **技术栈**：.NET 8 SDK 风格 C# 项目，`net8.0-windows7.0`（除 `Shared` / `Server.Library` 是 `net8.0`）
- **开发环境**：Visual Studio 2022 / Rider / `dotnet` CLI 均可
- **构建入口**：`Legend of Mir.sln`
- **CI**：AppVeyor（配置见 [appveyor.yml](appveyor.yml)），用 `dotnet build` 构建

---

## 仓库结构

```
mir2/
├── Client/                    玩家用的游戏客户端 (WinForms + DirectX)
├── Server.MirForms/           服务端主程序 (GM 界面)
├── Server/                    服务端核心库 (Server.Library.csproj)
├── Shared/                    客户端 / 服务端共享代码 (数据包、协议)
├── Controls/                  自定义 WinForms 控件
├── LibraryEditor/             .lib / .wtl 素材库编辑器 (角色/怪物/地图贴图)
├── LibraryViewer/             .lib 素材库查看器
├── AutoPatcherAdmin/          老版补丁发布工具 (WinSCP)
├── AutoPatcherAdminV2/        新版补丁发布工具 (SSH.NET, 支持预览/暂存/断点)
├── PatcherWebSite/            补丁站 Web 前端
├── Components/                第三方依赖 DLL (SlimDX / zlib / Squish 等)
├── Legend of Mir.sln          解决方案入口
└── appveyor.yml               CI 配置
```

---

## 本地构建

```bash
dotnet restore "Legend of Mir.sln"
dotnet build "Legend of Mir.sln" -c Debug
```

各项目的产物落地位置由 `.csproj` 里的 `<BaseOutputPath>` 决定：

| 项目 | 产物路径 |
|---|---|
| Client | `Build\Client\Debug\Client.exe` |
| Server (MirForms) | `Build\Server\Debug\Server.exe` |
| LibraryEditor | `Build\Server Tools\LibraryEditor\Debug\LibraryEditor.exe` |
| LibraryViewer | `Build\Server Tools\LibraryViewer\Debug\CMirLibraryViewer.exe` |
| AutoPatcherAdmin | `AutoPatcherAdmin\bin\Debug\AutoPatcherAdmin.exe` |
| AutoPatcherAdminV2 | `AutoPatcherAdminV2\bin\Debug\AutoPatcherAdminV2.exe` |

> `AutoPatcherAdmin*` 两个项目没设 `<BaseOutputPath>`，走 SDK 默认路径。

---

## CI 产物（4 个 `.7z`）

AppVeyor 每次构建产出 4 个分类打包的 `.7z`，按角色发给不同人用。产物名带构建号，避免多次构建互相覆盖。

### 1. `mir2-Client-<build>.7z` — 玩家客户端
| | |
|---|---|
| 目标用户 | 游戏玩家 |
| 主程序 | `Client.exe` |
| 里面有啥 | 客户端可执行、依赖 DLL、`Client.exe.config` |
| 部署方式 | 解压 → 补齐 `Data/`、`Map/`、`Sound/` 等资源目录 → 双击 exe |
| 依赖运行时 | .NET 8 Runtime + DirectX（Windows） |
| 备注 | 只解压后**没有游戏资源**，资源是私服运营方自己配的（贴图、地图、音效等） |

### 2. `mir2-Server-<build>.7z` — 服务端
| | |
|---|---|
| 目标用户 | 私服 GM / 运营 |
| 主程序 | `Server.exe`（WinForms GUI） |
| 里面有啥 | 服务端主程序 + `Server.Library.dll`（核心库）+ 依赖 |
| 部署方式 | 解压 → 配好数据库和 `.txt` 配置文件 → 双击 exe 起服 |
| 依赖运行时 | .NET 8 Runtime |
| 备注 | 需要单独准备数据库文件（怪物、物品、NPC、地图 —— 见 [Crystal.Database](https://github.com/Suprcode/Crystal.Database)） |

### 3. `mir2-ServerTools-<build>.7z` — 素材编辑工具
| | |
|---|---|
| 目标用户 | 美术 / GM，编辑或查看游戏素材库 |
| 里面有啥 | 两个子目录：`LibraryEditor/` 和 `LibraryViewer/` |
| LibraryEditor | 打开、修改传奇 2 的 `.lib` / `.wtl` 素材文件（角色/怪物/装备/特效贴图） |
| LibraryViewer | 只读查看 `.lib` 素材，比 Editor 轻量 |
| 依赖运行时 | .NET 8 Runtime |
| 备注 | 跟服务器/客户端**分开部署**，GM 本机跑就行 |

### 4. `mir2-Patcher-<build>.7z` — 补丁发布工具
| | |
|---|---|
| 目标用户 | 私服 GM，做客户端热更新 |
| 里面有啥 | 两个子目录：`AutoPatcherAdmin/` 和 `AutoPatcherAdminV2/` |
| AutoPatcherAdmin | 老版，走 WinSCP，功能简单 |
| AutoPatcherAdminV2 | 新版，走 SSH.NET，支持发布预览、暂存目录原子切换、断点重试、并发上传、可选压缩 —— **推荐用这个** |
| 工作流 | 扫本地客户端目录 → 对比远端 `PList.gz` → 差异文件传到补丁站（FTP / SFTP）→ 客户端启动时自动拉更 |
| 依赖运行时 | .NET 8 Runtime |
| 备注 | 跟补丁站配合使用（补丁站 = [PatcherWebSite/](PatcherWebSite)） |

---

## 部署组合速查

| 我是谁 | 我需要下载哪些包 |
|---|---|
| 玩家 | `mir2-Client` |
| 私服运营（起服） | `mir2-Server` + 单独准备的数据库 |
| 美术 / 素材整合 | `mir2-ServerTools` |
| 私服运营（发补丁） | `mir2-Patcher` + `PatcherWebSite` |
| 从零搭一整套私服 | 全部 4 个 + 数据库 + 补丁站 |

---

## 常见问题

**Q: 我下载了 Client 但打不开 / 缺贴图？**
A: 二进制包不含游戏资源。资源（Data/Map/Sound）是各家私服自己配的，跟着你玩的那个私服的完整客户端走。

**Q: AutoPatcherAdmin 和 V2 都要用吗？**
A: 用 V2。老版留着是为了兼容历史配置，新项目直接上 V2。

**Q: LibraryEditor 打不开旧 `.lib` 文件？**
A: 传奇 2 素材格式有多个版本（V0 / V2 / WeMade / WTL），Editor 里有多个加载器分别对应，注意选对格式。

**Q: 我不想要 CI，本地怎么产出这 4 个包？**
A: `dotnet build` 之后手动照着 [appveyor.yml](appveyor.yml) 里的 `xcopy` + `7z a` 步骤跑一遍即可。或者直接用各项目产出目录，不打包也行。

---

## 相关链接

- [Wiki - 上手指南](https://www.lomcn.net/wiki/index.php/Getting_Started)
- [数据库仓库 Crystal.Database](https://github.com/Suprcode/Crystal.Database)
- [地图编辑器 Crystal.MapEditor](https://github.com/Suprcode/Crystal.MapEditor)
- [LOMCN 论坛 - 求助](https://www.lomcn.net/forum/forums/crystalm2-help.663/)
