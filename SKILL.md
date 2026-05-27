---
name: xiaohongshu-monitor
description: 小红书账号数据监控全流程：打开创作者平台→提取账号概览/内容分析/粉丝数据→截图→用数据分析专家提示词生成诊断报告→给出优化建议。当用户要求查看/监控/分析小红书账号数据表现，诊断内容问题，或定期巡检账号状态时应使用此skill。
agent_created: true
---

# 小红书账号数据监控

触发时机：用户要求查看/监控/分析小红书账号数据表现，诊断内容问题，或定期巡检账号状态。

## 本 Skill 文件清单

| 文件 | 用途 |
|------|------|
| `SKILL.md` | 主流程文档（本文件） |
| `references/小红书数据分析专家提示词.md` | 数据分析专家提示词（可独立优化） |

## 外部依赖

| 依赖 | 说明 |
|------|------|
| **web-access skill** | 浏览器 CDP 操作。必须先加载 `web-access`。 |
| 用户浏览器登录态 | 需要用户已在 Chrome/Edge 中登录小红书创作服务平台 |

## 核心原则

1. **先读数据再分析**：所有结论必须有平台真实数据支撑。
2. **流程与分析分离**：数据采集在主流程，分析逻辑在 `references/小红书数据分析专家提示词.md`。
3. **截图留底**：每个页面都截图保存，方便用户视觉查看。
4. **导航失败兜底**：SPA 路由跳转失败时，改用 `/navigate` 直接 URL 导航（见关键技术节）。

## 流程

### 第0步：加载依赖

加载 web-access skill，运行前置检查：

```bash
node "C:/Users/ZhuanZ（无密码）/.claude/skills/web-access/scripts/check-deps.mjs"
```

向用户展示 web-access 风险提示后继续。

### 第1步：打开首页 + 确认登录态

用 CDP Proxy 创建新 tab 打开首页：

```bash
curl -s -X POST --data-raw 'https://creator.xiaohongshu.com/new/home' http://localhost:3456/new
```

等待 3-5 秒，用 `/info` 确认 `ready: "complete"`。

用 `/eval` 检查登录：
```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.body.innerText.includes("创作服务平台")'
```

返回 `true` → 继续。返回 `false` → 提示用户登录。

截图首页：
```bash
curl -s "http://localhost:3456/screenshot?target=ID&file=02-过程文档/小红书数据监控/xhs_home.png"
```

提取首页概览数据（账号名/粉丝/近7日指标）：
```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.body.innerText.substring(0, 3000)'
```

### 第2步：账号概览

**导航方式：CDP `/navigate`（最可靠）**

```bash
curl -s -X POST --data-raw 'https://creator.xiaohongshu.com/statistics/account/v2' "http://localhost:3456/navigate?target=ID"
```

等待 3-5 秒，用 `/info` 确认 URL 包含 `statistics/account`。

**如果失败**（"页面不见了"）→ 先 `/back` 回到首页，再重试导航。

提取数据：
```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.body.innerText.substring(0, 5000)'
```

截图：
```bash
curl -s "http://localhost:3456/screenshot?target=ID&file=02-过程文档/小红书数据监控/xhs_account_overview.png"
```

### 第3步：内容分析

**导航方式：CDP `/navigate`（最可靠）**

```bash
curl -s -X POST --data-raw 'https://creator.xiaohongshu.com/statistics/data-analysis' "http://localhost:3456/navigate?target=ID"
```

等待 3-5 秒确认加载完成。

**如果导航失败** → 先 `/back` 回到首页，再用上述 URL 重试。

提取笔记数据：
```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.body.innerText.substring(0, 8000)'
```

截图：
```bash
curl -s "http://localhost:3456/screenshot?target=ID&file=02-过程文档/小红书数据监控/xhs_content_analysis.png"
```

### 第4步：粉丝数据

**导航方式：CDP `/navigate`（最可靠）**

```bash
curl -s -X POST --data-raw 'https://creator.xiaohongshu.com/statistics/fans-data' "http://localhost:3456/navigate?target=ID"
```

等待 3-5 秒确认加载完成。

提取：
```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.body.innerText.substring(0, 5000)'
```

截图：
```bash
curl -s "http://localhost:3456/screenshot?target=ID&file=02-过程文档/小红书数据监控/xhs_fans_data.png"
```

### 第5步：数据分析

读取 `references/小红书数据分析专家提示词.md`，按其中定义的框架对第2-4步采集的数据进行诊断，输出分析报告。

### 第6步：生成报告 + 交付

生成 Markdown 报告，包含：核心数据摘要表、问题诊断、优先级建议、截图附件。

保存到 `02-过程文档/小红书数据监控/小红书数据监控报告_YYYYMMDD.md`。

### 第7步：关闭 tab

```bash
curl -s "http://localhost:3456/close?target=ID"
```

## 关键技术

### 页面导航：CDP `/navigate` 优先（重要）

小红书创作平台是 Vue 3 SPA，之前用 `window.__router.push()` 做程序化跳转时，**出现了 URL 错误拼接的 bug**：

```
目标：/statistics/data-analysis
实际变成：/statistics/account/C:/Program%20Files/Git/statistics/data-analysis
```

**根因：** `router.push()` 在 CDP 环境下行为不确定——有时做绝对路径导航，有时把路径拼接到当前 URL 末尾。

**正确做法：** 统一使用 CDP Proxy 的 `/navigate` + POST body：

```bash
curl -s -X POST --data-raw '完整URL' "http://localhost:3456/navigate?target=ID"
```

| 页面 | 完整 URL |
|------|----------|
| 首页 | `https://creator.xiaohongshu.com/new/home` |
| 账号概览 | `https://creator.xiaohongshu.com/statistics/account/v2` |
| 内容分析 | `https://creator.xiaohongshu.com/statistics/data-analysis` |
| 粉丝数据 | `https://creator.xiaohongshu.com/statistics/fans-data` |

**导航失败兜底：** 如果 `/navigate` 返回"页面不见了"，先 `/back` 回到首页，再重试。

### 侧边栏菜单不可点击

菜单文字通过 CSS `content` 伪元素渲染，无法用文字匹配 DOM。不要用点击菜单的方式导航——直接用 URL 导航即可。

### 编码问题

Windows shell 中 curl 的 `--data-raw` 传中文易乱码。优先用 JS 字符串匹配，避免在 curl 参数中直接用中文。

## 规则

1. 每步必须先确认页面加载完成再提取数据。
2. 数据提取要完整，不能只取皮毛。
3. 分析必须基于 `references/小红书数据分析专家提示词.md`。
4. 分析提示词不准时，**优先改 references 文件**，不改主流程。
5. 完成后关闭 tab。
6. 截图和报告放在 `02-过程文档/小红书数据监控/` 下。
