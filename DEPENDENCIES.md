# 依赖清单

由构建脚本根据 package-lock.json 和 esbuild 实际输入自动生成；更新依赖后运行 npm run build。
本表列出锁文件中的全部 npm 包，包含其他操作系统的可选包，不表示所有包都会随 Windows 软件分发。
许可证标识来自包元数据，具体条件以原文为准。

随软件分发的 JavaScript 依赖、Electron 包及 PDF.js 字体 / CMaps 的许可证全文见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
Electron 原生运行时的 LICENSE、LICENSES.chromium.html 由打包工具保留在 EXE 同级目录。
构建工具不随程序分发；如另外分发 node_modules，应保留其中各包和原生组件的完整声明。
TeX Live / MiKTeX 未包含在当前发布包中。

| 包 | 锁定版本 | 许可证 | 用途 / 分发情况 |
| --- | --- | --- | --- |
| @codemirror/autocomplete | 6.20.4 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/commands | 6.11.2 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/language | 6.13.1 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/legacy-modes | 6.5.5 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/lint | 6.9.8 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/search | 6.7.3 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/state | 6.7.6 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/streamparser | 6.0.0 | MIT | 渲染脚本 / PDF.js 资源 |
| @codemirror/view | 6.44.2 | MIT | 渲染脚本 / PDF.js 资源 |
| @electron-internal/extract-zip | 1.0.11 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/asar | 4.3.4 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/get | 5.1.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/notarize | 3.1.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/osx-sign | 2.7.2 | BSD-2-Clause | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/packager | 20.3.1 | BSD-2-Clause | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/universal | 3.0.6 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @electron/windows-sign | 2.1.0 | BSD-2-Clause | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/aix-ppc64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/android-arm | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/android-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/android-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/darwin-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/darwin-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/freebsd-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/freebsd-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-arm | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-ia32 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-loong64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-mips64el | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-ppc64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-riscv64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-s390x | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/linux-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/netbsd-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/netbsd-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/openbsd-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/openbsd-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/openharmony-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/sunos-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/win32-arm64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/win32-ia32 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @esbuild/win32-x64 | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @isaacs/nonrecursive-glob-match | 1.1.0 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @lezer/common | 1.5.7 | MIT | 渲染脚本 / PDF.js 资源 |
| @lezer/highlight | 1.2.5 | MIT | 渲染脚本 / PDF.js 资源 |
| @lezer/lr | 1.4.13 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @malept/cross-spawn-promise | 2.0.0 | Apache-2.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @marijn/find-cluster-break | 1.0.4 | MIT | 渲染脚本 / PDF.js 资源 |
| @napi-rs/canvas | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-android-arm64 | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-darwin-arm64 | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-darwin-x64 | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-arm-gnueabihf | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-arm64-gnu | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-arm64-musl | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-riscv64-gnu | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-x64-gnu | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-linux-x64-musl | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-win32-arm64-msvc | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @napi-rs/canvas-win32-x64-msvc | 1.2.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @types/node | 24.19.4 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| @xmldom/xmldom | 0.9.12 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| balanced-match | 4.0.4 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| base64-js | 1.5.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| brace-expansion | 5.1.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| codemirror | 6.0.2 | MIT | 渲染脚本 / PDF.js 资源 |
| commander | 9.5.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| crelt | 1.0.7 | MIT | 渲染脚本 / PDF.js 资源 |
| cross-spawn | 7.1.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| debug | 4.4.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| electron | 45.6.0 | MIT | 桌面运行时（另带原生组件声明） |
| env-paths | 3.0.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| err-code | 2.0.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| esbuild | 0.28.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| filename-reserved-regex | 3.0.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| filenamify | 6.0.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| flora-colossus | 3.0.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| galactus | 2.0.2 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| glob | 14.0.7 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| graceful-fs | 4.2.12 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| isbinaryfile | 4.0.10 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| isexe | 2.0.0 | ISC | 构建、类型或可选平台依赖；未打入渲染脚本 |
| junk | 4.0.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| lru-cache | 11.5.4 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| minimatch | 11.0.10 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| minipass | 7.1.3 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| ms | 2.1.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| path-key | 3.1.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| path-scurry | 3.0.3 | BlueOak-1.0.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| pdfjs-dist | 6.5.438 | Apache-2.0 | 渲染脚本 / PDF.js 资源 |
| pe-library | 1.0.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| plist | 3.1.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| postject | 1.0.0-alpha.6 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| progress | 2.0.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| promise-retry | 2.0.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| resedit | 2.0.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| retry | 0.12.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| semver | 7.8.6 | ISC | 构建、类型或可选平台依赖；未打入渲染脚本 |
| shebang-command | 2.0.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| shebang-regex | 3.0.0 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| style-mod | 4.1.5 | MIT | 渲染脚本 / PDF.js 资源 |
| sumchecker | 3.0.1 | Apache-2.0 | 构建、类型或可选平台依赖；未打入渲染脚本 |
| undici | 7.30.3 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| undici-types | 7.24.6 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| w3c-keyname | 2.2.8 | MIT | 渲染脚本 / PDF.js 资源 |
| which | 2.0.2 | ISC | 构建、类型或可选平台依赖；未打入渲染脚本 |
| xmlbuilder | 15.1.1 | MIT | 构建、类型或可选平台依赖；未打入渲染脚本 |
| yargs-parser | 22.0.0 | ISC | 构建、类型或可选平台依赖；未打入渲染脚本 |
