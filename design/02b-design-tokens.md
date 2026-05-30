# 设计落地 · design tokens（缝二）

> 从 awesome 的 Supabase 参照稿抽取的真实 tokens，已落进 index.html 的 `:root`。供阶段二 cto 接 Supabase 时复用。

## Tokens（来自 design.supabase.html）
| 用途 | 值 |
|---|---|
| 背景 bg | #1c1c1c |
| 面板 panel | #181818 |
| 卡面 surface | #202020 |
| 边框 border | #2e2e2e |
| 正文 text | #ededed |
| 次要 muted | #a0a0a0 |
| 强调绿 green | #3ecf8e（hover #4ade9a，绿底黑字 #06231a）|
| 圆角 | 6px（卡片 10px）|
| 正文字体 | Inter |
| 等宽字体 | IBM Plex Mono |
| 辅助色 | amber #f5a623（冲突徽标）、red #f56565 |

## 页面 → 组件映射
- 本周（主屏）：观点卡（命题+徽标+来源+反应区）、反应chip、自由输入
- 脉络：时间线 thread + 节点
- 投喂：链接输入 + 列表
- 我的视角：标签选择（关注角度 + 推送时间）

## 阶段说明
- **阶段一（已完成）**：单文件 HTML + localStorage，数据存浏览器本地，可真点真反应。
- **阶段二（待 cto）**：接 Supabase（云数据库），数据存牢、多设备同步、为推送铺路。技术栈、表结构由 cto 第④步定。
