# AI Design Workflow Skills

**三个让 AI 设计产出"经得起验收"的工作流技能。**

AI 生成的界面有一个通病：概念图好看，落不了地——组件状态漏一半、还原稿是整张截图、验收没有标准。这三个技能各管一段路，把"好看"变成**能跑、可编辑、可维护**。

[什么时候用哪个](#-什么时候用哪个) · [快速上手](#-快速上手) · [三者怎么配合](#-三者怎么配合) · [使用原则](#-使用原则)

![类型](https://img.shields.io/badge/类型-Codex%20%2F%20Claude%20Skill-1677FF?style=flat-square)
![语言](https://img.shields.io/badge/语言-中文-E74C3C?style=flat-square)
![技能数](https://img.shields.io/badge/技能-3%20个-8A7BFF?style=flat-square)
![平台绑定](https://img.shields.io/badge/平台绑定-无-success?style=flat-square)
[![Stars](https://img.shields.io/github/stars/Cleo-liang/ai-design-workflow-skills?style=flat-square&color=F0A93B)](https://github.com/Cleo-liang/ai-design-workflow-skills/stargazers)

## 🎯 什么时候用哪个

**不只能做"大屏"**——三个技能各管设计落地的一段路，按手上的任务选：

| 你的任务 | 用哪个 | 产出 |
| --- | --- | --- |
| 做驾驶舱、监控页、数据分析屏、展厅 LED 大屏等**数据可视化界面** | 📊 [ai-dashboard-design](ai-dashboard-design/SKILL.md) | 指标口径表 → 信息架构 → 可运行页面 → （物理大屏）实屏验收 |
| 做管理系统/应用的**设计规范、组件库** | 🖥️ [software-ui-design-system](software-ui-design-system/SKILL.md) | 设计变量 token → 组件状态 → 页面模板 → 开发映射 |
| 手上有设计稿/截图/AI 概念图，**要转成真前端** | 🔄 [visual-to-code-handoff](visual-to-code-handoff/SKILL.md) | 资源授权清单 → 组件化代码 → 视觉对照 → 功能验证 |

三个技能的**共同底线**：产出必须是能运行、可编辑、可验收的——拒绝"整张截图铺页面"、假图表、漏状态的组件和"一比一还原"的空话。

每个技能还各有一句看家主张：

- 📊 大屏先回答"**观众 3 米外要读懂什么**"，再谈风格——FUI / HUD / 深蓝 / 写实 3D 都是选项，概念图不冒充数字孪生
- 🖥️ 组件状态从**真实业务流程**来（含加载/错误/空态/权限），用真实长度的数据检查密度与截断，走通一条完整任务链才算完成
- 🔄 mock 数据明确标记，不编造功能完成度，不用"一比一"形容尚未核对的效果

## 🚀 快速上手

**Codex / Claude Code**（支持 SKILL.md 的环境均可）：

```bash
git clone https://github.com/Cleo-liang/ai-design-workflow-skills.git <你的技能目录>/ai-design-workflow-skills
```

**Claude.ai**：将仓库下载为 ZIP 后在「设置 → 能力」中上传。

然后在任务中直接说（可直接复制）：

```text
$ai-dashboard-design
设计一块能源监控大屏：深色科技风，左侧指标+右侧资产健康，
中间 3D 园区可点击下钻，1920×1080，最终交付可运行页面并做实屏验收。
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
