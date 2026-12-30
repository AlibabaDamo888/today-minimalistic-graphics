# today-minimalistic-graphics

```yaml
skill: minimalistic-graphics
repo: https://github.com/AlibabaDamo888/today-minimalistic-graphics
for: Today (todayai.cn) local skill
category: video
what: "极简黑白线稿动画：细线台阶一级级升起、小白点一级级跳上去，到顶后绕它画一圈轨道，再换成第二行短字；顶部一行安静的小写文字。"
use_when:
  - "「三步/五个台阶」这类极简概念镜头"
  - "黑白高冷的品牌短片"
not_for:
  - "彩色活泼风格"
  - "复杂信息图"
triggers:
  - "极简线条动画"
  - "台阶动画"
  - "黑白线稿动效"
skill_path: ~/.today/skills/user/minimalistic-graphics/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-minimalistic-graphics.git ~/.today/skills/user/minimalistic-graphics
commands:
  - "读 references/upstream-skill.md 的完整流程（artemnovitckii/claude-animation-skills）"
input: "3–5 个层级/步骤的短词"
output: "极简线稿动画页"
runtime: "纯提示词 + HTML 模板；上游 build.py 需 kit"
upstream: https://github.com/artemnovitckii/claude-animation-skills
upstream_stars: "4,229"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)（2026-12-28：4,229 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-minimalistic-graphics.git ~/.today/skills/user/minimalistic-graphics
```

说「做一段极简线稿动画：选品→打磨→上架→复盘」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词；template.html 已附；build.py 需 kit 未实测。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/build.py
references/template.html
references/upstream-skill.md
```

## 致谢

- 上游：[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)

## 许可证

MIT，见 `LICENSE`。
