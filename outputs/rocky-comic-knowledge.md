# Rocky Comic — Project Knowledge

> 《挽救计划》Rocky 的 3D 互动漫画书，18 页手绘水彩风插图 + CSS 3D 翻书效果。

## Quick Facts

| Metric | Value |
|---|---|
| What | AI 生成插图 + 3D 翻书交互的 Rocky 同人漫画 |
| Built by | yangyihan with Claude Code + Renoise CLI (Gemini) |
| Timeline | 2026-04-02 (1 天) |
| Commits | 2 |
| Tech stack | 纯 HTML + CSS 3D Transforms + Vanilla JS |
| Monthly cost | $0 (Cloudflare / EdgeSpark 免费) |
| Repo | github.com/Younginspace/rocky-comic |

## The Problem

Hail Mary Chat 项目做了跟 Rocky 打电话的体验，但 Rocky 这个角色本身需要更完整的视觉呈现。想为 Rocky 做一本同人漫画——讲述任务结束后，Rocky 回到 40 Eridani，收到来自地球的一通电话。

核心挑战：怎么用 AI 画出风格一致的漫画？Rocky 是个五肢、三手指的外星人，细节必须准确。

## Key Decisions

### Decision: Renoise CLI + Gemini 生图管线
- **Context**: 需要 18 页风格统一的漫画插图
- **Chosen**: 先用别人手绘的 Rocky 做 IP 参考，声明"简约手绘水彩风"，详细描述五肢、三手指等角色特征，然后用 Renoise CLI 调用 Gemini 批量生图
- **Why**: Gemini 对角色特征的遵循度较好，Renoise CLI 可以批量管理生图任务

### Decision: 先 Plan 分镜，再生图，再做交互
- **Context**: 18 页的故事需要有节奏
- **Chosen**: 三步走——故事分镜 → AI 生图 → 3D 翻书效果
- **Why**: 分镜决定了哪些画面需要特写、哪些需要全景，这些信息是生图 prompt 的基础

### Decision: CSS 3D 翻书替代 Canvas/WebGL
- **Context**: 需要逼真的翻页效果
- **Chosen**: CSS `transform-style: preserve-3d` + `rotateY(-180deg)` + `backface-visibility: hidden`
- **Why**: 纯 CSS 方案轻量、无依赖，翻页动画靠 `transition` 就够了，不需要引入 Three.js

### Decision: 桌面翻书 vs 移动端滑动
- **Context**: 翻书交互在触屏上不好操作
- **Chosen**: 桌面端 3D 翻书（perspective: 2200px），移动端改为滑动 + 模拟卷页阴影
- **Why**: 两种设备的交互范式不同，强行统一会让两边都不好用

## Architecture

### Tech Stack
| Layer | Choice | Why |
|---|---|---|
| 插图生成 | Renoise CLI + Gemini | 批量生图 + 角色一致性 |
| IP 参考 | 手绘 Rocky 参考图 | 确保五肢三指等细节准确 |
| 前端 | 纯 HTML + CSS + JS | 零依赖，一个文件搞定 |
| 3D 翻书 | CSS preserve-3d | 轻量级翻页效果 |
| 部署 | Cloudflare / EdgeSpark | 免费静态托管 |

### System Design

```
rocky-comic/
  ├── index.html          # = comic_book.html (主入口，3D 翻书版)
  ├── comic.html           # 早期版本（滚动浏览式）
  ├── comic_book.html      # 最终版（3D 翻书）
  └── final_p01~18.png     # 18 页漫画插图
```

**单文件架构**: 所有 CSS + JS 内联在 HTML 中，零外部依赖。图片通过相对路径 `<img src="final_p01.png">` 引用。

### 翻书交互

**桌面端**: CSS 3D perspective (2200px)
- 点击页面右半部分 → 翻到下一页（`rotateY(-180deg)`）
- 点击页面左半部分 → 翻回上一页
- `transform-origin: left center` → 模拟真实书脊
- 书打开时整体右移 `translateX(50%)` → 模拟打开书的视觉偏移

**移动端**: 滑动 + clip-path 卷页
- 左滑 → 下一页，右滑 → 上一页
- `clip-path: inset()` 动态裁剪模拟翻页进度
- 叠加 curl-back、fold-shadow、edge-shadow、highlight 4 层阴影模拟纸张质感
- 顶部 3px 进度条

## Development Timeline

| 日期 | 里程碑 | 说明 |
|---|---|---|
| 2026-04-02 | 全部完成 | 从分镜到生图到翻书交互，一天内完成 |

## How Builder & AI Collaborated

### 工作流
1. **IP 设定**: 提供手绘 Rocky 参考图，详细描述角色特征（五肢、三手指、简约手绘水彩风）
2. **分镜规划**: 规划 18 页故事节奏——开场全景、角色特写、情感高潮、结尾
3. **批量生图**: 用 Renoise CLI 调 Gemini，每页一个 prompt，统一风格约束
4. **前端开发**: Claude Code 写 3D 翻书 HTML，迭代移动端适配
5. **两个版本**: 先做了滚动浏览版 (comic.html)，再做 3D 翻书版 (comic_book.html)

## Pitfalls & Solutions

### Pitfall: AI 生图角色一致性
- **Symptom**: 不同页面的 Rocky 外观不统一（肢体数量、手指数量可能出错）
- **Fix**: 每次生图 prompt 都附上 IP 参考图 + 明确的角色约束描述
- **Prevention**: 建立角色 IP sheet，每次调用都带上

### Pitfall: 移动端翻书交互
- **Symptom**: CSS 3D 翻书在触屏上无法点击翻页，体验很差
- **Fix**: 移动端完全重写为 swipe + clip-path 滑动翻页
- **Prevention**: 翻书类交互从一开始就要分桌面/移动两套方案

## Build Guide (For Someone Starting Fresh)

### Prerequisites
- Renoise CLI（或其他 AI 生图工具）
- 一张角色参考图（越详细越好）
- 故事分镜大纲

### Recommended Build Order
1. **角色 IP 设定**: 画或找一张参考图，写明角色特征
2. **故事分镜**: 规划页数和每页内容（特写/全景/对话）
3. **批量生图**: 用统一风格 prompt 生成所有页面
4. **滚动版 HTML**: 先做最简单的上下滚动浏览版
5. **3D 翻书版**: CSS preserve-3d + rotateY 翻页
6. **移动端适配**: swipe 滑动 + 卷页阴影效果

## Lessons Learned

### On Product
- 漫画是 IP 最自然的呈现方式之一——比视频轻量，比文字有表现力
- 18 页是个好长度：够讲一个完整小故事，不至于让人失去耐心
- 双语旁白（中 + 英）大幅扩展受众面

### On Vibe Coding
- **有想法就要做** —— 从有念头到完成只花了一天
- 单文件 HTML 是原型最快的形态——零构建、零依赖、直接浏览器打开
- AI 生图的关键不是 prompt engineering，而是 IP 约束——给一张参考图胜过写一百个词

### On Technical Choices
- CSS 3D 翻书效果比想象中简单：`preserve-3d` + `rotateY` + `backface-visibility` 三个属性搞定
- 桌面/移动端翻书必须分开实现，不要试图用一套代码兼容
- 纸张质感靠多层阴影叠加：fold-shadow + edge-shadow + curl-back + highlight 四层
