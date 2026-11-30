---
title: AI规则
nav:
  title: 开始
  order: 1
group:
  title: 指南
  order: 1
order: 2
---

# AI规则

把这份规则和需求、目标页面或已有 Demo 一起交给 AI。

<a class="ai-rules-download" href="/ai-rules.md" download="江南布衣供应链设计系统-AI规则.md">下载 江南布衣供应链设计系统-AI规则.md</a>

## 先明确任务

- 根据需求写清页面要解决的问题、谁会使用、先看什么、能做什么。改已有页面时，以当前任务和最新版 Demo 为先，保留已确认的业务行为。
- 业务名称、字段、取值、权限、状态与跳转来自需求资料。演示使用合成数据，区分已确认行为与演示假设。缺少依据且影响流程时，列出问题供确认。

## 设计与实现

- 先在[组件文档](https://supply-chain-pds.zjhyydg.com/components/button/)找相同职责、结构与状态，再组合页面。完全复用时直接沿用；部分复用只说明差异；新组合要说清触发位置、状态和结果。
- [颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/)、[排版](https://supply-chain-pds.zjhyydg.com/foundation/typography/)和[间距](https://supply-chain-pds.zjhyydg.com/foundation/spacing/)按语义选 Token。工作台的暖灰背景、无描边业务卡、共享四等份栅格和数据层级见[工作台规范](https://supply-chain-pds.zjhyydg.com/foundation/workbench/)。
- 页面使用易读的中文和明确的动作名称。先调整分组、宽度和换行；需要截断时让用户能按需看全文。短说明按[提示规则](https://supply-chain-pds.zjhyydg.com/components/tooltip/#选择提示方式)组织，必须提前知道的内容就近展示。

## 做出能操作的 Demo

- 真正实现任务涉及的筛选、清除、排序、分页、跳转、编辑或状态切换。把静态数据和可操作入口分清，检查点击区及相邻留白。
- 表格对齐与横滚按 [Table](https://supply-chain-pds.zjhyydg.com/components/table/)；明细弹窗、行操作和跟进编辑按[明细与异常跟进](https://supply-chain-pds.zjhyydg.com/patterns/workbench-details/)。
- 按场景提供禁用、加载、空数据、无搜索结果或错误。为实际入口保留[键盘焦点](https://supply-chain-pds.zjhyydg.com/foundation/focus/)，检查打开、操作、关闭和焦点返回。

## 交付前自查

- 工作台检查 1440px、1920px 和目标窗口，逐区看标题、统计卡、明细表、长文案和浮层。窄窗检查横滚末列和吸顶遮挡。
- 实际点一遍主要流程及相邻空白，核对读数、跳转、保存回显与键盘操作。交付时说明复用的页面或组件、实测尺寸与状态，以及尚未验证的事项。
