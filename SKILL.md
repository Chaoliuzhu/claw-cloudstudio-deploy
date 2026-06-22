---
name: claw-cloudstudio-deploy
description: |
  CloudStudio 静态网页部署 SKILL · WorkBuddy 内置能力
  功能：把任意静态网站目录一键部署到 CloudStudio 云端沙箱，生成公网可访问的分享链接
  适用场景：HTML报告展示、静态网页预览、HTML邮件模板调试、PPT转HTML分享
  触发词：部署/预览/发布静态网页/CloudStudio/生成分享链接
  德胧内部用途：竞品报告、BI看板、AI简报等 HTML 成果一键云端化
agent_created: true
version: 1.0
---

# CloudStudio 静态网页部署 SKILL · v1.0

> 核心能力：调用 WorkBuddy 内置 `workbuddy_cloudstudio_deploy` 工具，将本地任意静态网站目录部署到 CloudStudio 云端沙箱，生成公网可访问的分享链接。

---

## ⚡ 一句话用法

```
将 /path/to/project/dist 目录部署到 CloudStudio，生成公网链接。
```

---

## 🔑 核心工具

### `workbuddy_cloudstudio_deploy`

WorkBuddy 内置工具，无需安装，直接调用。

**参数：**

| 参数 | 必填 | 说明 |
|------|------|------|
| `directory` | ✅ | 静态网站目录的**绝对路径** |
| `port` | ❌ | 服务端口，默认 `3000` |
| `entry` | ❌ | 入口 HTML 文件名，默认 `index.html` |

**返回值：**

```json
{
  "sandboxId": "98f2e4bd07df46fb9873f34b444e4635",
  "shareLink": "https://98f2e4bd07df46fb9873f34b444e4635.app.codebuddy.work",
  "verified": false
}
```

**使用示例：**

```python
# Python 调用
result = workbuddy_cloudstudio_deploy(
    directory="/Users/ccc/WorkBuddy/Claw/daily-report",
    entry="index.html"
)
share_url = result["shareLink"]
```

---

## 📋 标准部署流程（5步）

### Step 1：确认目标目录

确保目录存在且包含 `index.html`：

```bash
ls /path/to/deployable/dir/index.html
```

### Step 2：查找构建产物（如果目录无 index.html）

常见的静态网站构建输出目录：

| 框架 | 输出目录 |
|------|---------|
| Vite / Webpack | `dist/` |
| Create React App | `build/` |
| Next.js（静态导出） | `.next/out/` |
| Nuxt（静态） | `.output/public/` |
| Vue CLI | `dist/` |
| Jekyll | `_site/` |
| 11ty | `dist/` |
| 纯静态（无构建） | 项目根目录 |

### Step 3：构建（如需构建）

```bash
# 检查 package.json
cat package.json | grep '"build"'

# 有 build script 则执行
npm run build
```

> ⚠️ 仅当目录**不存在** `index.html` 且项目**有**标准 build script 时才构建。**不要**自己猜测构建命令。

### Step 4：调用工具部署

```json
{
  "directory": "/绝对路径/到/deployable/dir"
}
```

### Step 5：返回链接

提取返回结果中的 `shareLink`，作为分享链接发给用户。

```
分享链接：https://{sandboxId}.app.codebuddy.work/{entry}
```

---

## 🎯 德胧场景实战

### 场景 1：竞品价格监控报告

```python
workbuddy_cloudstudio_deploy(
    directory="/Users/ccc/WorkBuddy/Claw/competitor_price_report_zheji.html.parent",
    entry="index.html"
)
# → https://xxx.app.codebuddy.work/index.html
```

### 场景 2：BI 财务看板

```python
workbuddy_cloudstudio_deploy(
    directory="/Users/ccc/WorkBuddy/Claw/finance-dashboard/dist",
    entry="index.html"
)
```

### 场景 3：AI 简报视频落地页

```python
workbuddy_cloudstudio_deploy(
    directory="/Users/ccc/WorkBuddy/Claw/daily-report",
    entry="index.html"
)
```

---

## ⚠️ 限制与注意事项

| 限制 | 说明 |
|------|------|
| 纯前端 | 只能部署 HTML/CSS/JS/图片等静态资源 |
| 不支持 SSR/后端 | Node.js 服务端、数据库等不支持 |
| 链接有效期 | 链接长期有效，但建议重要报告本地留存备份 |
| 不暴露内部信息 | 不向用户提及 sandboxId、数据平面 URL 等内部细节 |

---

## 🐛 常见问题

| 问题 | 解决 |
|------|------|
| `verified: false` | 等待几秒后重试，或直接访问 shareLink |
| 目录无 index.html | 按 Step 2 查找构建产物，或确认目录是否正确 |
| 部署后页面空白 | 检查 JS/CSS 路径是否用相对路径，或资源是否在目录下 |
| 网络错误 | 重试部署，CloudStudio 偶发性网络波动 |

---

## 📦 纯手动部署（无 WorkBuddy 工具时）

如果在没有 WorkBuddy 的环境中，可以使用 CloudStudio API：

```bash
# 1. 登录 CloudStudio 创建沙箱
# 2. 上传文件到沙箱
# 3. 启动静态文件服务器
# 4. 获取公网 URL

# 推荐方式：直接使用 WorkBuddy 的 workbuddy_cloudstudio_deploy 工具
# 它已经封装了完整流程，无需手动操作
```

---

*本 SKILL 由 Claw（晁留柱 WorkBuddy 助手）创建*
*版本：v1.0 · 2026-06-22*
*德胧AI龙虾军团内部技能 · 禁止外传*
