# LocalTeX

面向 Windows 的本地 LaTeX 编辑器：文件树、代码编辑、大纲、编译日志和 PDF 预览集成在一个窗口中，使用本机 TeX Live 或 MiKTeX 编译。

编辑、编译与预览在本机完成，应用不提供源码上传或云端编译功能。安装软件依赖、TeX 发行版或由 MiKTeX 自动补装宏包时，仍可能需要联网。

![LocalTeX 编辑器界面](docs/screenshot-editor.png)

## 功能

- 文件管理：打开项目、新建文件与文件夹、重命名、删除到回收站、指定编译主文件。
- 代码编辑：CodeMirror 6，LaTeX 高亮、查找替换、自动换行、字号调整、多文件标签。
- 大纲导航：识别 section 系列命令与 beamer frame，点击跳转源码。
- 本机编译：检测 latexmk、XeLaTeX、pdfLaTeX、LuaLaTeX，支持指定 EXE 路径。
- PDF 预览：使用 PDF.js 显示结果，支持连续多页预览与缩放。
- 日志定位：提取错误、警告和源码行号。
- 内置模板：中文论文、实验报告、幻灯片、读书笔记、空白项目。
- 导出 PDF 与项目 ZIP，保存窗口布局和用户设置。

## 下载与使用

在仓库 **Releases** 页面下载 `LocalTeX-<版本>-win32-x64.zip`，完整解压后运行 `LocalTeX.exe`。保留同目录的 DLL、resources、locales 和许可证文件，不要单独移动 EXE。

运行环境为 Windows 10 / 11 x64，其他系统尚未验证。发布包包含 Electron，不需要另装 Node.js；**需要用户自行安装 TeX Live 或 MiKTeX**。中文模板需要 ctex 等宏包与可用中文字体，建议在设置中选择 **XeLaTeX**。

1. 打开已有 LaTeX 项目文件夹，或从模板库新建项目。
2. 右键 `.tex` 文件，将其设为编译主文件。
3. 在「设置 → 编译器」选择引擎；未检测到时点击「重新检测」，或指定引擎 EXE。
4. 点击编译，右侧显示 PDF，问题面板显示日志。

## 引擎检测与编译

应用通过 `where.exe` 查询 PATH，再检查 C、D、E 盘的常见 TeX Live / MiKTeX 目录，**不会递归遍历整块硬盘**。当前版本在启动、手动重新检测和每次编译时检测，尚未缓存结果。

有效的自定义 EXE 路径优先用于编译。否则按所选引擎匹配检测结果，自动模式依次偏好 latexmk、XeLaTeX、pdfLaTeX、LuaLaTeX。同名引擎在 PATH 中的结果先于常见目录结果。

当前 latexmk 使用 `-pdf` 参数，通常采用 pdfLaTeX，并不自动保证中文模板使用 XeLaTeX。中文项目请明确选择 XeLaTeX，或自行配置项目的 latexmk。

编译输出位于项目的 `.localtex/build/`。普通引擎最多运行两遍，latexmk 自行管理轮次，单次子进程超时为三分钟。

## 从源码运行

需要 Node.js **22.12 或更高版本**、npm 和本机 TeX 发行版。该 Node 版本要求来自当前 Electron 与打包工具。

在项目根目录执行：

```powershell
npm run bootstrap
npm start
```

bootstrap 按锁文件安装依赖，将 npm / Electron 缓存写在项目目录，并构建界面。Electron 下载默认使用 npmmirror，可通过 `ELECTRON_MIRROR` 环境变量指定其他镜像。

也可以使用普通安装流程：

```powershell
npm ci
npm run build
npm start
```

| 命令 | 作用 |
| --- | --- |
| `npm run build` | 构建界面、复制 PDF.js 资源、生成依赖清单与许可证全文 |
| `npm run dev` | 监听源码变化并启动开发窗口 |
| `npm run pack` | 构建并生成 Windows x64 便携程序与 ZIP |
| `npm run smoke` | 测试建项目、编译与 PDF 预览，需要可用的 LaTeX 环境 |

## 打包与发布

在 Windows 上运行 `npm run pack`，得到：

- `dist/LocalTeX-win32-x64/`：完整便携程序目录。
- `dist/LocalTeX-<版本>-win32-x64.zip`：可上传到 GitHub Releases 的程序包。

打包使用 Windows .NET Framework 的 `csc.exe` 生成启动器。当前启动器以 `--no-sandbox` 启动 `LocalTeX-core.exe`，主进程也关闭了 Chromium 沙箱，以兼容此前的启动故障。此选项降低进程隔离能力，也不能解决 SmartScreen 提示；仅打开可信来源的项目和 PDF。

