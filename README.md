# 轻记工具箱

轻记工具箱是一个基于 Electron、Vue 3 和 TypeScript 构建的本地桌面工具箱，面向 Windows 优先场景。它把本地记事本、动态验证码、格式转换和常用开发辅助工具整合到一个轻量应用里，支持托盘常驻、三端打包和自动更新。

## 当前功能

- 本地记事本：SQLite 存储、自动保存、标签、导出
- 二次验证码：TOTP 管理、复制验证码、备份导入导出
- 数据转换：时间戳、JSON / PHP 数组、JSON 格式化、Base64、URL
- 开发辅助：正则测试、哈希校验、文本统计
- 常用工具：单位换算、颜色转换
- 桌面能力：托盘菜单、窗口隐藏/恢复、Windows 安装包、三端 CI 打包、自动更新

## 下载安装

安装包发布在 [GitHub Releases](https://github.com/sanzhangshitou/quick-notes-kit/releases)，当前最新版本：[v1.0.7](https://github.com/sanzhangshitou/quick-notes-kit/releases/tag/v1.0.7)。

- Windows：下载 `quick-notes-kit-1.0.7-setup.exe`
- macOS（arm64）：下载 `quick-notes-kit-1.0.7.dmg` 或 `quick-notes-kit-1.0.7-arm64-mac.zip`（CI 构建未签名）
- Linux：下载 `quick-notes-kit-1.0.7.AppImage` 或 `quick-notes-kit_1.0.7_amd64.deb`

macOS 首次打开未签名应用时，可能需要在“系统设置 → 隐私与安全性”中允许运行，或右键选择“打开”。

## 技术栈

- Electron 39
- Vue 3
- TypeScript
- Vite / electron-vite
- electron-builder
- electron-updater
- ESLint + Prettier
- GitHub Actions

## 环境要求

- Node.js >= 22.12.0
- pnpm 10.x
- 打包各平台安装包时，建议在对应操作系统上执行；CI 已覆盖 Windows、macOS 和 Linux

## 目录结构

```text
.github/workflows/              GitHub Actions 发布工作流
src/
  main/                         主进程、托盘、自动更新、IPC、SQLite
  preload/                      安全桥接 API 与类型声明
  renderer/
    src/
      components/tools/         各个工具页面
      data/                     工具元数据
      views/                    页面容器组件
      assets/                   全局样式
      App.vue                   首页与功能页入口
build/                          各平台打包图标资源
resources/                      运行时资源，如托盘图标
out/                            electron-vite 构建输出
dist/                           electron-builder 安装包产物
```

## 开发命令

```bash
pnpm install        # 安装依赖
pnpm dev            # 启动开发环境
pnpm start          # 预览构建结果
pnpm format         # Prettier 格式化
pnpm format:check   # 检查格式
pnpm lint           # ESLint 校验
pnpm lint:fix       # 自动修复 ESLint 问题
pnpm typecheck      # TypeScript 校验
pnpm build          # 类型检查并构建生产包
pnpm build:unpack   # 生成未压缩的应用目录
pnpm build:win      # 生成 Windows 安装包
pnpm build:mac      # 生成 macOS 安装包
pnpm build:linux    # 生成 Linux 安装包（AppImage / snap / deb）
```

提交前建议至少执行：

```bash
pnpm format:check
pnpm lint
pnpm build
```

## 发布流程

### GitHub Release（推荐，标签触发）

推送 `v` 前缀标签后，[release.yml](.github/workflows/release.yml) 会并行构建三端产物，并统一发布到同一个 GitHub Release，Release Notes 自动生成。

1. 修改 `package.json` 中的 `version`，例如 `1.0.7`
2. 提交并推送代码到 `master`
3. 创建并推送与版本一致的标签：

```bash
git tag v1.0.7
git push origin v1.0.7
```

CI 产物：

- Windows：NSIS `.exe`、`.blockmap`、`latest.yml`
- macOS：`.dmg`、`.zip`（未签名）
- Linux：`.AppImage`、`.deb`（CI 不构建 snap）

注意事项：

- 只有 `v` 前缀标签会触发，例如 `v1.0.7`；不要使用 `1.0.7`
- 标签必须与 `package.json` 的 `version` 一致，安装包版本取自 `package.json`
- 同一版本只推一次标签，避免重复触发、重复发布

### 应用内自动更新（阿里云 OSS）

`electron-updater` 的更新源仍是阿里云 OSS，与 GitHub Release 相互独立：

`https://qigede.oss-cn-shenzhen.aliyuncs.com/auto-updates`

发布 Windows 自动更新时：

1. 修改 `package.json` 中的 `version`
2. 执行 `pnpm build:win`
3. 上传 `dist/` 中的这三个文件到 OSS 前缀目录：
   - `latest.yml`
   - `quick-notes-kit-x.y.z-setup.exe`
   - `quick-notes-kit-x.y.z-setup.exe.blockmap`
4. 建议最后再上传 `latest.yml`，避免客户端先读到新版本描述但安装包尚未就绪

> GitHub Release 只用于分发安装包，不会改变应用内自动更新源。两者都需要发布时，请分别执行上面的流程。

## 本地数据与安全

- 记事本和 TOTP 数据保存在 Electron `userData` 目录
- 常见文件为 `notes.sqlite` 和 `totp.sqlite`
- TOTP 导入时会自动忽略重复账户
- 当前密钥为本地存储，未额外加密，不要提交真实数据或备份文件

## 开发约定

- 系统能力、数据库和 IPC 放在 `src/main/`
- 渲染进程只通过 `src/preload/` 暴露的 API 与主进程交互
- 新工具页面放在 `src/renderer/src/components/tools/`
- 需要文件系统、托盘、自动更新或 SQLite 时，再进入主进程实现
- 渲染层工具组件通过异步组件按需加载，新增工具时同步更新 `App.vue` 的组件映射和 `data/tools.ts`

## 常见问题

### 首页版本号或更新提示不对

版本号和更新状态来自主进程。如果你刚修改版本或更新配置，先重新执行 `pnpm build` 或重新打包测试。

### Windows 图标没有立即更新

Windows 可能缓存旧图标。关闭应用、取消固定任务栏图标后重新启动，通常就会刷新。

### macOS 提示“无法验证开发者”

CI 构建未进行代码签名和公证。可以在“系统设置 → 隐私与安全性”中允许运行，或右键应用选择“打开”。正式分发时可在仓库 Secrets 中配置 `CSC_LINK`、`CSC_KEY_PASSWORD` 和公证相关配置。

### GitHub Release 的安装包会自动更新吗

不会。应用内自动更新目前只走阿里云 OSS 的 Windows NSIS 通道；从 GitHub Release 下载新版本后需要手动安装。

### 为什么 CI 没有构建 snap

GitHub Actions 运行器默认没有 `snapcraft`，因此 CI 只构建 AppImage 和 deb。需要 snap 时，在本机安装 `snapcraft` 后执行 `pnpm build:linux`。

### 目前有自动化测试吗

当前没有独立测试框架，主要依赖 `pnpm format:check`、`pnpm lint`、`pnpm typecheck` 和 `pnpm build` 做校验。

## 许可证

本项目基于 Apache License 2.0 发布，详见 [LICENSE](LICENSE)。
