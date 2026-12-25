# frontend-design（个人定制版）

基于 Anthropic 的 `frontend-design` skill 定制的个人版本，用于 TRAE / Claude Code 等支持 Agent Skills 的环境。

## 与原版的差异

- 新增「个人规则」：
  - 禁止生成左侧强调边条 / 被圆角裁切出的「小尖尖月牙」贴边装饰；
  - 改造已有系统必须先对齐现有设计系统的字号、控件尺寸与间距，不能把局部界面放大成另一套风格；
  - 装饰克制、宁缺毋滥，表单界面以清晰顺手为先；
  - 交付前必须用真实浏览器在桌面/移动端验证；
  - 禁用中文衬线字体（宋体 / 明体 / Songti / SimSun 等），统一无衬线，层级靠字重、字号与字距；
  - 禁用米黄/纸质感底色与纸张颗粒纹理，背景用纯白或中性冷灰；
  - 动效要快：滚动渐显 150–200ms、位移 ≤10px，不做慢淡入与 stagger 排队。
- 原版通用设计指南保持不变。

## 使用

把 `SKILL.md` 与 `LICENSE.txt` 放进 `skills/frontend-design/` 即可。

## 许可证

沿用原版 Apache-2.0，见 `LICENSE.txt`。
