<div align="center">

# Claude Code WebFetch Network Troubleshooter

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.ai)
[![Version](https://img.shields.io/badge/Version-1.0.0-green)]()

**Diagnose and resolve WebFetch network failures in Claude Code**  
— Preflight blocking · GFW restrictions · Proxy misconfiguration —

[English](#english) · [中文](#chinese)

</div>

---

# English

## Overview

**WebFetch Network Troubleshooter** is an official-quality [Claude Code](https://claude.ai) skill that diagnoses why `WebFetch` is failing and applies the correct fix. It covers three distinct failure modes:

| Type | Symptom | Root Cause |
|------|---------|-----------|
| **A** | `Unable to verify if domain X is safe to fetch` | Preflight check blocked by network/firewall |
| **B** | `ECONNREFUSED` on foreign sites (Google, DDG, etc.) | GFW / corporate firewall |
| **C** | `ECONNREFUSED` + proxy software is running | Stale proxy port configuration |

## Quick Start

### 1. Enable the skill

```bash
# Clone the repo to your Claude Code skills directory
git clone https://github.com/Sorareneeee/claude-web-fetch-proxy-skill.git ~/.claude/skills/web-fetch-network-troubleshooter
```

Or install via ClawHub (coming soon).

### 2. Run the diagnosis

In Claude Code, the skill auto-triggers when WebFetch fails. Or invoke manually:

```
/web-fetch-network-troubleshooter
```

### 3. Most common fix (Type A)

Add to `~/.claude/settings.json`:

```json
{
  "skipWebFetchPreflight": true
}
```

This disables the security preflight check that many corporate/Chinese networks block. **No restart required.**

## ⚠️ Critical: Never Set Global Proxy

```powershell
# ❌ NEVER do this — it breaks Claude Code's own API connection
setx HTTP_PROXY "http://127.0.0.1:7890"
```

If you already did, clean up immediately:

```powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", $null, "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", $null, "User")
```

Restart your terminal. See [GitHub Issue #1](https://github.com/Sorareneeee/claude-web-fetch-proxy-skill/issues/1) for details.

## What Actually Works

| Scenario | Method | Status |
|----------|--------|--------|
| Chinese content search | `WebSearch` (built-in) | ✅ Recommended |
| English content search | `WebSearch` (built-in) | ✅ Recommended |
| Fetch Chinese websites | `WebFetch` + `skipWebFetchPreflight` | ✅ |
| Fetch foreign websites | `Bash` + `curl --proxy` | ✅ Bypasses tool limits |
| MCP sub-process proxy | `settings.json` → `env` field | ✅ MCP only, safe |

## File Structure

```
~/.claude/skills/web-fetch-network-troubleshooter/
├── SKILL.md          # Skill definition (loaded by Claude Code)
├── README.md         # This file
├── LICENSE           # MIT license
└── CHANGELOG.md      # Version history
```

---

# Chinese

## 概述

**WebFetch 网络诊断 Skill** 是一个生产级 [Claude Code](https://claude.ai) Skill，专门诊断 `WebFetch` 访问失败的原因并执行正确的修复方案。覆盖三种不同的故障类型：

| 类型 | 症状 | 根因 |
|------|------|------|
| **A** | `Unable to verify if domain X is safe to fetch` | 预检被网络/防火墙拦截 |
| **B** | `ECONNREFUSED`（境外网站） | GFW / 公司防火墙 |
| **C** | `ECONNREFUSED` + 代理软件在运行 | 代理端口配置过期 |

## 快速开始

### 1. 安装 Skill

```bash
git clone https://github.com/Sorareneeee/claude-web-fetch-proxy-skill.git ~/.claude/skills/web-fetch-network-troubleshooter
```

### 2. 运行诊断

在 Claude Code 中，当 WebFetch 失败时 Skill 会自动触发。也可以手动调用：

```
/web-fetch-network-troubleshooter
```

### 3. 最常见的修复（类型 A）

在 `~/.claude/settings.json` 中添加：

```json
{
  "skipWebFetchPreflight": true
}
```

这会关闭安全预检检查——大多数国内/企业网络都是被它拦的。**无需重启。**

## ⚠️ 警告：切勿设置全局代理变量

```powershell
# ❌ 绝对不要这样做——会导致 Claude Code 无法连接 API
setx HTTP_PROXY "http://127.0.0.1:7890"
```

如果不小心设了，立即清除：

```powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", $null, "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", $null, "User")
```

重启终端。详情参见 [Issue #1](https://github.com/Sorareneeee/claude-web-fetch-proxy-skill/issues/1)。

## 什么方式真正有效

| 场景 | 方式 | 状态 |
|------|------|------|
| 搜索中文内容 | `WebSearch`（内置） | ✅ 推荐 |
| 搜索英文内容 | `WebSearch`（内置） | ✅ 推荐 |
| 抓取国内网站 | `WebFetch` + `skipWebFetchPreflight` | ✅ |
| 抓取境外网站 | `Bash` + `curl --proxy` | ✅ 绕过工具限制 |
| MCP 子进程代理 | `settings.json` → `env` 字段 | ✅ 仅影响 MCP |

## 文件结构

```
~/.claude/skills/web-fetch-network-troubleshooter/
├── SKILL.md          # Skill 定义（Claude Code 加载）
├── README.md         # 本文件
├── LICENSE           # MIT 许可
└── CHANGELOG.md      # 版本历史
```

## 🔗 相关链接

- [GitHub 仓库](https://github.com/Sorareneeee/claude-web-fetch-proxy-skill)
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code MCP 配置](https://docs.anthropic.com/en/docs/claude-code/mcp)

---

<div align="center">
Made with ❤️ for the Claude Code community
</div>
