---
title: 解决切换 Node 版本后全局 CLI 消失（proto + 统一 npm-global）
link: proto-unified-npm-global-directory
catalog: true
date: 2026-12-11 14:46:40
description: 使用 proto 替代 nvm 统一管理 Node / npm / pnpm / bun 版本，并将 npm 全局安装目录固定到 ~/.npm-global，彻底解决切换 Node 版本后全局 CLI 消失的问题。
cover: https://yukibloom-1379189818.cos.ap-hongkong.myqcloud.com/blog/cover/blog12.webp
tags:
  - Node.js
  - proto
  - npm
  - nvm
  - 开发环境
categories:
  - 笔记
---

## 1. 问题

使用 `nvm` 时，每个 Node 版本的全局包都装在各自目录（如 `~/.nvm/versions/node/v22.x/bin`）。在 Node 22 装了 `claude`、`codex` 等全局 CLI，切到 Node 24/26 后 `PATH` 变了，CLI 全部找不到，只能反复重装。

此外，`nvm` 无法管理 `pnpm` / `npm` / `bun` 版本，也不会在进项目时自动安装缺失的运行时版本。

## 2. 解决方案

将**运行时版本管理**与**全局 CLI 目录**解耦：

1. **用 `proto` 替代 `nvm`**：统一管理 Node、npm、pnpm、bun，自动识别 `.node-version`、`package.json`（`packageManager`）并按需自动下载。
2. **统一 `npm -g` 目录**：在 `~/.npmrc` 固定 `prefix=~/.npm-global`，并把 `~/.npm-global/bin` 加入 `PATH`。此后全局 CLI 与 Node 版本无关，切版本不再消失。

> 纯 JS/TS CLI 跨 Node 版本基本无缝；仅极少数带 C++ 原生模块的包跨大版本时可能需要重装。

## 3. 安装与配置（macOS / zsh）

### 安装 `proto` 并配置默认版本

```bash
curl -fsSL https://moonrepo.dev/install/proto.sh | bash
```

在 `~/.proto/.prototools` 开启缺失版本自动安装：

```toml
[settings]
auto-install = true
```

安装全局默认版本：

```bash
proto install node 24 --pin global
proto install npm bundled --pin global
proto install pnpm latest --pin global
```

### 统一 npm 全局目录

```bash
mkdir -p ~/.npm-global/bin
echo "prefix=$HOME/.npm-global" >> ~/.npmrc
```

### 更新 `~/.zshrc`

注释掉旧的 `nvm` 初始化脚本，在文件末尾添加：

```zsh
export PROTO_HOME="$HOME/.proto"
export PATH="$PROTO_HOME/shims:$PROTO_HOME/bin:$HOME/.npm-global/bin:$PATH"
```

### 验证

```bash
source ~/.zshrc
which node npm pnpm   # 应指向 ~/.proto/shims/...
npm prefix -g         # 应指向 ~/.npm-global
```

验证通过后重新 `npm i -g` 一次常用 CLI 即可永久通用。
