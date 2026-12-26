<p align="center"><img src="icons/logo.svg" alt="whytab Logo" width="72"></p>

<h1 align="center">whytab</h1>

<p align="center">
<img src="https://img.shields.io/badge/Chromium-Manifest%20V3-blue" alt="Chromium Manifest V3">
<img src="https://img.shields.io/badge/storage-local%20only-green" alt="Local storage only">
</p>

<p align="center">本地优先的 Chromium 个人新标签页扩展：文件夹整理、搜索、随手收藏与外观定制。</p>

## 功能特性

- **常用与目录管理**：按文件夹组织书签，常用区与目录入口共享同一份数据；回收站支持按操作批次恢复并保留子目录。
- **站内与网页搜索**：在主页直接检索本地书签或发起网页搜索，按需启用搜索联想（默认关闭）。
- **随手收藏弹窗**：点击工具栏扩展图标即可收藏当前 `http(s)` 页面，同一网址自动更新已有条目。
- **书签导入与外观定制**：只读导入浏览器书签并保留层级；支持预览外观与使用本地背景图（取消或按 `Esc` 放弃未保存修改）。
- **本地优先与安全边界**：数据仅保存在当前浏览器配置的 `chrome.storage.local`，后台串行写入防止多页面覆盖，不上传背景图，不加载远程 JavaScript。

## 安装与使用

本扩展采用本地构建后以「已解压的扩展程序」方式加载到 Chromium / Chrome（构建时会自动从 `icons/logo.svg` 生成所需尺寸的 PNG 图标到 `dist/`）：

```sh
npm ci
npm run build
```

1. 打开 `chrome://extensions`，开启右上角**开发者模式**。
2. 点击**加载已解压的扩展程序**，选择本仓库生成的 `dist/` 目录。
3. 打开新标签页即可使用；点击扩展图标可打开收藏弹窗。

## 权限说明

- **默认权限**：`tabs`（读取当前标签页用于收藏弹窗与新标签页启动修复）、`storage`（本地保存数据）、`search`（调用浏览器默认搜索引擎）。
- **可选权限（按操作按需申请）**：`bookmarks`（仅在导入浏览器书签时申请）、`https://suggestqueries.google.com/*`（仅在主动开启搜索联想时申请）。

## 本地开发

```sh
npm run dev           # 启动本地预览（HTML 预览使用独立 localStorage，不模拟扩展 API）
npm run check         # 静态检查（lint + typecheck + 格式校验）
npm test              # 运行单元测试
npm run build         # 类型检查并构建扩展到 dist/
npm run test:browser  # 构建后运行无头浏览器扩展测试（需 agent-browser 与 Chrome for Testing）
hk check --all        # 运行仓库全量检查
```

详细的设计边界、存储约束与测试说明见 [AGENTS.md](AGENTS.md)。

## 致谢

- 界面图标使用 [Lucide](https://lucide.dev/)，许可说明见 [LICENSE-lucide.txt](LICENSE-lucide.txt)。