发布目录附带 `LICENSE.LocalTeX`、`THIRD_PARTY_NOTICES.txt`、`DEPENDENCIES.md` 和 README，同时保留 Electron 原有的 `LICENSE`、`LICENSES.chromium.html`。不要删除这些声明。

仓库提交源码、锁文件、文档与依赖声明。依赖目录、构建产物、缓存、本机配置与编译输出由 `.gitignore` 排除；程序 ZIP 放到 Releases，不提交到源码仓库。

### 可选的便携 TeX Live

安装脚本支持从本机 ISO 或安装源创建便携 TeX Live：

```powershell
node scripts/install-texlive.mjs --iso D:\Downloads\texlive.iso
# 或
node scripts/install-texlive.mjs --source D:\texlive-extracted
```

默认目标为本仓库的 `runtime/texlive`，占用空间随安装方案变化。**当前打包脚本排除 runtime，检测逻辑中的相对 runtime 路径又基于打开的 LaTeX 项目目录，不能仅靠此步骤获得自带引擎的发布版。**使用时请在设置中指定安装后的引擎 EXE。

当前发行包不捆绑 TeX Live / MiKTeX。另行制作带引擎版本时，需要修正打包与路径配置，并核对各组件的许可证、声明和源码提供要求，不能统一套用本项目 MIT 许可证。

## 常见问题

### Windows 提示“已保护你的电脑”

当前构建没有代码签名步骤。未签名或尚未建立下载信誉的程序可能触发 Microsoft Defender SmartScreen，该提示本身不是病毒检测结论。

确认来源和文件可信后，可以按系统允许的方式选择「更多信息 → 仍要运行」；文件属性中若有「解除锁定」，也可对可信文件解除锁定。不要为运行本应用关闭整个系统的安全防护。

正式分发可使用可信代码签名并维持一致的发布者身份，但新签名文件仍可能出现提示，购买 OV / EV 证书不保证立即消除警告。参见 [微软 SmartScreen 说明](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)。

### 找不到编译器或中文编译失败

确认已安装 TeX Live / MiKTeX。自定义安装目录可直接指定 `xelatex.exe` 等工具的绝对路径。安装后重启应用可刷新 PATH。中文模板选择 XeLaTeX，并确认已安装 ctex 等宏包与字体；精简安装不保证包含全部中文支持。

### latexmk 报 External Perl missing or outdated

LocalTeX 编译时已设置 `TEXLIVE_WINDOWS_TRY_EXTERNAL_PERL=0`，使 TeX Live 使用自带 Perl。在外部终端执行同一命令时，也需检查此环境变量与 TeX 安装是否完整。

### 启动失败或数据目录不可写

开发模式的用户数据位于 `.userdata/`，打包版使用 Electron 默认的系统用户数据目录。可以设置 `LOCAL_TEX_DATA` 指向可写目录。环境中若设置了 `ELECTRON_RUN_AS_NODE=1`，请先移除此变量再启动。

### 从其他编辑器迁移

导出项目源码 ZIP，解压后在 LocalTeX 中打开文件夹，重新指定主文件和编译引擎。宏包与字体是否可用取决于本机 TeX 环境。

## 项目结构

```text
electron/                   主进程、编译、文件操作、配置与 IPC
src/js/                     编辑器、文件树、设置与 PDF 预览
src/css/                    界面样式
src/assets/                 应用图片与图标
templates/                  LaTeX 示例模板
scripts/build-renderer.mjs   界面构建与资源复制
scripts/third-party.mjs      自动生成第三方依赖声明
scripts/pack.mjs             Windows 便携程序打包
docs/                       界面截图
```

## 许可证与第三方软件

LocalTeX 自有代码采用 [MIT 许可证](LICENSE)。第三方代码与资源保留各自许可证，详见 [依赖清单](DEPENDENCIES.md) 和 [完整第三方声明](THIRD_PARTY_NOTICES.txt)；本项目 MIT 声明不会替代这些许可证。

主要组件包括 Electron（MIT，原生运行时还包含其他许可证）、CodeMirror 6（MIT）、PDF.js（Apache-2.0）及其字体 / CMaps。构建工具包含 esbuild 与 Electron Packager，具体版本和许可证以自动生成的清单为准。

本项目为独立项目，与 Overleaf 没有隶属或官方合作关系。第三方名称仅用于描述兼容性或技术来源，不代表获得其背书。
