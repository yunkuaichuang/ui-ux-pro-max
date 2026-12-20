---
name: ui-ux-pro-max
description: UI/UX design intelligence with a searchable local database. Use when building UI/UX, designing a design system, choosing a style, color palette or font pairing, prototyping a screen or flow, or reviewing UX. Contains searchable styles, color palettes, font pairings, UX guidelines and chart types across web stacks. Generates a design system first, then builds against it, and can persist it as MASTER.md for reuse.
---

# UI UX Pro Max

Adapted from `nextlevelbuilder/ui-ux-pro-max-skill` (MIT). This repository ships the skill instructions (`SKILL.md`). If you also have a searchable local design database (styles, palettes, font pairings, UX guidelines, chart types), query it with the commands below, where `<skill>` is that database's folder; otherwise apply the same steps manually and record the result as `MASTER.md`.

## 什么时候用

- 新页面、新项目、新界面：先生成设计系统，再写代码（必须，不可跳过）。
- 选风格、配色、字体搭配、图表类型、交互规范时：先查库，不要凭印象编。
- 做落地页、仪表盘、产品界面、表单、导航时：查对应领域的规则。
- 做无障碍、触控、响应式时：按库里的优先级来，不要只凭感觉。

不要用它来定“这个产品应该长什么样”的大方向——方向先由
a direction-setting skill (for example design-taste-frontend or frontend-design)定，本技能负责把方向
落成可执行的系统和规范。

## 怎么用（本地搜索，命令都在下面）

下面命令里的 `<skill>` 指你本地设计数据库所在文件夹（如有）。
在项目根目录执行，设计系统文件会落在项目里。

### 1. 先生成设计系统（新页面/新项目必须做）
```
python3 <skill>/scripts/search.py "<产品类型> <行业> <关键词>" --design-system -p "<项目名>"
```
例如工具站落地页：
```
python3 <skill>/scripts/search.py "tool website landing page" --design-system -p "my-project"
```
返回内容包括：版式模式、风格、配色（含色值和 token 名）、字体搭配、
动效、要避开的反模式、交付前检查清单。先把这份结果读完，再写代码，
不要只挑颜色就动手。

三个旋钮只在 `--design-system` 时用，1–10：
```
--variance 8 --motion 6 --density 4
```
含义与方向技能的三个旋钮一致：版式变化度、动效强度、
视觉密度。两个技能混用时，旋钮数值要保持一致，不要各定各的。

### 2. 单项查询（已有方向，只补某一项时）
```
python3 <skill>/scripts/search.py "<关键词>" --domain <领域> --stack <技术栈> --max-results 5
```
领域（--domain）：style、color、chart、landing、product、ux、typography、
icons、gsap、react、web、google-fonts。
技术栈（--stack）：react、nextjs、vue、svelte、astro、html-tailwind、
shadcn、flutter、react-native 等。做工具站、落地页时常用 html-tailwind
或项目实际用的栈，不要选一个没在用的栈来套规范。

### 3. 存下来复用（Master + Overrides 模式）
```
python3 <skill>/scripts/search.py "<产品类型> <行业> <关键词>" --design-system --persist -p "<项目名>" --output-dir "<项目根目录>"
```
这会在项目里生成 `design-system/<项目>/MASTER.md`，以后每次改这个项目
先读 MASTER.md，不要重新生成一套新的。某个页面要特殊处理时，
用 `--page "<页面名>"` 再生成该页的 override 文件，不要直接改 MASTER.md。
MASTER.md 已存在时默认不覆盖，加 `--force` 才会覆盖——覆盖前要先问用户。

## 优先级顺序（有冲突时按这个顺序判）
1. 无障碍：对比度、键盘操作、可访问名称、标题顺序。
2. 触控与交互：44px 点击区、可见反馈、核心操作不能只靠悬停。
3. 性能、风格选择、版式与响应式、字体与颜色、动效、表单与反馈、导航、图表。
也就是说：好看不能压过“点得到、看得清、键盘能用”。

## 组合用法（和另外两个技能的分工）

- **定方向**：a direction-setting skill (for example design-taste-frontend or frontend-design)先定方向和旋钮。
- **落系统**：本技能按方向生成设计系统、补组件、交互、响应式、图表、
  无障碍规范，存成 MASTER.md。
- **最后检查**：a review skill (for example impeccable) 做 audit / critique / polish，只修细节，
  不再推翻方向和系统。
- 三个技能不要同时调用：方向 → 系统 → 检查，分阶段用。

## 注意事项
- 库里的数据是参考，不是“用了就自动好用”：最终效果还取决于
  实际代码、真实内容和发布尺寸下的截图检查，生成系统后仍要跑
  impeccable 的检查。
- 不要把库里的风格名、配色名直接当成品牌名用；品牌名、产品名
  以用户定的为准。
- 本技能不负责后端逻辑、非界面任务；桌面 Tk 界面不是网页，
  库里的网页组件、响应式规则不能直接套用，只能借鉴优先级和
  无障碍、触控的思路。
