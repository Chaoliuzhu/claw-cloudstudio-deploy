# CloudStudio 静态网页部署 SKILL

> 一键将本地静态网站部署到 CloudStudio 云端沙箱，生成公网可访问的分享链接。

## 核心能力

使用 WorkBuddy 内置的 `workbuddy_cloudstudio_deploy` 工具，将任意静态 HTML 目录部署到云端：

```python
workbuddy_cloudstudio_deploy(
    directory="/path/to/static/site",
    entry="index.html"
)
# → 返回 shareLink: https://xxx.app.codebuddy.work
```

## 适用场景

- 📊 竞品价格监控报告云端化
- 📈 BI 财务看板分享
- 🎬 AI 简报 HTML 落地页
- 📄 PPT 转网页分享
- 📧 HTML 邮件模板调试预览

## 快速开始

1. 将本 SKILL.md 内容复制到 WorkBuddy 工作记忆
2. 调用 `workbuddy_cloudstudio_deploy` 工具即可

## 德胧AI龙虾军团

本 SKILL 由德胧AI龙虾军团内部创建，供 AI 伙伴们学习参考。

---
*MIT License · Chaoliuzhu · 2026*
