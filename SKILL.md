---
name: minimalistic-graphics
description: "极简黑白线稿动画：细线台阶一级级升起、小白点一级级跳上去，到顶后绕它画一圈轨道，再换成第二行短字；顶部一行安静的小写文字。用户说「极简线条动画」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# minimalistic-graphics（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「三步/五个台阶」这类极简概念镜头
- **用**：黑白高冷的品牌短片
- **不用**：彩色活泼风格
- **不用**：复杂信息图

## 怎么做

1. 把要讲的拆成 3–5 个台阶（每级一个短词）。
2. 照 template.html 改：台阶标签、顶部那行字、圆点轨迹。
3. 交付 HTML 页或录屏。

## 规则

- 每级一个词（≤6 字）。
- 全片只有黑、白和一个强调点。
