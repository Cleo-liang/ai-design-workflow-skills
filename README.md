# AI Design Workflow Skills

> 三个让 AI 设计**落地可验收**的中文技能：数据大屏、软件 UI 设计系统、设计稿转代码。
> 不绑定生图平台 / 模型 / Figma / 前端框架——产出的是能跑的页面和可维护的规范，不是一沓好看的假图。

![类型](https://img.shields.io/badge/类型-Codex%20%2F%20Claude%20Skill-1677FF?style=flat-square)
![语言](https://img.shields.io/badge/语言-中文-E74C3C?style=flat-square)
![技能数](https://img.shields.io/badge/技能-3%20个-8A7BFF?style=flat-square)
![平台绑定](https://img.shields.io/badge/平台绑定-无-success?style=flat-square)
[![Stars](https://img.shields.io/github/stars/Cleo-liang/ai-design-workflow-skills?style=flat-square&color=F0A93B)](https://github.com/Cleo-liang/ai-design-workflow-skills/stargazers)

## 🧭 三个技能

### 📊 [ai-dashboard-design](ai-dashboard-design/SKILL.md) — 数据可视化大屏

适合：监控大屏、展厅总览、需要空间主视觉（3D/地图）的界面。
产出：**指标口径表 → 信息架构 → 视觉方案 → 可运行大屏 → 实屏验收**。
亮点：先回答"这块屏要让观众 3 米外读懂什么"，再谈风格；FUI / HUD / 深蓝 / 写实 3D 都可选，概念图不冒充数字孪生。

### 🖥️ [software-ui-design-system](software-ui-design-system/SKILL.md) — 软件 UI 设计规范

适合：PC 管理系统、移动应用、跨页面设计规范与组件库。
产出：**设计变量（token）→ 组件状态 → 页面模板 → 交互与开发规范**。
亮点：从真实流程建组件状态（含加载/错误/空态/权限），用真实长度的数据检查密度与截断，走通一条完整任务链才算完成。

### 🔄 [visual-to-code-handoff](visual-to-code-handoff/SKILL.md) — 设计稿转代码

适合：把 AI 概念图、截图或 Figma 稿实现为可维护前端。
产出：**资源与授权清单 → 组件化代码 → 视觉对照 → 功能验证**。
亮点：拒绝"整张截图铺页面 + 假图表"的伪还原；mock 数据明确标记，不用"一比一"形容未核对的效果。

## 🚀 快速上手

```bash
# 克隆到你的技能目录（Codex / Claude Code 等支持 SKILL.md 的环境）
git clone https://github.com/Cleo-liang/ai-design-workflow-skills.git <你的技能目录>/ai-design-workflow-skills
```

然后在任务中直接说（可直接复制）：

```text
$ai-dashboard-design
为一个园区微电网监控设计 1920×1080 大屏：深色科技风，左侧指标+右侧资产健康，
中间 3D 园区可点击下钻，最终交付可运行页面并做实屏验收。
```

```text
$software-ui-design-system
给我们内部管理系统建一套设计规范：先盘点现有页面提炼规则，
输出 token、核心组件状态表和列表/详情/表单三个页面模板。
```

```text
$visual-to-code-handoff
把这张设计稿转成 Vue3 页面：沿用现有组件库，概念图里的装饰元素单独重建，
交付后逐区对照截图。
```

## 🔍 三者怎么配合

```mermaid
flowchart LR
    A[设计稿 / 概念图] -->|visual-to-code-handoff| C[可运行前端]
    B[业务需求] -->|software-ui-design-system| C
    B -->|ai-dashboard-design| D[数据大屏]
    C --> E[验收: 截图对照 · 交互走查 · 状态覆盖]
    D --> E
```

## 💡 使用原则

- 设计方向由**业务场景和现有素材**决定，交付时明确区分概念图、可编辑设计稿、可运行页面与真实数据接入
- 已有项目优先沿用**自己的技术栈和设计系统**；本仓库只提供工作流程和检查项
- 概念图生成的文字、数值、图标可能失真——业务内容必须另行核实

## 📄 许可

个人学习与团队内部使用免费；商用、转载请联系作者。
© 2026 [Cleo-liang](https://github.com/Cleo-liang)
