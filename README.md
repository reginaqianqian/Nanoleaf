# Nanoleaf

Nanoleaf 是一个本地优先、可自包含部署的 LaTeX 写作工作台，面向论文撰写、源码编辑、PDF 实时预览、编译诊断、可信局域网多人协作以及 Codex 辅助修改。

> **分支说明**：`main` 分支仅保留项目总览文档（`README.md`），不包含平台运行时文件；实际使用请根据操作系统克隆或切换到对应的 `windows` 或 `mac` 分支。

- **[Windows 分支 (`windows`)](https://github.com/hiahei/Nanoleaf/tree/windows)**：内置便携 Node.js 与便携 MiKTeX 运行时，免全局环境配置，开箱即用。
- **[macOS 分支 (`mac`)](https://github.com/hiahei/Nanoleaf/tree/mac)**：原生适配 macOS（Apple Silicon / Intel），轻量化仓库体积，配合本机 Node.js 与 Tectonic / MacTeX 运行。

---

## 核心功能

- **源码编辑与即时编译**：支持 `.tex`、`.bib`、`.sty`、`.cls` 等文本文件编辑，快捷键一键保存并编译，自动提取编译日志与 LaTeX 错误/警告诊断。
- **PDF 预览与双向定位**：提供沉浸式 PDF 预览、缩放控制、PDF 框选批注，以及源码 ⇄ PDF 的 SyncTeX 双向精准跳转（含 `.synctex.gz` 原生解析回退支持）。
- **本地多项目管理**：主页统一管理项目列表，支持通过系统原生文件选择器打开项目目录或主 `.tex` 文件、输入本地路径、拖拽上传文件或图片（`mac` 分支同时支持直接导入 Overleaf / arXiv `.zip` 项目包）。
- **可信局域网实时协作**：基于内置 Yjs 与 WebSocket 运行时支持多人实时协同编辑、在线成员显示与自动保存。协作功能默认关闭，由主机通过随机访问令牌安全分享，可随时一键关闭或暂停服务。
- **Codex 写作与编译助手**：编辑页右侧提供独立 Codex 抽屉（公式由本地 KaTeX 渲染），可结合勾选的当前文件、选区、编译日志或 PDF 批注协助排查编译报错、解释公式与润色文本；直接复用主机本机已登录的 `CODEX_HOME` 配置，支持“只读”“项目可写”“Full access”三级权限切换。

---

## 平台分支对比

| 维度 | `windows` 分支 | `mac` 分支 |
| :--- | :--- | :--- |
| **适用系统** | Windows 10 / 11 (x64) | macOS (Apple Silicon & Intel) |
| **Node.js 环境** | 内置便携 `tools/node/node.exe` | 使用本机 `Node.js >= 20`（自动探测 Homebrew / `nvm` / `fnm` / `volta`） |
| **LaTeX 引擎** | 内置便携 `tools/miktex`（免全局安装） | 自动探测本机 `tectonic` 或 `MacTeX` / `BasicTeX` / `TinyTeX` |
| **无窗口启动入口** | 双击 `Nanoleaf.vbs`（或 `start-local.cmd`） | 双击 `LocalTeX.app`（或运行 `./launch-localtex.sh` / `start-local.command`） |
| **完全退出入口** | 运行 `stop-nanoleaf.cmd` | 运行 `./stop-localtex.sh` |
| **系统与交互适配** | Windows 资源管理器集成、`Ctrl+S` 编译、`Ctrl+单击` 定位 | Finder 原生选择器、`.zip` 拖拽导入、`⌘S` 编译、`⌥+单击` 定位、触控板缩放 |

---

## 快速开始

### 1. Windows 用户（`windows` 分支）

直接克隆 `windows` 分支并安装前端/服务端依赖：

```powershell
git clone -b windows https://github.com/hiahei/Nanoleaf.git
cd Nanoleaf
npm ci
```

- **启动**：双击项目根目录下的 `Nanoleaf.vbs`（或运行 `start-local.cmd`），后台主机控制器将自动启动并在浏览器打开 `http://127.0.0.1:4177`。
- **停止**：日常可在网页“主机与协作控制”中暂停工作服务或关闭局域网分享；如需完全退出后台控制器，运行 `stop-nanoleaf.cmd`。
- 更多防火墙配置与便携 MiKTeX 说明请参阅 [`windows` 分支 README](https://github.com/hiahei/Nanoleaf/tree/windows)。

### 2. macOS 用户（`mac` 分支）

确保本机已安装 **Node.js (`>= 20`)** 以及任一 **LaTeX 编译器**（轻量上手推荐 `brew install tectonic`，完整发行版可安装 `brew install --cask mactex-no-gui`），随后克隆 `mac` 分支：

```zsh
git clone -b mac https://github.com/hiahei/Nanoleaf.git
cd Nanoleaf
npm ci
```

- **启动**：在 Finder 中直接双击 `LocalTeX.app`（或在终端执行 `./launch-localtex.sh`、双击 `start-local.command`），服务将在后台静默运行并打开 `http://127.0.0.1:4177`。
- **停止**：需要完全退出后台主机控制器时，运行 `./stop-localtex.sh`。
- 更多环境探测、`.zip` 导入与防火墙说明请参阅 [`mac` 分支 README](https://github.com/hiahei/Nanoleaf/tree/mac)。

### 3. 已克隆默认仓库时的分支切换

如果克隆仓库时未指定 `-b`（默认停留在仅含文档的 `main` 分支），可通过以下命令拉取并切换到对应平台分支：

```bash
git fetch origin windows mac
git switch windows   # Windows 用户
# 或
git switch mac       # macOS 用户
```

> 若从 Fork 仓库克隆且 Fork 时勾选了“仅复制 `main` 分支”，可先添加原仓库远程再切换分支：
> ```bash
> git remote add upstream https://github.com/hiahei/Nanoleaf.git
> git fetch upstream
> git switch -c mac upstream/mac   # 或 git switch -c windows upstream/windows
> ```

---

## 数据隐私与权限边界

- **本地存储**：论文源码工作区（`workspace/`）与本机配置状态（`data/`）均保存在主机本地磁盘并已排除在 Git 之外，默认不上传任何论文内容。从项目列表移除条目不会删除磁盘上的原始文件夹。
- **协作隔离**：每次重启后台控制器都会自动开启本地服务并**强制关闭局域网分享**，需由主机手动开启分享后协作者方可凭令牌链接访问；远端成员仅能编辑已登记项目，无法调用主机文件选择器或增删项目路径。
- **Codex 安全边界**：仅允许主机通过 `127.0.0.1` 调用 Codex 助手，局域网协作者无法查看或调用主机 Codex 配置；项目不在网页或配置目录中复制 API Key。

---

## 维护与致谢

本项目由 [hiahei](https://github.com/hiahei) 设计与维护，使用 OpenAI Codex 辅助开发。
