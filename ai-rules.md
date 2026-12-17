# 六层任务规格

把需求、目标页面和最新确认的设计或 Demo 一起交给 AI。每项设计任务都按六层判断适用范围，先明确用户能完成什么，再决定界面怎么做。实施前写下验收条件，实施后用实际结果核对。

规则修订于 2026-12-17。下载版包含六层全文、基础规范与组件文字说明。离线时按标题查阅，在线 Demo 需联网。尺寸单位为 px。不能读取的示例或缺失的能力要列为待核实。

## 从需求到交付

| 执行顺序 | 这一步要做的决定 | 交给下一步的结果 |
| --- | --- | --- |
| [L1 定位与范围](https://supply-chain-pds.zjhyydg.com/playhook/scope/) | 谁在什么场景遇到什么问题？ | 目标、依据、改动范围、保留项 |
| [L2 信息架构](https://supply-chain-pds.zjhyydg.com/playhook/architecture/) | 先看什么，怎样比较，数字代表谁？ | 页面区域、阅读顺序、指标定义 |
| [L3 核心流程](https://supply-chain-pds.zjhyydg.com/playhook/flow/) | 操作改变什么，离开后回到哪里？ | 触发条件、状态变化、返回路径 |
| [L4 组件选择与使用](https://supply-chain-pds.zjhyydg.com/playhook/selection/) | 用哪些现有能力，组合后谁负责响应？ | 选型理由、组件页、状态与缺口 |
| [L5 边界与异常](https://supply-chain-pds.zjhyydg.com/playhook/boundaries/) | 哪些情况会阻止完成，如何恢复？ | 异常分支、保留内容、恢复动作 |
| [L6 验收与证据](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/) | 怎样证明用户做成了，也没影响原有功能？ | 正反向断言、操作结果、未测项 |

沿同一条用户任务把六层串起来。每一步标明已确认、沿用、待确认或不适用及理由。流程改变阅读顺序时回到 L2，组件能力不足时回到 L3 比较路径，缺少权限或统计依据时回到 L1。修正后重查受影响的后续层。只暂停依赖未决条件的部分。

要求设计方案时交付设计决定与待验条件。要求实施时先完成可操作主流程，再补适用分支，最后执行 L6。保留一份可供接续的任务记录，可直接写入已有规格或回复，不强制新建文件。

## 按影响决定深度

| 任务 | 怎样执行 |
| --- | --- |
| 新建页面 | 展开六层，逐个核心任务核对入口、结果、边界和验证方法。 |
| 新增模块 | 沿用原页面已确认内容，补齐新模块六层，复查共享筛选、跨模块统计与布局。 |
| 交互调整 | 对照原路径，重点展开 L3–L6。改变对象、权限或区域时回查 L1、L2。 |
| 视觉调整 | 锁定范围与信息角色，查基础规范和组件页，验证各状态、共享样式和相邻区域。 |
| 局部文案 | 记录新旧含义、位置与关联叫法，检查换行、截断和操作含义。仅改文字时可合并说明未变层。 |

已确认内容直接引用，不要求用户重复填写。小改只输出变化、必要依据和验证结果。若无法证明影响局限，扩大检查范围，保持修改在授权范围内。

## 供应链示例 · 从异常数到跟进

以下采用成衣工作台的交互场景，数据与条件为合成演练。订单 A 有两条异常，B 有一条，两笔都属于已查询的春季。用这组数据检查从统计到保存的整条路径。

| 层 | 本次决定 |
| --- | --- |
| L1 | 跟单人员要从春季异常订单找到一条异常并补充说明。本次不调整审批和权限。 |
| L2 | 先显示异常订单数 2，再看 3 条异常。标题分别标明订单和异常，明细提供订单标识。 |
| L3 | 改选夏季但未查询，点击 2 仍带春季。打开 A 的第一条异常，保存后在原行回显，保留页码。重开时按最新状态查询。 |
| L4 | Select 负责选择，查询按钮使条件生效。Dialog 承载明细，Table 定位记录。编辑层用 TextArea 和 Button，关闭后焦点回到本行。 |
| L5 | 假设说明在同订单内共享，处理状态只改当前异常。提交前告知影响。失败留稿，超时先核实结果，取消不写入。 |
| L6 | 明细按订单去重得 2，核对 A 的另一条状态和 B 均未误改。再测失败、取消、重开和键盘返回，记录实际结果。 |

若任务只改「异常数」为「异常订单数」，先核对粒度。统计按异常条数时不能只改名称。统计已按订单去重时，检查标题、提示、筛选、明细与窄窗换行即可，保留现有交互。

## 一份可复制的简报

每条核心路径用同一对象名贯穿各层。填写时将已确认事实与待决事项分开。字段、权限、数据来源和写入范围必须有业务依据。验收条件要让另一位评审者能按步骤复现。

```md
# [任务名称]

## 1. 定位与范围
- 使用者 / 角色：
- 使用场景与当前问题：
- 本次目标及可观察结果：
- 本次包含 / 不包含：
- 业务口径来源；未确认项：

## 2. 信息架构
- 页面入口 / 返回位置：
- 页面区域与阅读顺序：
- 主信息、辅助信息、操作：
- 条件与结果的关系：
- 指标来源、统计对象、去重键与时点：

## 3. 核心流程
- 起点 → 关键动作 → 成功结果 → 后续去向：
- 取消、返回、重复操作：
- 加载中、成功、失败、无数据：

## 4. 组件选择与使用
- 页面模式及选择理由：
- 组件 / 语义角色 / 使用位置：
- 可复用系统规则链接、已核实状态与交互分工：
- 需要新增或暂缺的能力：

## 5. 边界与异常
- 空值、无匹配、重复、冲突：
- 无权限、数据延迟或不可用：
- 破坏性动作及恢复方式：
- 决策负责人和待确认问题：

## 6. 验收与证据
- 关键正向断言：
- 反向 / 边界断言：
- 角色、数据、视口和浏览器：
- 实际结果、证据及状态：未验证 / 需修复 / 阻塞或待确认 / 已通过 / 不适用及理由
```

字段与指标查 [L2](https://supply-chain-pds.zjhyydg.com/playhook/architecture/)，筛选与下钻查 [L3](https://supply-chain-pds.zjhyydg.com/playhook/flow/)，验证查 [L6](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/)。

## 示例：跟进一条对账差异（合成示例）

以下角色、名称、数量和流程均为虚构，只展示如何把简报填完整，不代表已确认的业务规则。

### 1. 定位与范围

仓库协调员在每日对账时，需要找到数量不一致的记录并补充处理说明。本次目标是让用户能定位一条差异、查看来源信息、填写说明并确认保存结果。示例数据为“北区仓 A-017”，未定义真实组织结构、差异阈值或审批权限。

### 2. 信息架构

入口位于对账工作台的异常列表；列表提供单据号、差异类型、更新时间和当前状态。选择一条记录后，在侧边详情查看来源数量与对账数量、差异说明和处理历史，主要操作是“补充说明”。具体列和排序由项目需求确认。

### 3. 核心流程

异常列表 → 打开一条记录 → 查看对账依据 → 补充说明 → 保存 → 看到保存成功及更新时间 → 返回原记录。取消编辑不写入；保存失败保留已输入文本并允许重试。是否允许重复提交、返回后如何定位，需在项目规格确认。

### 4. 组件选择与使用

先比较“工作台列表 + 详情 Drawer”与“独立详情页”，选前者作为待评审候选，因为任务以连续查看和处理列表记录为主，且详情可在不丢失列表上下文时浏览。复用系统 Table、Drawer、Input/TextArea、Button、Tag 和结果反馈组件；组件真实能力以[组件文档](https://supply-chain-pds.zjhyydg.com/components/table/)、[Drawer](https://supply-chain-pds.zjhyydg.com/components/drawer/)、[Input](https://supply-chain-pds.zjhyydg.com/components/input/)及对应页面为准。状态 Tag 只表达状态，不代替操作按钮。

### 5. 边界与异常

记录已被他人更新时，刷新后的服务端值与本地未提交文字如何处理需由项目确认；记录已不存在、无权查看、数据来源不可用时分别定义反馈。不得用虚构数量或成功提示掩盖失败。

### 6. 验收与证据

- 正向：从列表打开目标记录，来源信息与记录标识对应；保存后出现成功反馈，重开可读到已保存内容。
- 反向：保存失败时不显示成功，输入内容仍在；取消编辑不改变记录。
- 边界：无权限时不能通过列表、详情或操作入口读取或修改限制内容；记录不存在时展示清楚的恢复路径。
- 证据：记录 Demo 版本、角色、合成数据、浏览器与视口，附操作结果和代表截图；未实际执行的断言标为未验证。

## 规则归属与更新

基础视觉查[基础规范](https://supply-chain-pds.zjhyydg.com/foundation/tokens/)，单个组件的属性、状态、交互和示例查 [L4 组件索引](https://supply-chain-pds.zjhyydg.com/playhook/selection/#组件索引)指向的组件页。系统性的决策按六层归入已有段落，跨层时拆成不同问题，相互引用。项目字段、权限、数据来源、公式和版本范围由项目负责人确认。

项目评审或验收后，记录问题、来源、适用前提、例外、负责人和验证结果。候选经验不能直接作为默认规则。确认后在原处更新，注明生效版本和覆盖范围，保留历史。遇到冲突先比对确认依据和范围，仍不明确时标出具体问题交由责任人决定。公开示例只用可公开的合成内容。

方法参考 [Vibe Designing Playbook](https://github.com/Alibaba-Cloud-Design/vibe-designing-playbook/tree/main/public/attachments) 的任务规格、结构比较、视觉检查与独立复核思路。本站以已确认的设计规范与业务依据为准。

---

# L1 定位与范围

从需求原文、目标页面、当前可用版本和最近一次确认记录开始。先用一句话说清「谁在什么情境下，对哪个对象做什么，怎样看出完成」。例：跟单员在待处理列表补充说明，重开同一记录能读到保存结果。

## 确认改动边界

1. 写清谁在什么场景用、先看什么、要完成什么、完成后去哪里。把主任务放在容易找到的位置。
2. 修改已有页面时，从用户本轮要求和最新确认的 Demo 接续，复用同一页面上相同角色的布局和交互。正式组件以[江南布衣供应链设计系统](https://supply-chain-pds.zjhyydg.com/guide/)现行规范为准。
3. 完全复用就直接使用已有组件。部分复用交代改了哪一处。新增组合说清入口、可操作范围、状态与操作后的结果。发现规范、参考图或旧稿冲突时，按本轮已确认要求和最新规范处理，影响流程的歧义集中提问。
4. 字段、权限、数据来源、统计口径和跳转条件来自需求。演示用合成数据并标明假设；缺少真实来源时保留适用的空值或待确认状态。实际内容只保留理解、导航与操作所需的信息。
5. 用户用一个实例指出共性问题时，先提炼适用规则，再按信息角色、操作目的或状态机制找出采用同一规则的控件、入口和交互路径。在本轮适用范围内统一修正并逐类验证，示例只用于定位。用户明确限定场景的调整按对应范围执行。

## 依据不足时怎么处理

| 输入 | 核对动作 | 处理结果 |
| --- | --- | --- |
| 新需求 | 找入口、角色、现有痛点、任务频率与完成信号。分清本次范围和明确排除项。 | 目标不清时列出会改变路径的选择及影响。 |
| 现有页面 | 记录版本和原路径，核对相邻模块与共用组件，保留原稿和回退点。 | 列出变化和必须保留的行为，避免覆盖无关修改。 |
| 参考图 | 区分明确要求复用的结构、仅用于定位的示例和图中偶然出现的数据。 | 参考图能说明位置，不能证明公式、权限或保存范围。 |
| 资料冲突 | 对照生效版本、确认人和适用对象。当前确认只覆盖明确冲突的部分。 | 业务判断交业务负责人。视觉和交互查现行规范。记录仍未解决的差异。 |

可在现有规范内独立决定对齐、组件状态和已定义的交互。涉及对谁写入、按什么粒度计数、谁可见、是否不可逆时，缺依据就集中询问。等待期间可用明确标注的假设比较结构，不将假设当成正式配置。

## 交给信息架构

记录角色、触发场景、对象范围、可观察的成功结果、包含与排除、版本依据、待定事项及责任人。让另一位设计师据此判断哪些区域必须出现、哪些不能改。若只能描述「加一张卡」却说不出卡片要帮助用户做什么，先补任务目标，再进入 [L2](https://supply-chain-pds.zjhyydg.com/playhook/architecture/)。

---

# L2 信息架构

拿到 L1 的用户目标和范围，先列出用户要判断的问题，再给每个问题安排一个区域。给每个区域标明主要对象、辅助信息、操作入口、条件来源和离开后的去向。

## 判断首屏优先级

写出用户要完成的主任务、对象规模、信息是否有层级、是否需要并排比较、结果如何更新，以及用户要保留什么上下文。区分“浏览并判断”“查找并处理”“填写并提交”等任务，不先从控件清单开始。

根据主任务与信息关系选择结构，记录选择理由和何时需要改型。若首屏优先级尚未明确，可比较以下三种方向。

| 模式 | 适合情况 | 取舍 |
| --- | --- | --- |
| 总览优先 | 用户首先需要掌握整体状况，再定位变化。 | 总览清晰；需保证指标定义和下钻路径完整。 |
| 任务优先 | 用户带着待办进入，需快速找到下一步操作。 | 行动直接；全局趋势可能需要次级入口。 |
| 异常优先 | 风险或异常驱动当次工作，需要先判断和处理例外。 | 高风险对象突出；需明确异常口径，避免用户误解为完整总览。 |

三者是结构讨论方式，不是互斥的系统模板；已由业务明确首要任务时，不必形式化比较三版。

## 页面模式与阅读顺序

| 用户要做什么 | 如何组织 | 何时调整 |
| --- | --- | --- |
| 比较全局与分组 | 工作台先给公共条件与锚点，再给总览和各模块统计、明细。 | 主要任务是逐条处理时，把待办列表提前。 |
| 找到并管理一批记录 | 列表上方放共用条件，批量操作绑定选择范围，单条操作随行。 | 高频切换记录且需持续对照时，改用主从结构，标识当前选中项。 |
| 阅读一个对象 | 详情先给身份和当前状态，再分组给依据、历史与操作。 | 内容需独立访问或跨区导航时使用独立页。 |
| 创建或编辑 | 按填写依赖排列字段，提交前展示影响范围。 | 后一步依赖前一步且有阶段结果时分步，保留返回修改路径。 |
| 在原位置完成短任务 | 局部浮层只包含当前判断必需的信息与动作。 | 频繁嵌套、需要跨记录比较时，重新考虑主从或独立页。 |

按阅读与决策顺序标出页面入口、筛选区、主内容、辅助解释、详情和操作。每一块说明它回答的问题、与其他块共享的条件，以及操作后的结果。筛选与结果的状态关系见[筛选生命周期](https://supply-chain-pds.zjhyydg.com/playhook/flow/#筛选生命周期)。

同页有全局摘要、模块统计与记录预览时，标明各区范围。记录预览说明是部分记录还是完整列表。需要从详情继续处理时，把入口放在对应记录上下文内。

### 次要操作什么时候显示

主操作、常用操作与完成当前任务所需的入口应直接可见。次要操作只有在依附于某条记录或某个区域时，才考虑随该对象交互而显示。例如，表格里常用的「查看」直接显示，低频记录操作可收进该行的「更多」。

鼠标悬停可以辅助发现，键盘能到达并操作同一入口，无悬停设备也能通过可见入口打开。显示操作时保持行高、列宽和相邻内容位置稳定。滚动位置可以辅助定位相关区域，操作的可用性仍由任务状态和权限决定。

## 工作台布局与信息角色

- 先按比较关系分组。同类卡片对齐标题、主数基线与首行，卡内按标题、主数据、辅助数据或比例条、明细与操作组织。比例条与状态列表的分段、顺序与统计口径应能相互对照。
- 先给长信息和宽表分配空间，再用 [Grid 四等份栅格](https://supply-chain-pds.zjhyydg.com/components/grid/#数据卡片的四等份栅格)安排短统计。窄窗保留阅读顺序并检查末列可达。区域结构查 [Layout](https://supply-chain-pds.zjhyydg.com/components/layout/)，业务面板与底色查 [Card](https://supply-chain-pds.zjhyydg.com/components/card/#数据面板)。
- 同一信息组优先通过对齐、字重和间距组织。只去掉重复或装饰性的副标题、标签和说明，避免装饰性内框和分割线。保留独立区分所需的结构，以及会影响判断、填写或操作的信息。参照[设计原则](https://supply-chain-pds.zjhyydg.com/guide/principles/#清晰优先)。
- 检查整页、卡内和表内三个层级。纵横空隙由相邻关系中的一方统一控制。长文案先换行或调列宽，同层元素的基线、间距和高度保持一致。

先确定标题、统计、表头、正文和辅助文字的角色，再查[排版与数字](https://supply-chain-pds.zjhyydg.com/foundation/typography/)、[颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/)、[间距](https://supply-chain-pds.zjhyydg.com/foundation/spacing/)、[中文优先](https://supply-chain-pds.zjhyydg.com/guide/chinese-first/)与[设计原则](https://supply-chain-pds.zjhyydg.com/guide/principles/)。优先绑定语义和组件 Token。状态同时用文字表达，风险数和总数分开着色，图标按自身语义取色。统计字号不能传给明细。

## 指标契约

每个关键指标在进入布局前都应有定义。若来源或口径尚未确认，标记待确认并避免伪造确定值。

| 字段 | 要填写的定义 |
| --- | --- |
| 指标名称与业务含义 | 用户看到的名称，以及它回答的问题。 |
| 数据来源 | 权威来源或计算服务；多个来源时说明合并关系。 |
| 统计范围 | 对象范围、时间窗口、组织或状态范围，以及所用的已生效筛选。 |
| 统计粒度 | 记录、对象、对象-周期组合等去重键；明确重复记录如何处理。 |
| 计算口径 | 分子、分母、排除项和状态归类；不能只给公式名称。 |
| 更新时间 / 时点 | 数据对应的时间点、时区与展示精度；迟到或部分更新如何标记。 |
| 异常与不可用 | 请求失败、来源未接入、权限不足和数据延迟各自如何呈现。 |
| 可下钻范围 | 该数值是否可点击；进入何处、带哪些条件、行级明细如何核对。 |

### 行、列和合计的语义

矩阵规格需分别定义：

| 轴或合计 | 必须定义的内容 |
| --- | --- |
| 行 | 每行代表的维度与范围，是否互斥，行顺序依据。 |
| 列 | 每列代表的状态或阶段，是否互斥，列顺序依据。 |
| 单元格 | 行条件与列条件交叉后的指标、粒度、筛选和更新时间。 |
| 行合计 | 汇总哪些列，是否去重；若列有重叠，不能默认等于各格相加。 |
| 列合计 | 汇总哪些行，是否去重；若行有重叠，不能默认等于各格相加。 |
| 总计 | 统计的唯一对象集合、排除项和去重键。 |
| 异常子集 | 是否为总量的子集，能否与普通状态并列相加。 |

若状态允许并存、不同模块重复关联同一实体，单元格计数之和可能大于总对象数。总计应基于定义好的集合与去重粒度重新计算，不能通过累加有重叠的分组数推导。

合成示例：同一对象关联两个节点，每个节点各计 1 次。按对象去重的总量为 1；若该对象带风险标记，风险子集也按约定粒度计数，子集不叠加进总数。

### 指标规格表

| 指标 | 含义 | 数据源 | 筛选范围 | 统计粒度 / 去重键 | 计算与排除 | 更新时间 | 下钻 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 待填写 | 待填写 | 待确认 | 已应用条件及模块范围 | 待确认 | 待确认 | 待确认 | 目标、传递条件、可见记录 |

复制表格填写前，将“待确认”保留为明确状态；不要用假定的业务值填空。

## 交给核心流程

交付区域顺序、每区问题与主次信息、条件作用范围、指标规格和入口。用一条重复关联数据检查总计，用一个窄窗口检查阅读顺序。指标无法解释时回到 L1 查业务依据，已定义的入口进入 [L3](https://supply-chain-pds.zjhyydg.com/playhook/flow/)。

---

# L3 核心流程

把 L2 每个可操作入口写成一条路径。记录当前对象和前置条件、触发动作、请求中的反馈、成功后改变的区域、退出位置。再补取消、返回、重复操作以及 [L5](https://supply-chain-pds.zjhyydg.com/playhook/boundaries/) 的失败分支。

## 跨区域联动

| 组合 | 先确定 | 操作后核对 |
| --- | --- | --- |
| 筛选与表格 | 即时或手动应用，受影响区域与分页策略 | 新旧请求交错时只展示与当前生效条件匹配的结果。 |
| 表格与分页 | 当前条件、排序、页码、跨页选择范围 | 翻页后保留约定条件，切换每页条数或删掉末行时校正页码。 |
| 列表与详情 | 当前记录标识、来源位置与入口 | 返回原记录，按定义更新字段、计数与焦点。 |
| 多层浮层 | 每层触发器、编辑对象与提交范围 | 先退最上层，对照 [Dialog](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)验证背景与焦点。 |
| 页签与内容 | 各视图是否共享条件、草稿和缓存 | 切换后内容与选中项对应，返回时按约定恢复。 |
| 锚点与滚动 | 锚点目标和实际吸顶高度 | 跳转或滚动后当前项对应可见模块，标题露出。 |

确认统计值、整行和行内操作的真实热区。展示数值与相邻留白保持普通光标。内嵌标题筛选组合优先使用 32px 实白底控件，具体展开与清除行为查 [Select](https://supply-chain-pds.zjhyydg.com/components/select/)，日期和其他输入控件按各自规范执行。操作前必须知道的条件、影响或填法放在附近，指标说明贴所属标题，写清对象和判定范围。

## 筛选生命周期

筛选项不是一组孤立控件。设计时应先说明条件如何从初始状态变为已应用状态，以及刷新、重置和无结果时用户能看到什么。

| 阶段 | 需要定义的行为 | 需要避免的歧义 |
| --- | --- | --- |
| 初始 / 草稿（draft） | 页面打开时控件显示什么，哪些值只是编辑中的草稿，哪些是已生效条件。 | 控件已变化，用户无法判断结果是否已经应用新条件。 |
| 应用 / 生效（effective） | 点击查询、回车或其他明确动作后，哪些条件进入查询；结果区域如何反馈加载与更新时间。 | 页面部分区域使用新条件，另一些仍使用旧条件。 |
| 修改 | 多控件组合修改时，结果是否继续保持旧查询，是否显示未应用提示。 | 未提交的草稿与结果不匹配且没有提示。 |
| 重置 | 重置后回到全局默认值、页面默认值或空值；是否立即查询，需明确。 | 把“清空条件”和“恢复默认条件”混为一谈。 |
| 刷新 | 刷新是否保留已生效条件、筛选草稿、页码和滚动位置。 | 页面重载后条件丢失或结果悄悄改变。 |
| 无结果 | 保留当前条件、展示无结果状态及可执行的恢复操作。 | 把“没有匹配记录”展示成加载失败或零值指标。 |

标明各结果区域使用的已生效筛选。摘要、矩阵或明细若使用不同范围，写清差异。只刷新部分区域时，区分已更新与仍显示旧值的区域和时点。日期、范围和业务对象的默认值按项目确认。

## 依赖筛选与权限

依赖筛选要明确选项之间的约束和失效处理。例如上级选择变化后，下级已选值是否仍合法；是否清空、保留有效交集或提示重新选择，应由业务定义。禁止让不可用的旧值继续影响查询而不向用户说明。

权限需拆成至少三种可见性：是否能看到入口、是否能看到数据、是否能执行操作。页面隐藏按钮不能替代后端权限判断。若用户没有权限，需明确呈现无权限、不可见或申请权限的产品行为，并保证汇总、下钻、导出和详情不会泄漏被禁止的数据。模块级例外应注明适用角色、范围、操作和反馈，不要用一个模糊的「无权限」覆盖所有情形。

[日期范围](https://supply-chain-pds.zjhyydg.com/components/date-picker/#日期范围)只选起始日时维持上一次完整查询。两端确认后按约定触发一次，清除单独处理。即时应用也要区分控件正在编辑的值和已提交的查询。权限变化后的恢复查 [L5](https://supply-chain-pds.zjhyydg.com/playhook/boundaries/#权限与数据可见性)。

## 下钻契约

下钻要建立指标与行级明细之间可解释的关系。每个下钻入口至少明确：

1. **来源集合**：点选的指标/矩阵单元代表哪些对象；它是否为集合、去重集合或状态子集。
2. **目标记录粒度**：一行代表什么实体，重复出现的实体如何识别，哪些字段仅作关联信息。
3. **条件传递**：携带哪些已生效筛选、模块范围、时间、单元格行列条件；未携带的草稿条件不得悄悄生效。
4. **汇总核对**：详情总数与来源指标何时应一致，何时允许因粒度、权限或实时更新而不同；差异要可解释。
5. **权限与状态**：下钻后的权限判断、空结果、失效对象、过期数据和失败反馈。
6. **返回路径**：返回时条件、分页和定位如何处理，是否需要重新查询。

若目标页面受业务限制无法精确呈现来源集合，只有在业务方确认了回退范围后才可使用替代集合；界面必须告知包含范围，避免将扩大的集合伪装成精确下钻。涉及不同粒度时，用说明或明细字段让用户知道两者差异。

### 下钻规格表

| 来源指标 / 单元 | 来源对象集合 | 目标行粒度 | 携带条件 | 权限规则 | 允许的集合差异 | 空 / 失效反馈 |
| --- | --- | --- | --- | --- | --- | --- |
| 待填写 | 待确认 | 待确认 | 已应用条件、模块和单元条件 | 待确认 | 仅限已确认并向用户说明的差异 | 待确认 |

## 编辑、保存与返回

开始编辑前，明确哪些字段可修改、是更新单条记录还是会影响其他关联记录。入口或详情摘要说明用户正在操作的对象及范围。查看详情时，按任务选页面、[Dialog 或 Drawer](https://supply-chain-pds.zjhyydg.com/playhook/selection/#按语义角色选组件)。弹层的键盘焦点、背景锁定和滚动以 [Dialog 模态浮层通用标准](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)为准。

| 情况 | 用户应看到的行为 |
| --- | --- |
| 保存进行中 | 提供处理中的反馈，防止重复提交。 |
| 保存成功 | 给出真实的成功反馈。区分已经回显的字段、行状态或计数，以及还需刷新才能看到的内容。 |
| 校验失败 | 保留用户输入，按 [Field 字段错误与修正](https://supply-chain-pds.zjhyydg.com/components/field/#字段错误与修正)说明问题和可行的修正方式。 |
| 请求失败或超时 | 保留可恢复的输入。若结果尚未确认，明确告知，提供适用的核对或重试方式，避免重复写入。 |
| 权限变化或记录冲突 | 阻止未经授权的写入。若记录已被更新，提示比对最新值后继续。反馈与详情继续遵守数据可见权限。 |
| 取消或关闭 | 取消不会提交。是否提示确认丢弃或恢复草稿，由任务风险与项目已确认规则决定。 |
| 返回列表或重新打开 | 明确列表条件、页码、定位及回显范围。返回时定位原记录的操作入口。原记录因本次操作移除时，定位到邻近可操作行或列表入口。键盘返回应能辨认落点。重新打开时区分服务端最新值和本地草稿。 |

具体回显字段、计数刷新时机、返回定位和草稿策略按项目定义。可参照[保存后列表仍显示旧状态](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/#示例异常说明保存后列表状态仍旧)的正反向验证。

## 工作流与版本化业务规则

涉及审批、跨角色交接或不可逆操作时，由项目定义角色、状态转换和确认环节。

当同一项目规则跨版本调整时，保留版本范围和生效时间。新版本只覆盖明确说明的旧规则；历史版本仍可追溯，不能把旧版项目参数悄悄改写为永恒的系统规则。细节见[沉淀与维护](https://supply-chain-pds.zjhyydg.com/guide/ai-rules/#规则归属与更新)。

## 交给组件选择

为每条路径标明输入方式、对象、条件、状态变化、返回落点与影响范围。逐步走查能否从起点回到可继续操作的位置。若两步之间缺少入口，回到 L2 补齐区域。对每个动作进入 [L4](https://supply-chain-pds.zjhyydg.com/playhook/selection/) 选型。

---

# L4 组件选择与使用

从 L2 的区域与 L3 的动作开始，逐项写出「位置、用途、组件、选择理由、关键状态、交互负责人」。每个被选组件都要打开下方对应页，或在下载版查同名章节。先读用途和限制，再核对尺寸、状态、触发与关闭、键盘、内容溢出、属性和示例。缺失项明确标记，不把示例组合当成正式属性。

## 按语义角色选组件

从组件文档选择可复用能力，确认组件负责什么、不负责什么；需要组合时，说明由哪个组件承载交互、哪个组件承载内容。以下是常见判断起点，实施时仍需查看链接中的真实属性和示例。

| 判断 | 选择依据 | 组件参考 |
| --- | --- | --- |
| Select 还是 Cascader | 平面、单层选项使用 Select；用户需要沿明确父子层级选出路径时考虑 Cascader。不要只因选项多就增加层级。 | [Select](https://supply-chain-pds.zjhyydg.com/components/select/)、[Cascader](https://supply-chain-pds.zjhyydg.com/components/cascader/) |
| Tabs 还是同一数据的筛选 | 用户是在相对独立的内容视图间切换，还是对同一结果集添加筛选条件？后者优先表达为筛选，避免把筛选伪装成页面导航。 | [Tabs](https://supply-chain-pds.zjhyydg.com/components/tabs/)、[筛选生命周期](https://supply-chain-pds.zjhyydg.com/playhook/flow/#筛选生命周期) |
| Dialog 还是 Drawer | 需要短时聚焦的确认或紧凑任务可考虑 Dialog；需要浏览较多上下文、较长详情或并行查看列表时考虑 Drawer。按真实内容量与任务验证。 | [Dialog](https://supply-chain-pds.zjhyydg.com/components/dialog/)、[Drawer](https://supply-chain-pds.zjhyydg.com/components/drawer/) |
| Link 还是 Button | 导航到另一个位置用 Link；触发当前界面的操作用 Button。视觉相似不改变语义和键盘行为。 | [Link](https://supply-chain-pds.zjhyydg.com/components/link/)、[Button](https://supply-chain-pds.zjhyydg.com/components/button/) |
| 首次无数据还是筛选无结果 | Empty 用于当前区域没有可展示内容；已执行查询但没有记录时，要明确说明没有匹配项并提供适当的修改条件或清除筛选入口。 | [Empty](https://supply-chain-pds.zjhyydg.com/components/empty/) |
| 状态 Tag 还是可操作 Button | Tag 展示对象当前状态；Button 承载用户可触发的动作。不要让状态标签看起来可点击却没有明确动作。 | [Tag](https://supply-chain-pds.zjhyydg.com/components/tag/)、[Button](https://supply-chain-pds.zjhyydg.com/components/button/) |

如果现有组件没有满足需求，先记录具体差距、必需行为和适用场景，回到设计系统组件流程评估；不要在业务页面里悄悄造出第二种公共组件。

| 进一步判断 | 选择方法 |
| --- | --- |
| 选项是否需要持续可见 | 少量互斥项用 Radio，独立多选用 Checkbox，立即生效的开关用 Switch。平面候选用 Select，常驻层级节点用 Tree。 |
| 反馈是否需要保留 | 短暂结果用 Message，需较长说明用 Notification。必读信息就地展示，补充解释用 Tooltip，结构化内容或轻量操作用 Popover。 |
| 当前操作是否改变位置 | 同页定位用 Link，切换内容用 Tabs，跨步骤进度用 Steps。复杂编排与独立访问回到 L2。 |

## 组件索引

按任务目的选用。尺寸、变体、状态矩阵、具体交互和 API 进入链接查阅。

| 需要做什么 | 使用组件 |
| --- | --- |
| 执行保存、提交、确认、取消或打开任务 | [Button](https://supply-chain-pds.zjhyydg.com/components/button/) |
| 去另一个页面、资源或页内位置 | [Link](https://supply-chain-pds.zjhyydg.com/components/link/)，见[链接颜色怎么选](https://supply-chain-pds.zjhyydg.com/components/link/#链接颜色怎么选)。 |
| 补充可识别的图形、状态或操作符号 | [Icon](https://supply-chain-pds.zjhyydg.com/components/icon/) |
| 搭页面头部、侧栏、内容区与底部 | [Layout](https://supply-chain-pds.zjhyydg.com/components/layout/) |
| 排列共享列宽和跨栏区块 | [Grid](https://supply-chain-pds.zjhyydg.com/components/grid/) |
| 排按钮组、字段组、标签等同组间距 | [Space](https://supply-chain-pds.zjhyydg.com/components/space/) |
| 分隔确有必要区分的内容或操作组 | [Divider](https://supply-chain-pds.zjhyydg.com/components/divider/) |
| 在信息架构中切换导航目的地 | [Menu](https://supply-chain-pds.zjhyydg.com/components/menu/) |
| 表达当前页面层级并返回上级 | [Breadcrumb](https://supply-chain-pds.zjhyydg.com/components/breadcrumb/) |
| 在同一区域切换同级内容 | [Tabs](https://supply-chain-pds.zjhyydg.com/components/tabs/) |
| 告知多步骤流程到哪一步 | [Steps](https://supply-chain-pds.zjhyydg.com/components/steps/) |
| 切换同一数据集的不同页 | [Pagination](https://supply-chain-pds.zjhyydg.com/components/pagination/) |
| 组装字段标签、帮助、错误、控件及只读展示 | [Field](https://supply-chain-pds.zjhyydg.com/components/field/) |
| 输入文本、编码或备注 | [Input / TextArea](https://supply-chain-pds.zjhyydg.com/components/input/) |
| 输入可计算且需要范围或步长的数值 | [InputNumber](https://supply-chain-pds.zjhyydg.com/components/input-number/) |
| 从扁平预设列表搜索或选择一项、多项 | [Select](https://supply-chain-pds.zjhyydg.com/components/select/) |
| 按父子关系选择一条或多条完整路径 | [Cascader](https://supply-chain-pds.zjhyydg.com/components/cascader/) |
| 保持可见的层级节点，支持展开、查看或选择 | [Tree](https://supply-chain-pds.zjhyydg.com/components/tree/) |
| 选择日期、日期时间、周期或范围 | [DatePicker / DateRangePicker](https://supply-chain-pds.zjhyydg.com/components/date-picker/) |
| 从互斥项选择一个 | [Radio](https://supply-chain-pds.zjhyydg.com/components/radio/) |
| 同时选多项，或确认独立协议 | [Checkbox](https://supply-chain-pds.zjhyydg.com/components/checkbox/) |
| 立即开启或关闭独立设置 | [Switch](https://supply-chain-pds.zjhyydg.com/components/switch/) |
| 选择或拖拽文件并展示上传进度和结果 | [Upload](https://supply-chain-pds.zjhyydg.com/components/upload/) |
| 承载同一主题的一组内容或统计 | [Card](https://supply-chain-pds.zjhyydg.com/components/card/) |
| 展示可排序、筛选、展开或固定列的记录 | [Table](https://supply-chain-pds.zjhyydg.com/components/table/) |
| 标明状态、分类或已选条件 | [Tag](https://supply-chain-pds.zjhyydg.com/components/tag/) |
| 显示图片、加载占位或图片预览 | [Image](https://supply-chain-pds.zjhyydg.com/components/image/) |
| 解释区域为何无内容并提供恢复入口 | [Empty](https://supply-chain-pds.zjhyydg.com/components/empty/) |
| 数据加载时预留与完成态对应的内容结构 | [Skeleton](https://supply-chain-pds.zjhyydg.com/components/skeleton/) |
| 局部短说明或截断全文 | [Tooltip](https://supply-chain-pds.zjhyydg.com/components/tooltip/) |
| 锚定控件展示结构化内容、筛选或低风险确认 | [Popover](https://supply-chain-pds.zjhyydg.com/components/popover/) |
| 保留背景上下文查看侧边详情或编辑 | [Drawer](https://supply-chain-pds.zjhyydg.com/components/drawer/) |
| 集中进行确认、编辑或必须完成的任务 | [Dialog](https://supply-chain-pds.zjhyydg.com/components/dialog/) |
| 短暂反馈刚完成的操作 | [Message](https://supply-chain-pds.zjhyydg.com/components/message/) |
| 展示更完整、需要多停留一会的反馈 | [Notification](https://supply-chain-pds.zjhyydg.com/components/notification/) |

## 组合与能力边界

将默认、悬停、键盘焦点、选中、禁用、加载、错误等适用状态逐一对应到组件已有能力。对每个状态说明谁触发、谁持有数据、如何退出。完全复用时引用现有规格，组合时列出各自职责和间距归属，项目扩展单列差异。缺少能力时写明替代路径、限制与待确认项，不自行扩展共享 API。

**例**　明细弹窗由 Dialog 控制尺寸与焦点，Table 控制列宽与表内滚动，Pagination 触发翻页。项目负责查询条件与结果。先查三页规范，再验证横滚末列、翻页和退出后的原行位置。

在[任务简报](https://supply-chain-pds.zjhyydg.com/guide/ai-rules/#一份可复制的简报)记录模式选择理由、组件链接、缺口、待确认业务点和决策归属。需要表达页面视觉时，引用现有 token、信息角色和组件规格，并说明页面如何应用；不要复制 token 值或另立与基础规范冲突的尺寸、颜色、焦点和状态规则。

## 轻量记录示例

合成场景：协调员从差异列表中选一条记录并补充说明。页面模式暂定“任务优先”；列表保留可比较的记录，Drawer 展示选中项详情并维持列表上下文；TextArea 录入说明，Button 保存，Message 反馈结果；状态 Tag 只显示处理状态。决定理由和需业务确认的并发更新、返回定位规则写入任务简报。引用：[Table](https://supply-chain-pds.zjhyydg.com/components/table/)、[Drawer](https://supply-chain-pds.zjhyydg.com/components/drawer/)、[TextArea / Input](https://supply-chain-pds.zjhyydg.com/components/input/)、[Button](https://supply-chain-pds.zjhyydg.com/components/button/)、[Message](https://supply-chain-pds.zjhyydg.com/components/message/)、[Tag](https://supply-chain-pds.zjhyydg.com/components/tag/)。

## 交给边界检查

列出选型依据、读过的组件、未覆盖能力和状态表。无法访问组件文档时先查下载版，未能核实的行为保留待验。现有组合无法完成任务时回到 L3 重新比较流程。进入 [L5](https://supply-chain-pds.zjhyydg.com/playhook/boundaries/) 逐项检查中断和恢复。

---

# L5 边界与异常

沿 L3 的每个入口、请求和退出动作，结合 L4 组件支持的状态，逐一判断下面的分支是否可能发生。每个适用分支写清触发条件、用户可见的原因、保留或清除的内容、恢复动作与返回位置。

## 数据与系统状态

### 不同的“没有值”

请区分状态，而不是都用 `0` 表达：

- **零值**：口径已计算，符合条件的数量确实为 0。
- **空值 / 未知**：当前没有可用值，且不能据此断言结果为 0。
- **未接入**：数据源或指标尚未提供。
- **无权限**：数据或操作受权限限制。
- **无匹配结果**：查询成功，但当前筛选范围没有记录。
- **过期 / 延迟**：有上次可用数据，但更新时间超过约定；需说明显示的是旧值还是停止展示。
- **加载或请求失败**：当前查询未成功；保留可重试的反馈。

是否允许显示缓存值、错误值或空值，应按产品和数据契约决定。状态文案需表达原因，不要仅靠颜色区分。

按[排版与数字](https://supply-chain-pds.zjhyydg.com/foundation/typography/#数字与单位)区分真实的 0、有效分母下的 0% 与缺失值。等待时用 [Skeleton](https://supply-chain-pds.zjhyydg.com/components/skeleton/) 预留结构，首次无数据与筛选无结果按 [Empty](https://supply-chain-pds.zjhyydg.com/components/empty/#按真实结果选择反馈)分别提供首次操作或修改条件。部分失败标明范围和最后成功时点，避免将失败区域显示为零。

## 权限与数据可见性

先按 [L3](https://supply-chain-pds.zjhyydg.com/playhook/flow/#依赖筛选与权限)区分入口、读取与操作。对每种角色分别核对列表、汇总、详情、导出和直接访问。打开后失去权限时停止写入，按项目要求隐藏受限数据，提供可用的退出或申请路径。没有服务端验证时只能说明界面表现。

## 中断与恢复

| 触发条件 | 必须决定和检查的行为 |
| --- | --- |
| 极大数量、重复、空字段 | 按 L2 的粒度核对合计，概览缩写可还原，明细与导出保留实际值。 |
| 输入过长、特殊字符、组合输入 | 按字段规则确定上限与合法字符，中文组词完成后再校验。保留可修正内容，错误关联到 [Field](https://supply-chain-pds.zjhyydg.com/components/field/#字段错误与修正)。 |
| 连点、重复提交、超时 | 确认请求是否已写入，未决时先查结果，再决定是否重试。验证一次操作不会重复产生副作用。 |
| 多人修改、对象已删除 | 对比最新版本和草稿，避免静默覆盖。记录消失时说明原因并提供返回或刷新。 |
| 取消、误操作、不可逆动作 | 明确关闭是否保留草稿、影响范围与确认机制。有撤销能力才提供撤销。 |
| 窗口、字段或内容量变化 | 用极长中文、宽表和多层浮层验证换行、截断提示、固定区域与末列操作。 |
| 键盘、触屏或辅助技术 | 逐个检查可达、可退出、焦点可见、错误可修正和结果可感知。仅靠悬停或颜色传递的信息须补可见入口或文字。 |

## 交给验收

用一条反例挑战每个高影响假设，例如「保存已生效但响应丢失」。记录分支的预期结果、测试数据与可观测证据。恢复路径不可用时回查 L3，组件不能表达状态时回查 L4。将正常与异常分支一起交给 [L6](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/)。

---

# L6 验收与证据

实施前把每个关键决定写成「给定角色和数据，执行动作，应看到什么，哪些内容不能改变」。实施后在相同条件下记录实际结果。只交付方案时标明待实测，不把预期填入结果栏。

## 从前五层生成检查项

| 回查 | 核对动作 | 发现偏差时 |
| --- | --- | --- |
| L1 范围 | 比较本次差异与原稿，确认目标达成且保留项未变。 | 暂停越界部分，核对确认记录。 |
| L2 结构 | 比较区域、信息角色、阅读顺序和统计集合。 | 回查粒度和布局依据，核对同类模块。 |
| L3 流程 | 实走入口、核心动作、返回和再次进入。 | 定位最先偏离的状态，复查关联路径。 |
| L4 组件 | 在实际组合中测试非默认内容和输入方式。 | 回到组件页核对能力与调用位置。 |
| L5 异常 | 用边界数据、失败响应和受限角色验证恢复。 | 修正后重走正向与反向路径。 |

## 按改动范围复验

只改文案时对照前后画面、上下文和窄窗换行。字段改名追查表头、筛选、说明和同义入口。交互调整逐一测试进入、切换、退出及邻近操作。涉及共享样式、布局或公共组件时，追查所有调用区域。不能证明影响局限时，检查整页、全部受影响模块、卡内统计与明细。

1. 先做可操作的主流程，再补适用的分支与状态。最少用实际示例数据验证一次筛选到明细、从明细到查看或编辑、保存后回显等本任务涉及的路径。
2. 工作台按 1440px、1920px 和实际使用窗口检查。用浏览器真实画面核对层级、对齐、换行、留白和遮挡，操作后复查弹窗与表格。窄窗横滚应能到最末列，吸顶区不得挡住标题和操作。参照[验收原则](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/#验收原则)。
3. 逐项检查移入、移出、按下、选中与键盘焦点，字号、字重和几何保持稳定。悬浮菜单按 [Menu 悬浮路径与验收](https://supply-chain-pds.zjhyydg.com/components/menu/#悬浮路径与验收)逐条实测。实点入口及旁边的普通区域，核对清除、排序、分页、关闭、键盘焦点及空数据反馈。用中文输入法测试涉及录入或搜索的路径。
4. 交付可打开的 Demo，附上复用的组件或组合、验证的浏览器与尺寸、实际操作结果及待确认项。涉及 Safari 时，用 Safari 实测关键流程并单列结果。

验收记录应说明被测版本、环境、视口、步骤和实际观察结果。仅有设计稿、代码检查或构建成功不能证明交互已通过。未运行的案例标为“未验证”，未通过的案例写明失败证据和影响，不得勾选为通过。

## 验收原则

- 用真实页面或可运行 Demo 实测用户路径；测试数据可以是合成数据，但应标注其用途。用户提供的实例用于界定问题，验收按共同机制覆盖同类入口、组件与状态，逐类记录已检项。
- 每个指标都能从定义追溯到展示、筛选和下钻；检查分母、范围、粒度和更新时间。
- 既看正向路径，也看取消、失败、空值、无权限、重复或重叠数据等反向场景。
- 文字层级按角色核对：模块统计数值、卡片标题、表格正文、表头、辅助说明分别对照适用规范，不能把统计字号误用于表格正文。
- 记录实际浏览器及版本；桌面工作台按项目要求检查 1440px、1920px 和实际使用窗口。未测尺寸或浏览器明确标未验证。
- 以浏览器实际渲染为验收依据，逐项查看对齐、长文案换行、视觉留白、固定区域或浮层遮挡。涉及变化的状态先实际操作，再保存代表性截图并人工查看。记录截图路径、页面版本、视口和状态。样式属性读数用于定位问题。

## 分层证据与判定

不同证据回答的问题不同，不能相互替代。自动检查适合确认链接目标、字段约束、角色权限、状态变化、响应结果和重复提交等可重复断言；人工评审适合确认信息层级、文案是否清楚、真实内容是否易读、布局是否支持任务，以及截图是否确实覆盖目标状态。视觉可做自动布局/样式回归辅助，但关键判断仍需查看实际页面。

| 状态 | 适用条件 | 处理方式 |
| --- | --- | --- |
| 需修复 | 已取得可复现证据，实际行为或呈现违背适用规格。 | 记录影响、复现步骤、依据和责任归属；修复后重跑受影响用例，并检查相邻路径。 |
| 阻塞 / 待确认 | 验收依赖未提供的权限、数据、业务决定或环境，暂不能得出结论。 | 写清缺少什么、由谁补充，以及补齐后要执行的断言；不得记为通过。 |
| 已通过 | 适用的关键断言已执行，自动证据和必要人工检查均符合规格，反向场景没有已知失败。 | 保存版本、环境、步骤、读回结果和必要截图；通过范围只限本次已检查内容。 |

测试脚本全绿不代表视觉通过；截图看起来正确也不证明保存或权限正确。未检查的尺寸、角色、浏览器和状态逐项注明，不把部分通过概括为全页通过。

### 示例：异常说明保存后列表状态仍旧

1. **观察问题**：合成数据中打开差异记录并保存新说明，详情显示成功，但列表仍显示旧状态。
2. **定位依据和归属**：先核对该页面已确认的保存后状态规则及[结果状态](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)；如规则要求回读最新值，则此处属于页面行为缺口，不通过复制规则另造口径。确认“列表状态应更新”是本项目已确认定义；若没有确认，则先标记待确认，不自行判失败。
3. **修复并设置反向检查**：修复后让列表展示保存后的真实状态，同时用失败响应验证不会显示成功；取消编辑验证不写入。反向检查可识别“为了让列表变新而把所有保存都当成功”的错误实现。
4. **重新验证**：按同一记录版本、角色与步骤重跑成功、失败和取消路径；读回详情与列表状态，记录浏览器和视口，人工检查成功/失败提示与列表内容。失败路径若仍把旧值标成已更新，保持“需修复”；用例依赖的规则未确认，保持“待确认”；全部断言有证据后才将这些用例标为“已通过”。

此例说明验证方法，不代表某个真实项目的列表刷新规则已确认。

## 通用检查表

| 检查项 | 通过条件 | 证据 |
| --- | --- | --- |
| 页面范围与筛选 | 生效条件、草稿、默认值、重置、刷新与无结果状态可区分。 | 条件前后截图 / 操作记录。 |
| 指标定义 | 来源、范围、粒度、去重、时点与异常有定义。 | 指标规格与数据来源说明。 |
| 行列汇总 | 单元格、行列合计和总计按各自去重口径计算。 | 合成边界数据和结果。 |
| 下钻 | 入口传递正确条件，详情粒度与权限与来源一致。 | 点击路径、条件读回和详情结果。 |
| 保存与回显 | 成功、失败、取消、重开、返回和刷新规则实际符合规格。 | 完整操作记录与状态截图。 |
| 内容与反馈状态 | 分别触发适用的等待、无数据、筛选无结果、加载失败和无权限分支，检查原因与后续操作符合实际。参照 [Empty](https://supply-chain-pds.zjhyydg.com/components/empty/#按真实结果选择反馈)。 | 分支的输入条件、结果与操作记录。 |
| 操作与信息可达 | 按场景核对[状态信息与颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/#状态信息与颜色)、[字段错误](https://supply-chain-pds.zjhyydg.com/components/field/#字段错误与修正)、[模态焦点](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)或[状态反馈](https://supply-chain-pds.zjhyydg.com/components/message/#状态反馈与焦点)。 | 文字或灰阶检查。页签、表格和浮层入口分别实测指针、键盘以及中途切换输入方式，记录落点和可见反馈。涉及播报时记录实际辅助技术与结果。 |
| 排版 | 各信息角色层级正确，中文换行、表格和状态文字可读。 | 代表模块和明细截图。 |
| 权限 | 无权角色看不到或不能操作禁止内容，汇总与明细无泄漏。 | 授权角色和拒绝角色的差异验证。 |

## 数据工作台

以下用例用于检查筛选、统计和下钻。按当前任务的实际规则选择适用项。

| ID | 场景 | 验收断言 |
| --- | --- | --- |
| PW-DW-01 | 日期范围只选起始日 | 只选起始日期时，保留上一组已生效条件和结果；不得把半完成范围当成新查询。参照[筛选生命周期](https://supply-chain-pds.zjhyydg.com/playhook/flow/#筛选生命周期)。 |
| PW-DW-01A | 日期范围两端完整 | 起始日与结束日均已确认后，只应用一次完整范围，条件摘要、结果与更新时间一致。 |
| PW-DW-01B | 清除日期范围 | 清除行为按已确认规则独立处理，清空、恢复默认或立即查询的结果明确；不与半选状态混为一谈。 |
| PW-DW-01C | 单日范围 | 若允许用同一天作为起止日期，边界和查询结果符合项目定义。 |
| PW-DW-02 | 矩阵与摘要不同步 | 更改筛选或刷新时，所有相关模块使用同一生效条件；部分更新明确标识。参照[筛选生命周期](https://supply-chain-pds.zjhyydg.com/playhook/flow/#筛选生命周期)。 |
| PW-DW-03 | 重复关联聚合 | 同一实体出现在多个节点时，各节点可分别计关联数；实体总量按契约去重。参照[行、列和合计的语义](https://supply-chain-pds.zjhyydg.com/playhook/architecture/#行列和合计的语义)。 |
| PW-DW-04 | 重叠异常子集 | 异常数与总量关系符合子集定义，不将子集重复叠加到总数。参照[行、列和合计的语义](https://supply-chain-pds.zjhyydg.com/playhook/architecture/#行列和合计的语义)。 |
| PW-DW-05 | 错误下钻范围 | 点击具体单元时只传入该单元条件；替代集合必须有确认范围和可见披露。参照[下钻契约](https://supply-chain-pds.zjhyydg.com/playhook/flow/#下钻契约)。 |
| PW-DW-06 | 部分刷新时间戳 | 一个模块刷新失败或仍用旧值时，时间说明不会暗示所有模块同一时点。参照[指标契约](https://supply-chain-pds.zjhyydg.com/playhook/architecture/#指标契约)。 |
| PW-DW-07 | 错误文字角色 | 统计值、表头、正文和辅助说明分别使用适用文字角色，表格正文不套统计字号。参照[验收原则](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/#验收原则)与[排版基础规范](https://supply-chain-pds.zjhyydg.com/foundation/typography/)。 |

## 异常跟进

以下用例用于检查记录编辑、回显和返回，具体字段及刷新策略按项目规则。

| ID | 场景 | 验收断言 |
| --- | --- | --- |
| PW-EF-01 | 保存范围 | 文案和实际写入范围一致；共享字段与单记录状态变化不混淆。参照[从入口到返回](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)。 |
| PW-EF-02 | 保存失败与重试 | 输入内容保留；失败不会显示成功；重复提交不会产生重复副作用。参照[结果状态](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)。 |
| PW-EF-03 | 取消编辑 | 关闭未保存编辑符合确认/保留草稿规则，取消不会写入。参照[结果状态](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)。 |
| PW-EF-04 | 多层 Dialog 焦点 | 每次关闭最上层后回到所属触发位置，剩余模态维持背景锁定。鼠标关闭后，入口显示适用的指针状态。用 Escape 返回时，入口保留可见的键盘焦点。参照[模态浮层通用标准](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)。 |
| PW-EF-05 | 保存后列表定位 | 页码、滚动与行位置按本项目规则处理；被移除的行有明确焦点落点。参照[从入口到返回](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)。 |
| PW-EF-06 | 权限泄漏 | 无权用户不能通过指标、详情、导出或隐藏入口获取限制数据。参照[依赖筛选与权限](https://supply-chain-pds.zjhyydg.com/playhook/flow/#依赖筛选与权限)。 |
| PW-EF-07 | 重新打开数据 | 重开后显示服务端最新值或清楚标记本地草稿，不能误示旧值为新值。参照[结果状态](https://supply-chain-pds.zjhyydg.com/playhook/flow/#编辑保存与返回)。 |

## 局部调整

以修改一处统计标题为例，先按 L1 核实授权范围和原始数据含义。按 L2 对照统计、表头与明细的文字角色。按 L3、L4 检查链接热区和共用样式。按 L5 代入长标题和窄窗口。

| 场景 | 验收断言 |
| --- | --- |
| 仅改标题 | 标题、辅助说明和可访问名称含义一致，统计值、筛选与点击结果不变。 |
| 同类共用样式 | 对比修改前后的标题、统计、表格与相邻卡片。复用处不应发生未授权变化。 |
| 名称与口径冲突 | 发现统计按异常条数计算却要求改成订单数时，保留原口径，返回 L1 确认统计对象。 |

## 证据记录模板

| 字段 | 记录 |
| --- | --- |
| 页面 / Demo 版本 |  |
| 案例 ID 与用例 |  |
| 浏览器与版本 |  |
| 视口 / DPR |  |
| 用户角色与合成数据说明 |  |
| 执行步骤 |  |
| 实际结果与预期差异 |  |
| 证据文件或链接 |  |
| 状态 | 已验证通过 / 失败 / 未验证 / 不适用（附依据） |
| 后续处理人 / 事项 |  |

状态以真实证据填写。示例表中的断言不是已经运行过的测试报告。

---

# 设计原则

## 清晰优先

用户应快速识别页面层级、当前状态、可执行操作和操作结果。

同一组信息优先靠对齐、字重和间距表示关系。只限制装饰性嵌套。有独立职责的内容区或操作区按需分隔，同组内容省去装饰性内框。副标题、标签和描述只去掉重复或装饰性文字。会影响用户判断、填写或操作的口径、条件和反馈，应放在相关内容或控件旁。

## 高效但不拥挤

默认采用标准密度，适合长时间使用。信息较多时优先通过层级、分组和渐进展示解决，不以持续压缩间距作为主要手段。

## 行为可预期

确认、取消、删除、加载、禁用、报错和关闭逻辑在不同组件中保持一致。

## 中文优先

中文排版、真实业务文案、输入法、日期、金额、搜索和长文本是首要场景，不是英文方案完成后的翻译补充。

## 状态完整

组件必须覆盖其适用的 Default、Hover、Focus Visible、Pressed、Disabled、Loading、Empty、Error 和 Read-only 状态。

## 中性且可主题化

核心体系不承载具体品牌性格。主题能够改变视觉表达，但不能改变组件语义和关键行为。

---

# 中文优先

站点默认语言为 `zh-CN`。中文不是英文界面的翻译层：信息密度、业务表达、输入行为与格式化规则都应以中文业务场景为起点。

## 输入法与组合输入

原生输入控件必须保留 IME composition 的正常流程。在 `compositionstart` 到 `compositionend` 之间，不应把拼音中的中间值当作最终内容提交、搜索或触发破坏性校验；结束组合后再处理最终文本。输入、搜索和表单校验应使用真实中文名称与地址进行验收。

## 日期、数字与金额

日期和数字按 `zh-CN` 的语言环境格式化，并在业务中明确时区、币种和精度。例如金额应显示为 `¥12,345.60`，数量可显示为 `12,345`。格式化不能替代数据语义：存储值、时区和货币单位仍由产品模型决定。

## 长中文文案

中文业务文案可能没有空格，也常包含长商品名、组织名称和操作说明。布局应允许文本自然换行；需要截断时提供完整内容的可访问名称或相邻说明。按钮优先使用清晰的动宾短语，例如“保存修改”，避免在操作已知时使用含糊的“确定”。

## React Aria 与项目规则的边界

React Aria 负责可复用的国际化底座，例如键盘交互、焦点管理、日期与数字国际化以及无障碍语义。项目仍须定义中文内容规则：术语、文案长度、输入法行为、日期展示、金额精度和错误提示。前者不替代后者；组件实现与文档应共同落实这些业务规则。

---

# 基础 Token 总览

Token 把颜色、间距和排版决策变成可复用名称，使 Figma、React 与文档表达同一套规则。PC Design System 使用三层结构：

1. **Foundation Token**：色板、间距、字号等原始尺度。
2. **Semantic Token**：`text.primary`、`surface.page`、`border.focus` 等使用意图。
3. **Component Token**：只在组件有局部契约时定义，例如 Button 高度与圆角。

**Foundation → Semantic → Component → Figma / CSS / React**

## 按主题阅读

- [颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/)：完整色板、语义颜色和状态边界。
- [间距](https://supply-chain-pds.zjhyydg.com/foundation/spacing/)：4 / 8 / 16 / 24 / 32 的关系系统与组件例外。
- [排版与数字](https://supply-chain-pds.zjhyydg.com/foundation/typography/)：十五个文字角色、中文正文、等宽数字与大数单位。
- [Grid](https://supply-chain-pds.zjhyydg.com/components/grid/#数据卡片的四等份栅格)与 [Card](https://supply-chain-pds.zjhyydg.com/components/card/#数据面板)：数据页面的栅格与表面用法。

## 使用边界

业务 UI 优先消费 Semantic Token，例如 `--dg-color-text-primary`、`--dg-color-surface-container`、`--dg-color-border-focus`；组件内部再按需要消费 Component Token。不要在业务样式中直接写色板色值，也不要用 Foundation 色阶替代明确的语义名称。

主题可以覆盖 Semantic Token，并有限覆盖 Component Token；主题不能改变组件语义、尺寸契约、键盘行为或状态规则。

仓库中的[颜色与间距规范](https://github.com/dage211028/dg-pc-design-system/blob/main/docs/superpowers/specs/2026-07-31-foundations-color-spacing-design.md)与[排版规范](https://github.com/dage211028/dg-pc-design-system/blob/main/docs/superpowers/specs/2026-07-31-foundations-typography-design.md)是 2026-07-31 蓝色主题时期的通用版，已存档，保留作历史参考；供应链版的现行依据是本目录下的基础规范页与 Token 源。

---

# 颜色

颜色规则解决企业中后台里“同一种颜色承担多个含义”和“状态只靠经验选色”的问题。完整色板提供稳定原料，Semantic Token 则明确文本、表面、边框、链接、选中与反馈状态的职责。

## 完整色板

Common 包含实白、80% 透明白、三档白色透明层（24% / 16% / 12%，用于深色表面的选中态）、黑和透明；Neutral、Info、Success、Warning、Danger 均采用 **1–10**。数字只表达同一色系内的层级，不直接代表业务用途。Common 色板用 `#RRGGBB` 标注不透明色，有透明度时用 `#RRGGBBAA`，末两位表示 Alpha。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/foundation/colors/)

## 语义应用

页面背景使用 `surface.page`，输入控件和弹层使用实白 `surface.container`，卡片业务面板使用 80% 透明白 `surface.panel`；标题、正文、次要信息、辅助说明或弱化信息和微弱背景上的次要信息分别使用对应的 `text.*`。链接、选中域、反馈和边框状态使用独立 Semantic Token，不从色板临时取色。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/foundation/colors/)

## 应该 / 不应该

| 应该 | 不应该 |
| --- | --- |
| 用 `surface.page` 和 `surface.panel` 区分页面与 80% 透明白业务卡 | 给普通卡片增加装饰性阴影来制造层级 |
| 用 `text.secondary-on-subtle` 表达微弱背景上的次要信息 | 在任意背景上固定使用同一个灰色文字 |
| 用 `feedback.info/success/warning/danger` 表达业务反馈 | 直接把 Brand、Success 等色板值写进业务组件 |
| 为 Hover、Pressed、Focus 使用各自的状态 Token | 只设计 Default，运行时再临时加深颜色 |

## 使用边界

- 文字灰阶为五档：#111111（`text-strong`）、#262626（`text-title`）、#434343（`text-primary`）、#595959（`text-secondary`、`link.default`、`text-secondary-on-subtle`、Tag neutral 文字）、#8C8C8C（`text-tertiary` 辅助说明、弱化信息与输入占位符；`text.disabled`、`icon.disabled` 同值）。页面标题、站点名称和 Dialog / Drawer / Notification / Empty / Steps 的默认标题继续使用 #262626，统一挂 `text-title`。Card 中沿用容器文字色的标题随正文取色。输入占位符使用 `text-tertiary`。使用 `icon-primary` 的图标交互状态保持 #262626。
- Neutral 10（#111111）为主题锚点，链接、选中和焦点使用中性黑阶；Info 6（#4263A0）用于信息提示及[特殊说明链接](https://supply-chain-pds.zjhyydg.com/components/link/#链接颜色怎么选)。
- 旧 `color.brand.*` / `text.brand` 名称为兼容保留，值已映射到主题黑阶；新业务按语义选择，不把蓝色当主题。
- Info、Success、Warning、Danger 的第 6 阶均为已确认锚点；Success、Warning、Danger 只在对应业务语义成立时使用，不作为装饰色。
- 风险色用于需要识别的风险数值、标签和比例段。并列的名称和总数沿用普通文字色，如「风险数 / 总数」只强调风险数。
- Disabled 使用专用语义，不通过透明度降低来模拟。
- 页面背景为 Neutral 2（#F4F3F0）。`surface.panel` 只将底色设为 80% 透明白，卡片内容保持 100% 不透明；`surface.container` 保留实白。普通卡默认无装饰性阴影。

## 状态信息与颜色

工作台校对值为 Danger（异常或风险）`#A3383D`、Warning（跟进或警示）`#B77928`、Success（完成或按时）`#4F7754`、Info（明确信息与操作）`#4263A0`。细分隔线使用 `border-subtle`（`#E5E5E5`）。实现时绑定现有语义或组件 Token。

风险、成功、失败和错误等有业务含义的状态，除了对应语义色，还应有可读文字或能明确区分的形状、图案等线索。例如，用带「待处理」文字的 [Tag](https://supply-chain-pds.zjhyydg.com/components/tag/) 表达状态，或以图例名称和数值说明比例段。颜色换成灰阶后，用户仍应能辨认状态或找到对应项目。具体状态名称与判定条件由业务定义。 [WCAG 2.2 颜色使用](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)

## Hover 表达规则

Hover 应根据交互对象的视觉结构选择反馈属性，不按组件逐个临时配色，也不要求所有组件使用同一种表现。

| 交互对象 | Hover 规则 | 典型组件 |
| --- | --- | --- |
| 实心操作面 | 整个容器切换到同语义色系的 Hover 色；若边框与底色同色，二者同步变化 | Primary Button、Danger Button、当前页码 |
| 纯文字导航或链接 | 只改变文字 / 图标颜色；Link 同时显示下划线，不添加背景 | Link、Line Tabs、文字操作 |
| 描边操作面 | 整个容器增加 `surface.hover`；默认边框保持不变，避免同时出现两套 Hover 强调色 | Secondary Button、Card Tabs、普通页码 |
| 输入型描边控件 | 背景保持不变，只增强边框；Focus、Error、Selected 使用各自语义色，不与 Hover 混用 | Input、Select、DatePicker |
| 纯图标操作 | 使用完整点击区的浅中性背景，不能只改变细小图形颜色 | 清除、关闭、翻页图标按钮 |

补充规则：

- Hover 不改变组件高度、内边距或边框宽度。交互动效按对应组件使用 `motion.duration.fast`、`normal` 或 `slow`。
- Selected 与 Hover 叠加时必须保留选中语义，例如选中 Tabs 仍为主题色，不能回落为中性文字。
- 带子操作的组件先反馈完整父级交互面；只有指针进入关闭等独立点击区时，子操作才叠加自己的 Hover。
- 浅底 Tag 等静态信息组件没有整体 Hover；只有其可操作部分提供反馈。

该分类参考了 [Material 3 States](https://m3.material.io/foundations/interaction/states/overview)、[Atlassian 交互表面](https://atlassian.design/foundations/elevation/)、[Carbon Button states](https://carbondesignsystem.com/components/button/style/) 与 [Ant Design Tabs Tokens](https://ant.design/components/tabs/)。

## Figma 与 CSS 映射

| 使用意图 | Figma Variable | CSS Variable |
| --- | --- | --- |
| 页面背景 | `color/surface/page` | `--dg-color-surface-page` |
| 容器背景 | `color/surface/container` | `--dg-color-surface-container` |
| 标题文字 | `color/text/title` | `--dg-color-text-title` |
| 正文文字 | `color/text/primary` | `--dg-color-text-primary` |
| 次要文字 | `color/text/secondary` | `--dg-color-text-secondary` |
| 辅助说明文字 | `color/text/tertiary` | `--dg-color-text-tertiary` |
| 焦点边框 | `color/border/focus` | `--dg-color-border-focus` |
| 选中强调 | `color/selection/accent` | `--dg-color-selection-accent` |

仓库中的[颜色与间距规范（2026-07-31，已存档）](https://github.com/dage211028/dg-pc-design-system/blob/main/docs/superpowers/specs/2026-07-31-foundations-color-spacing-design.md)是蓝色主题时期的通用版，保留作历史参考，不再作为现行依据；供应链版的现行依据是本页与 Token 源。

---

# 排版与数字

排版规则解决中文层级、数据对齐和大数单位在不同页面中各自发挥的问题。十五个角色覆盖标题、正文、标签、代码和数据；数字格式同时区分必须完整显示的业务值与允许缩写的概览值。

## 排版角色

中文界面默认正文为 14 / 22、400；强调只提升到 500，不用过重字重制造层级。大标题与关键数字使用 300（PingFang SC Light）：20 / 28、24 / 32、28 / 36、36 / 44；16 / 24 小标题使用 500，中文单位使用 400。数据角色按信息层级选用：关键指标主数值为 36 / 44（`data-large`），模块核心数据为 28 / 36（`data-medium`），状态统计为 24 / 32（`data-small`），独立次级统计为 20 / 28（`data-xsmall`），紧凑细分为 16 / 24（`data-compact`）。全部 `data-*` 角色启用等宽数字。`caption-small`（10 / 14）仅用于工作台、看板的异常简述等微缩辅助信息，不用于正文或标题。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/foundation/typography/)

## 看板与密集数据的排版角色

| 信息角色 | 字号 / 字重 / 行高 | 排版角色 |
| --- | ---: | --- |
| 总览主指标 | 36 / 300 / 44 | `typography/data-large` |
| 模块核心数据 | 28 / 300 / 36 | `typography/data-medium` |
| 处理模块状态统计 | 24 / 300 / 32 | `typography/data-small` |
| 卡内独立次级统计 | 20 / 300 / 28 | `typography/data-xsmall` |
| 卡内紧凑细分 | 16 / 400 / 24 | `typography/data-compact` |
| 模块标题 | 16 / 500 / 24 | `typography/title-small` |
| 卡片标题 | 14 / 500 / 22 | `typography/body-strong` |
| 列表标题、正文、表头、明细、常规操作 | 12 / 400 / 18 | `typography/caption` |
| 异常简述 | 10 / 400 / 14 | `typography/caption-small` |

异常简述放在所属状态或分类下方，按需要换行。

## 数字与单位

金额、数量、比例、日期和时间在表格中右对齐，并使用等宽数字。工作台统计字号达到 20px 时，数字与中文业务单位分开排版，用样式留 4px。更小的数字与单位连续显示，例如「12款」。百分号、复合单位、小数精度按对应数据格式。读屏应能连贯读出数字和单位。

供应链工作台统计及明细中的缺失值、未接入值或无法计算的比例显示半角短横 `-`（U+002D）。真实计数为零显示 `0`；分母有效且分子为零显示 `0%`，分母为零显示 `-`。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/foundation/typography/)

## 应该 / 不应该

| 应该 | 不应该 |
| --- | --- |
| 中文正文使用 14 / 22，标题使用已批准角色 | 创建未经批准的紧凑正文行高 |
| 金额、订单、财务和导出值完整显示 | 在必须精确读取的场景使用概览缩写 |
| 概览可以使用 `万`、`亿`、`万亿`，并提供完整值 | 使用英文单字母或有地域歧义的大数单位 |
| URL、Token、订单号允许在任意位置换行 | 让长标识符撑出页面横向滚动 |

## 使用边界

- 常规页面正文使用 `body`。工作台中的紧凑文字按[看板与密集数据的排版角色](https://supply-chain-pds.zjhyydg.com/foundation/typography/#看板与密集数据的排版角色)选用。
- `body-strong` 用于局部强调，不把整段正文全部加粗。
- 全部 `data-*` 角色启用 `tabular-nums` 和数字特性；中文单位继承基础中文字体（Web 默认首选 PingFang SC）。
- Compact 仅用于概览，页面必须通过可见明细或 `title` 提供完整值。

## Figma 与 CSS 映射

| 角色 | Figma Text Style | CSS Variable 前缀 |
| --- | --- | --- |
| 正文 | `typography/body` | `--dg-typography-body-*` |
| 正文强调 | `typography/body-strong` | `--dg-typography-body-strong-*` |
| 页面主标题 | `typography/title-large` | `--dg-typography-title-large-*` |
| 关键数据 | `typography/data-large` | `--dg-typography-data-large-*` |
| 模块核心数据 | `typography/data-medium` | `--dg-typography-data-medium-*` |
| 状态统计 | `typography/data-small` | `--dg-typography-data-small-*` |
| 独立次级统计 | `typography/data-xsmall` | `--dg-typography-data-xsmall-*` |
| 紧凑细分 | `typography/data-compact` | `--dg-typography-data-compact-*` |
| 大数据单位 | `typography/data-unit-large` | `--dg-typography-data-unit-large-*` |
| 微缩辅助文字 | `typography/caption-small` | `--dg-typography-caption-small-*` |

`data-medium`、`data-small`、`data-xsmall`、`data-compact` 与 `caption-small` 的 Figma Text Style 尚未写入，`data-large` 在 Figma 中仍是 32 / 40；样式定义已随 Token 源生成在 `packages/tokens/dist/figma-text-styles.json`；按当前口径暂不同步 Figma，需要时另行提出。

Web 与 Figma 的界面中文字均以 PingFang SC 为首选：Web 的基础字体栈以 `"PingFang SC"` 开头，并保留系统、Noto 与 Emoji 回退；数据角色使用 `font.family.numeric`，中文单位继承基础中文字体。由于当前 Figma 字体环境不提供 SFMono-Regular，`typography/code` 明确使用 JetBrains Mono Regular 作为仅限 Figma 的回退。Web 仍使用生成的 SFMono-Regular / 系统等宽字体栈，不在业务页面单独指定字体。

仓库中的[排版规范（2026-07-31，已存档）](https://github.com/dage211028/dg-pc-design-system/blob/main/docs/superpowers/specs/2026-07-31-foundations-typography-design.md)是蓝色主题时期的通用版，保留作历史参考，不再作为现行依据；供应链版的现行依据是本页与 Token 源。

---

# 间距

间距规则解决页面密度不稳定、同组关系不清和模块层级依赖个人感觉的问题。页面关系采用 **4 / 8 / 16 / 24 / 32**：距离越小，内容关系越紧密；内容切换越明显，间距越大。

## 关系系统

| 间距 | 默认关系 |
| --- | --- |
| 4 | 标签到控件、强关联的上下文 |
| 8 | 同一操作组或同一信息组 |
| 16 | 表单项分隔、卡片内边距 |
| 24 | 相关模块之间 |
| 32 | 页面区段或内容主题切换 |

[在线交互示例](https://supply-chain-pds.zjhyydg.com/foundation/spacing/)

## 应该 / 不应该

| 应该 | 不应该 |
| --- | --- |
| 先判断内容关系，再选择 4 / 8 / 16 / 24 / 32 | 为了“看起来差不多”任意填写间距 |
| 同一页面重复使用一致的关系模式 | 同级卡片使用不同内边距 |
| 让 32 表达区段切换，让 24 表达相关模块分隔 | 把所有纵向空白都设置为 16 |
| 将 2 / 6 / 12 限制在组件内部的精细结构 | 把组件例外提升为页面布局默认值 |

## 使用边界

Foundation 仍提供 `0 / 2 / 4 / 6 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48`，但页面默认关系只使用 4 / 8 / 16 / 24 / 32。2 / 6 / 12 仅用于紧凑图标或控件内部结构；20 / 40 / 48 只在明确尺寸或更大空间需求中使用。Focus 使用组件本体边框或内描边，不占用额外间距。

## 数据页面间距

| 关系 | 尺寸 |
| --- | ---: |
| 模块纵向间隔 | 32px |
| 外卡常规内边距、卡片间槽宽 | 16px |
| 比例条至关联状态列表 | 16px，由相邻一侧负责 |
| 筛选控件之间 | 8px |
| 筛选标题左距、同字数标题到内容首字 | 12px |
| 状态行 | 最小 56px，常见上下各 8px |

检查的是相邻内容的实际视觉距离，计算时包含文字基线、内边距与图标右距。

## 圆角与分割线

卡片、按钮、提示、弹窗及其他矩形表面统一直角。Radio 指示器、Switch轨道和滑块、圆形头像、加载指示器保圆，图标自然轮廓保持。

同一信息组优先用字重和间距，减少装饰性分割线；表格行线、输入边框和确有分区作用的线保留。订单概览中“本月订单”和“待审核”之间使用1px竖线，上下各留24px，不顶满容器。

## Figma 与 CSS 映射

Figma 中使用 `space/4`、`space/8`、`space/16`、`space/24`、`space/32` Variable 绑定 Auto Layout 的 Gap 或 Padding；Web 中使用同名 CSS Variable：

```css
.form-item { gap: var(--dg-space-4); }
.action-group { gap: var(--dg-space-8); }
.card { padding: var(--dg-space-16); }
.module-stack { gap: var(--dg-space-24); }
.page-sections { gap: var(--dg-space-32); }
```

仓库中的[颜色与间距规范（2026-07-31，已存档）](https://github.com/dage211028/dg-pc-design-system/blob/main/docs/superpowers/specs/2026-07-31-foundations-color-spacing-design.md)是蓝色主题时期的通用版，保留作历史参考，不再作为现行依据；供应链版的现行依据是本页与 Token 源。

---

# Breadcrumb 面包屑

Breadcrumb 表达当前页面在信息架构中的层级，并让用户访问祖先页面。正式组件已在 `@dg-pc/components` 提供；Figma 正式组件与 mapping 已完成并通过 Sol 独立验收。

Breadcrumb 只表达当前页面的信息架构层级。它不承担浏览历史返回、Tabs、Menu、Steps、路由解析或业务数据组织；页面标题、订单字段等只是使用场景。

组件用原生链接表达可跳转的祖先项，用 `aria-hidden` 的斜杠 glyph 表达结构性分隔（两侧各 `--dg-space-4`），最后一项始终为纯文本并带有 `aria-current="page"`。祖先项默认使用中性色；Hover 使用主题色并显示下划线，Focus Visible 保持主文本色与下划线，键盘焦点由组件内部反馈表达，无外部焦点环。显式折叠（`collapsed`）保留首项、直接父级和当前页，中间层级以原生展开控件查看，浮层内祖先链接保持原顺序且键盘可达。

## 概览

- 两级、三级与四级以上的真实中文路径；包含嵌套订单详情页面。
- 祖先项默认使用 `color.text.secondary`；Hover 使用 `color.text.brand`；Focus Visible 与当前页使用 `color.text.primary`。
- 展示 Default、Hover、Focus Visible 与 Current；Hover / Focus 静态样本均为 Demo-only，交互样本支持鼠标与键盘体验。
- 不超过 8 个汉字的常见层级完整显示；长名称单行截断（单项约 `9em` 视觉基准），完整名称保留在可访问名称与 `title` 中；路径与折叠浮层都不产生水平溢出。
- 示例祖先链接的导航目标仅为 Demo 演示锚点，不代表真实业务路由。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/breadcrumb/)

## API

| Prop | Contract |
| --- | --- |
| `items` | 必填有序层级；每项含 `label`，祖先项可含 `href`。最后一项由顺序确定为当前页，即使携带 `href` 也忽略。 |
| `collapsed` | 显式折叠长路径；默认 `false`。仅展示行为，无自动折叠阈值。 |
| `aria-label` | 路径可访问名称，默认"面包屑"。 |

`BreadcrumbItem`: `{ label: string; href?: string }`。

行为细则：`items` 为空不渲染；仅一项时只渲染当前页文本；祖先缺少 `href` 时渲染为纯文本；重复 `label` 允许，渲染 key 由组件内部按位置生成。

不提供尺寸变体、主题色模式、图标分隔符、返回按钮、业务插槽、路由集成或自动折叠算法。580px 折叠样例仅为 Demo 展示容器宽度，不是组件固定宽度、断点或公开 API。

Figma 正式组件包含 `Collapsed=No / Yes` 两个变体，并以三项设计预览文字属性对应首项、直接父级和当前页；展开浮层仍是 React 的运行时行为，不制造额外 Variant。Library 与 Code Connect 尚未发布。

---

# Button 按钮

## 概览

Button 用于触发立即执行的操作，例如保存、提交、创建、确认、取消或打开流程。不要把它用于跳转到另一个资源、被动状态展示，或在同一操作组放置多个相互竞争的 Primary 操作。

## Anatomy

Button 由可选的开始图标、操作标签、可选的结束图标和 Loading 指示器构成。Loading 指示器不参与可访问名称；标签始终保留，以便辅助技术仍能读出当前操作。

## 类型与尺寸

| 类型 | 用途 |
| --- | --- |
| Primary | 当前任务中唯一最重要的操作 |
| Secondary | 次要操作、返回或取消 |
| Danger | 删除等不可逆或高风险操作 |

| 尺寸 | 高度 |
| --- | --- |
| Small | 24 px |
| Medium | 32 px（默认） |
| Large | 40 px |

默认值为 `variant="secondary"`、`size="medium"`、`disabled={false}`、`loading={false}`。

## 状态矩阵

| 状态 | 反馈与行为 |
| --- | --- |
| Default | 可执行的初始状态 |
| Hover | Primary / Danger 改变整个实心容器；Secondary 增加整块浅背景并保持默认边框 |
| Pressed | 按下时的即时反馈 |
| Focus Visible | 键盘导航或键盘操作后焦点返回时，复用对应类型的 Hover 视觉，保持原有尺寸。指针操作后返回按钮时，按指针当前位置显示对应状态 |
| Disabled | 不可执行，不响应激活 |
| Loading | 保持宽度、禁止重复激活，并保留标签的可访问名称 |

Hover、Pressed 和 Focus Visible 是运行时状态，不是 React Props；Focus Visible 复用 Hover 视觉，不进入 Figma Variant 轴。

## 内容规则

使用简洁、明确的中文动宾短语，例如“保存修改”“创建商品”“删除记录”。当动作已知时，避免使用“确定”。常规文案优先控制在 2–6 个汉字；7–10 个汉字只在需要补足动作含义时使用；超过 10 个汉字时优先改写文案或调整布局。Button 保持单行，不主动换行，也不使用省略号截断。

按钮可包含开始图标、结束图标或两者；默认使用 `@dg-pc/icons` 导出的正式 DG Icon。图标使用 `currentColor` 跟随文字颜色，应增强理解，不应取代标签；当 Button 有文字标签时，图标为装饰性内容，默认使用 `aria-hidden`。v0.1 不提供纯图标 Button。

Button 默认使用内容自适应宽度。满宽由外部布局控制，仅用于登录等窄表单或狭窄卡片中的唯一主操作，不增加单独 Variant。

## 行为规则

Button 基于原生 `button` 语义：键盘聚焦后可通过 `Enter` 或 `Space` 触发。`disabled` 与 `loading` 都会阻止激活；`loading` 使用 `aria-busy` 表达处理中状态，不应使布局收缩或丢失当前操作名称。

相邻按钮使用 8 px 间距，每个操作组只保留一个 Primary。左对齐工具栏中 Primary 在左；右对齐的表单或弹窗底部中 Primary 在右。危险确认使用 Danger 替代 Primary，不同时出现两者。跳转页面或打开资源使用 Link，不使用 Button。

## Demo

### 基础类型

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/button/)

### 尺寸与状态

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/button/)

### 图标、长文案与使用边界

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/button/)

## Tokens

Button 使用 `--dg-button-height-small`、`--dg-button-height-medium`、`--dg-button-height-large` 与 `--dg-button-radius` 定义局部尺寸；颜色、间距、动效与内部 Focus 来自语义和 Foundation Tokens。详见 [Tokens](https://supply-chain-pds.zjhyydg.com/foundation/tokens/)。

## API 与 Figma

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `variant` | `primary`、`secondary`、`danger` | `secondary` |
| `size` | `small`、`medium`、`large` | `medium` |
| `disabled` | 禁止激活 | `false` |
| `loading` | 显示加载并禁止重复激活 | `false` |
| `startIcon` / `endIcon` | 可选图标槽位 | — |
| `children` | 操作标签 | — |
| `type` | 原生 Button 类型 | `button` |
| `onPress` | 支持鼠标、触控和键盘的激活回调 | — |

组件同时透传 React Aria Button 的标准表单和无障碍属性，例如 `form`、`name`、`value`、`autoFocus`、`aria-label` 与 `aria-describedby`；视觉样式仍由组件内部控制。

Figma 的 `Type`、`Size`、`Disabled`、`Loading`、`Start Icon`、`End Icon` 与 `Label` 分别映射到对应 React API。查看[授权的 Figma 文件](https://www.figma.com/design/iyuQeUsUasVUlWIFUPIKrJ/PC-Design-System?m=auto&t=9AifZaKxb9OswobF-6)；权威 Contract 位于仓库的 `specs/component-contracts/button.md`。

---

# Card 卡片

状态：已完成。Contract、React、Token、中文 Demo、自动化测试、Figma 10 个正式视觉变体、真实 Slot 场景与 mapping 已形成闭环；文字、颜色和几何审计已验证。旧 Card 组件集与实例连接仍按保护规则保留；Code Connect 尚未创建或发布。2026-11-24 新增的 `plain` 表面（运行时默认）已在代码、Token、契约与 Demo 中完成，Figma 的 Surface / State 区块尚未写入这一组，登记在 `figma/mappings/card.json` 的 `figmaPending`。

Card 是相关内容与操作的通用表面容器。它只定义表面、边界、键盘焦点、选中和可组合结构；不内置商品字段、素材字段、图片比例、标签位置、选择控件或瀑布流布局。

## 三种表面

- `plain`（默认）：白底，无描边、无投影，适合暖灰页面背景上的内容容器。它保留 1px 透明本体描边，以便 Hover、Focus 或 Selected 时只切换颜色、不改变几何。
- `outlined`：白底、1px 中性描边，适合白色背景、密集列表和对象选择。
- `elevated`：白底、轻投影，默认无可见描边，适合浅灰页面上需要与背景分层的独立内容区。

白色卡片放在页面背景上时默认不加描边，也不加装饰性投影；需要靠描边划清边界时显式使用 `outlined`。Hover 不上浮：Plain 只显现本体中性描边，Outlined 仅加强描边，Elevated 仅轻微加强投影。键盘 Focus 与 Selected 都只使用 Card 本体的 1px Brand 描边，不增加外框、halo 或 `outline-offset`。

## 数据面板

暖灰页面背景上的内容外卡使用 `plain` 和 `surface.panel`，表面为 80% 白底、直角，透明度只作用于底色。正文、数据和明细放在卡内，页面底色上只放模块标题和少量说明。细分隔线使用 `border-subtle`。输入控件、弹层按各自组件表面取色。

卡内的信息顺序与统计关系见 [L2](https://supply-chain-pds.zjhyydg.com/playhook/architecture/#工作台布局与信息角色)。比例条与状态列表的间距沿用[数据页面间距](https://supply-chain-pds.zjhyydg.com/foundation/spacing/#数据页面间距)。

有操作的卡内数值和状态行使用与其语义一致的反馈。悬停时保持字号、字重和尺寸，手型光标限于实际操作区。右侧箭头放在行尾，状态名称与数量沿同一轴对齐，检查数量到三位数时仍能完整显示。可选统计块沿用 Card 的选中反馈。

## 结构与组合边界

`CardMedia`、`CardHeader`、`CardBody`、`CardFooter` 是自由组合的结构区。`CardFooter divided` 才会增加分割线；Card 本身不预设底部操作。

Header 与 Body 默认视为同一信息组，不使用分割线。两者共用一条 16px 内容轴；Header 与 Body 同时出现时只保留 8px 组内间距，避免 Header 下方和 Body 上方各留 16px 形成双重空白。若 Header 使用 Checkbox，Body 文本应与 Checkbox label 对齐。

Card 不固定业务宽高。宽度由父级容器或栅格控制，高度随 Slot 内容增长；等高仅由父级布局统一。Figma 候选的 320px 是拖入时初始宽度，空 Body Slot 的 72px 是设计时投放区，不是运行时 `width` 或 `min-height`。

本 Demo 只展示基础 Card：Surface、State、Body / Header / Footer / Media 的组合，以及复用 Checkbox 的可选择对象。上图下文使用 Media Slot；左图右文在 Body Slot 内组合横向内容，不新增 Card 布局属性。图片比例、图片叠加 Tag、标题字段、价格、素材尺寸和操作组合均属于业务层；商品卡、素材卡与瀑布流 / Gallery 留给后续业务组件，不作为当前基础 Card Demo。

可选择对象使用 `selected` 呈现表面状态，并直接组合正式 `Checkbox` 或 `Radio` 承担选择语义与交互；Card 不私造选择控件。`interactive` 只适用于没有嵌套按钮、链接或选择控件的整卡点击场景。

选择型 Card 可以由业务层让非操作区域点击后同步 `selected` 与正式 Checkbox；Card 根节点保持 `role="group"`，不额外获得 `tabIndex` 或 `interactive`。Button、Link、Checkbox 及其 label 必须排除在整卡选择热区之外。若整卡另有打开或跳转主行为，选择只保留 Checkbox，避免一次点击同时触发两种语义。

Figma 页面位于“05 数据展示”分类下，页面区块与本 Demo 固定一一对应：`00 Overview`、`01 Component`、`02 Demo / Surface`、`03 Demo / State`、`04 Demo / Structure`、`05 Demo / Selectable`。映射和后续检查以 `figma/mappings/card.json` 中的真实节点 ID 为准。本 Demo 的 Surface 与 State 区块各展示 Plain、Outlined、Elevated 三组；Figma 现有两组，Plain 待写入。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/card/)

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `surface` | `plain` / `outlined` / `elevated` | `plain` |
| `interactive` | 将 Card 根节点变为可聚焦的整卡 Press 入口 | `false` |
| `selected` | 仅表达 Card 的选中表面，不创建选择控件 | `false` |
| `disabled` | 禁用 Card 根节点的 Press 交互 | `false` |
| `role` | `article` / `button` / `group` / `option` 的业务语义 | — |
| `CardFooter divided` | 是否为 Footer 添加结构分割线 | `false` |

完整权威 Contract 位于 `specs/component-contracts/card.md`。

---

# Cascader 级联选择

## 概览

Cascader 用于选择有父子关系的一条或多条完整路径。它支持二级、三级及更深层级。初次展开只展示一级的一整列；进入分支后，保留已有列并在右侧新增下一整列，下拉框随可见层级逐列增宽。

## 中文场景与渐进展开

收货地址演示三级路径，商品类目和组织部门演示二级路径。可搜索场景直接在触发输入框中输入，不在下拉内另加一行。有查询时，匹配结果以完整路径扁平展示。多选支持父子级联动、半选和搜索结果勾选。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/cascader/)

## 字段、选项与数据状态

字段支持 Default、Hover、Focus / Open、Disabled、Error；Focus / Open 仅切换触发控件本体的 1 px Brand 边框，不改变外部尺寸；选项支持 Hover / Keyboard Focus、活动路径 / 已选、Disabled。Loading、Empty 和 Load Error 位于面板内，不会错误地把字段变成校验错误。Empty 与搜索无结果复用 `Empty size="compact"`；Load Error 使用 `TriangleAlertFilledIcon` 与错误文本，并保留可选的“重新加载”操作。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/cascader/)

## 键盘

上下方向键在当前列移动；右方向键或 Enter 进入子级；左方向键回到上级；选择叶子提交。Esc、Tab 或点击外部关闭。Disabled 节点会被跳过。

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `options` | 递归层级选项，支持 `children`、`keywords`、`disabled` | 必填 |
| `selectionMode` | `single` 或 `multiple` | `single` |
| `value` / `defaultValue` | 单选为一条路径或 `null`；多选为路径数组 | — |
| `onChange` | 返回 Key 路径与完整选项路径 | — |
| `size` | `small`、`medium`、`large` | `medium` |
| `searchable` | 在触发输入框搜索完整路径 | `false` |
| `clearable` | 有值时提供清除 | `false` |
| `loading` / `loadError` | 面板数据状态 | — |
| `disabled` / `invalid` / `required` | 字段状态与表单语义 | `false` |

完整权威 Contract 位于 `specs/component-contracts/cascader.md`。

---

# Checkbox 复选框

## 概览

Checkbox 用于选择互不排斥的多个项目，或确认一项独立协议。本轮包含独立 Checkbox、Checkbox Group，以及全选场景需要的 Checked / Indeterminate 表达。树形父子级联属于后续 Tree。

## 基础结构与状态

框体固定为 16 × 16 px，与标签间隔 8 px，单项最小热区高度 32 px。中文标签使用正文 14/22，长标签换行后与文字首行左对齐。

选中和半选使用 Brand 6；选中态 Hover / Pressed 使用 Brand 7 / Brand 8；普通 Hover 只增强中性边框；Focus Visible 复用当前选中/半选与 Hover 的内部反馈，不改变几何。Disabled 不响应 Hover。必选 Error 只在当前值无效且未选时出现，勾选后红框和错误文案立即清除。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/checkbox/)

## Checkbox Group 与全选

Group 支持横向和纵向排列。横向项目间隔 24 px并允许换行，纵向间隔 8 px。全选 Checkbox 是普通 Checkbox 的业务组合：根据可用项计算 `checked` 和 `indeterminate`，Disabled 项不参与全选计算且原有值保持不变。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/checkbox/)

## 表格批量选择与协议必选

表格表头全选遵循相同规则。权限和表格中的无限层级、远程分页或未加载数据边界由业务层管理，基础 Checkbox 不假装知道完整集合。协议场景可在提交时触发校验；用户勾选后立即恢复普通 Checked。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/checkbox/)

## API

### Checkbox

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `children` | 标签内容 | 必填 |
| `checked` / `defaultChecked` | 受控 / 非受控状态 | `false` |
| `onChange` | 选中状态变化 | — |
| `indeterminate` | 半选视觉 | `false` |
| `disabled` | 禁用状态 | `false` |
| `invalid` / `errorMessage` | 无效状态与中文错误文案 | `false` / — |
| `description` | 辅助说明 | — |
| `name` / `value` | 表单与 Group 值 | — |

### CheckboxGroup

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `children` | Checkbox 子项 | 必填 |
| `label` | 组标题 | — |
| `orientation` | `horizontal` / `vertical` | `vertical` |
| `value` / `defaultValue` | 字符串数组 | — |
| `onChange` | 组值变化 | — |
| `disabled` / `invalid` / `required` | 组级状态 | `false` |
| `description` / `errorMessage` | 组级说明与错误 | — |

完整权威 Contract 位于 `specs/component-contracts/checkbox.md`。

---

# DatePicker 日期选择器

## 概览

DatePicker 用于选择日期、日期时间、月份、年份或周；日期范围使用独立的 `DateRangePicker`。本组件暂不包含多日期选择。触发框只负责展示和唤起面板，不支持自由输入，避免无效日期格式进入业务数据。

## 基础结构、尺寸与状态

Small / Medium / Large 高度分别为 24 / 32 / 40 px，与 Input 和 Select 保持一致。标签、说明和错误文案位于控件外部；错误边框与错误文字使用 Danger 6。Disabled 不响应悬停和展开；ReadOnly 保留正常内容可读性，但不打开面板。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/date-picker/)

## 日期范围

范围选择使用双月面板，第一次选择起点，第二次选择终点；反向选择时组件自动按时间先后排序。展示格式统一为 `2026-08-14 至 2026-08-20`，避免日期内部连字符与范围分隔符混淆。选择结束日期后立即提交并关闭面板。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/date-picker/)

## 日期时间、月份、年份与周

`picker="datetime"` 在日期旁提供时、分选择，点击“确定”后提交；`minuteStep` 控制分钟步长。月份、年份和周在选中后立即提交。周选择遵循 ISO 8601，以周一为每周第一天，值格式为 `YYYY-Www`。

日期时间是一个组合面板：投影只由最外层面板提供一层，内部日期子面板与时间子面板不叠加投影；日期/时间之间使用分隔线表达结构。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/date-picker/)

## 图标与键盘操作

触发框和面板导航只引用 Icon 组件中的 `CalendarIcon`、`ChevronLeftIcon`、`ChevronRightIcon`、`ChevronsLeftIcon`、`ChevronsRightIcon` 与 `CircleXIcon`，不在 DatePicker 内复制 SVG。日期网格支持方向键、Home / End 和 PageUp / PageDown；Escape 关闭面板并将焦点返回触发框。

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `picker` | `date`、`datetime`、`month`、`year` 或 `week` | `date` |
| `size` | `small`、`medium` 或 `large` | `medium` |
| `value` / `defaultValue` / `onChange` | 对应类型的字符串值；清空为 `null` | — |
| `minuteStep` | 日期时间选择的分钟步长 | `1` |
| `min` / `max` | 可选择的最小、最大日期边界 | — |
| `isDateUnavailable` | 自定义不可选日期判断 | — |
| `clearable` | 有值时提供清除操作 | `false` |
| `disabled` / `readOnly` / `invalid` | 禁用、只读与错误状态 | `false` |

`DateRangePicker` 的值为 `{ start: 'YYYY-MM-DD', end: 'YYYY-MM-DD' }`。完整权威 Contract 位于 `specs/component-contracts/date-picker.md`。

---

# Dialog 对话框

当前已完成正式闭环：Contract、Dialog Token、React API、13 场景 Demo、行为测试、Figma 组件 set 与 mapping 均已对齐。2026-10-12 回补分步任务组合并通过技术验证。Figma 组件页面保留规范和静态场景，运行时行为由 React 实现；正式组件 set 为 `1247:9951`，辅助语义图标 set 为 `1237:7001`。

尺寸默认值需注意：代码默认使用 Medium；由于 Figma 现有 Variant 默认值无法通过当前工具 API 改写，Figma 插入时默认显示 Small，请按实际场景选择 Size，不影响三种尺寸能力。

## 整体预览

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/dialog/)

## 本轮观察重点

- 基础结构是否覆盖默认、无底部操作和自定义操作区。
- 任务型场景是否覆盖表单异步提交、数据请求加载、长内容滚动和分步任务。
- 确认与状态是否覆盖普通确认、危险确认、信息、成功、警告和错误；这些是行为示例，不代表所有 Dialog 都必须有相同的信息层级。
- 文案根据 Dialog 的实际可用内容宽度自然换行，不为单条文案设置固定宽度。

## 尺寸与选用

| 类型 | 何时使用 | 尺寸规则 |
| --- | --- | --- |
| 固定宽度 | 确认、简短提示、常规表单 | 使用 `Small 400px`、`Medium 520px` 或 `Large 720px`，留白不足时按可用宽度收窄。高度随内容增长。 |
| 自适应宽高 | 多列明细、内容长短和宽度差异明显的预览 | 内容决定宽高。最大宽度取**可视区域宽度的 90%**、扣除左右安全留白后的可用宽度以及场景设定的更小上限中的最小值。 |

两种类型均沿用现有 Dialog 高度上限。桌面视口顶部和底部各留 48px，**最大高度为可视高度减 96px**。内容短时按实际高度展示。达到高度上限仍放不下时，正文在 Body 内纵向滚动，标题和底部操作保持可见。

「基础用法」演示固定宽度。「自适应宽高」是使用现有 Dialog 布局扩展点实现的组合示例，适合按内容调整尺寸的场景。组件的 `size` 仍用于选择三档固定宽度。

## 信息层级约定

- 标题和正文是默认组合。副标题是可选插槽，仅当它提供了正文之外的新信息时使用；不能为了填充结构重复正文。
- 灰底摘要、状态块和提示块不是默认结构。只有当信息需要与正文明确分组，或确实需要强调状态时才使用。
- 普通确认使用标题加一段正文；危险确认使用标题加一段唯一风险正文。不要同时用副标题、正文和重复的灰底提示描述同一件事。
- 信息、成功、警告、错误示例使用标题、图标和一段正文，不再叠加两层说明。
- 加载态只保留关闭入口，不放置取消或其他底部操作，避免把“等待数据”误解为可提交任务。

## 分步任务组合

分步任务复用正式 Steps、Field、Input 和 Button，依次填写基本信息、核对资料并显示完成结果。空白名称不能继续；返回保留已填内容，关闭后重新打开重置流程。步骤条只展示进度，调用侧负责数据和校验；示例不提交真实业务数据。

Figma 的第十三场景为 `2642:857`，使用真实 Dialog Body / Footer Slot 和已连接的 Steps / Button 实例；步骤内容在窄容器内横向滚动。此次组合没有新增 Dialog 或 Steps 属性，技术证据见 `figma/mappings/evidence/dialog-steps-20261012.json`。

## 模态浮层通用标准

以下规则同时适用于后续 Dialog、Drawer、图片预览及其他会阻断页面操作的模态浮层：

1. 打开时，遮罩覆盖整个浏览器可视区域直至边缘。背景页面的滚动条隐藏，背景不可滚动；原有滚动位置和滚动条占用的布局空间保留，页面内容与固定顶栏不发生横向跳动。
2. 嵌套弹窗关闭内层后，背景仍保持锁定。最后一层关闭后，恢复背景滚动能力和打开前的滚动条状态，页面停在原来的滚动位置。
3. Header、Body、Footer 分区。需要纵向滚动的正文在 Body 内滚动，表格等内容保留各自的滚动条和滚动能力。Header、Footer 位于滚动区之外，Body 保留底部安全区和滚动定位余量。
4. Header 与 Footer 不覆盖正文；窗口变矮、字段聚焦或错误信息出现时，完整字段状态必须仍可滚动到可见区域。
5. 关闭后将焦点交还实际打开弹窗的触发器。列表中关闭行编辑时，回到该行的操作。触发器已因本次操作移除时，由调用侧把焦点放到下一处有意义的位置，例如相邻可操作行或列表入口。按关闭动作的输入方式显示反馈。指针关闭后，原入口仅显示当前适用的指针或业务状态。键盘关闭后，原入口显示组件自身的可见焦点。
6. 初始焦点按任务选择。长内容列表可先聚焦标题，直接编辑可先聚焦首个可填写字段，危险操作优先聚焦安全操作。自动聚焦沿用打开动作的输入方式，字段自身的编辑态仍按字段规范显示。异步提交期间阻止重复提交和误关闭。
7. 组合验收时，检查弹窗有可读名称，`Tab` 和 `Shift+Tab` 的焦点停留在当前模态内；可关闭的普通模态可用 `Escape` 关闭。分别用指针和键盘打开、关闭，核对实际焦点和显示状态。组合路径中途切换输入方式时，以当前动作判断。 [WAI-ARIA APG 模态弹窗模式](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

上方「长内容滚动」示例演示正文滚动时标题和操作区保持可见。从列表打开行编辑时，保存结果在原行回显，保留列表页码和滚动位置，关闭后按本节焦点规则返回原行。

## 表格弹窗宽度与横滚

需要在弹窗中完整阅读多列表格时，先按可读列宽计算表格所需宽度，再加上 Dialog 内容区的左右内边距，得到弹窗目标宽度。宽度上限按[自适应宽高规则](https://supply-chain-pds.zjhyydg.com/components/dialog/#尺寸与选用)计算。

- **Dialog 负责外框。** 组合层将目标宽度传给弹窗布局，并按可用上限限制外框。整个弹窗和背景页面不横滚，标题和操作区位于表格滚动区之外，背景滚动按[模态浮层通用标准](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)处理。常规确认与编辑弹窗按各自任务选择尺寸。
- **Table 负责列宽和横滚。** 只有达到上限且内容仍放不下时，才开启表格内部横滚。表头可读宽度及右侧操作列按 [Table 使用约束](https://supply-chain-pds.zjhyydg.com/components/table/#使用约束)执行。

假设弹窗实际可用上限为 960px，内容区左右内边距合计 48px。

| 情况 | 表格所需宽度 | 弹窗实际宽度 | 处理结果 |
| --- | ---: | ---: | --- |
| 内容放得下 | 880px | 928px | 完整展示各列 |
| 达到上限后仍放不下 | 1120px | 960px | 内容区剩 912px，由表格容器横滚，右侧操作列保持可达 |

## 交付记录

正式 Contract、组件 Token、React API、行为测试、Figma 组件与 mapping 已形成闭环。分步任务组合已回补，2026-10-13 用户确认新增场景预览无问题，预览人工验收通过；Library 发布另行记录。


2026-10-13 阶段收口：原生 Safari 27.0.1 的分步流程、Tab/Shift+Tab、Escape/焦点恢复，以及响应式模式 480×360/480×240 字段可见性已验证。步骤视口的原生水平滚动已通过触控板手势及独立画面复读验证，不推定实际 iOS 设备覆盖。收口记录见 `docs/handoffs/v01-stage-closeout-20261013/Stage-Report.md`。

---

# Divider 分割线

## 概览

Divider 用于在同一容器内分隔内容区块或操作分组。它不承担页面级留白，也不代替容器边框；仅靠间距即可清楚表达层级时，不额外添加分割线。

## 类型

| 类型 | 用途 |
| --- | --- |
| Horizontal / 无文字 | 分隔上下内容区块 |
| Horizontal / 带文字 | 标注区块标题、补充说明或数量 |
| Vertical | 分隔同一工具栏或操作组中的相邻项目 |

带文字的横向分割线支持 `start`、`center` 和 `end`。纵向分割线不接受文字。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/divider/)

## Tokens

Divider 使用 `color.border.default`、`border.width.default`、`space.12`、`space.16`、`space.24` 与 `typography.body`，不新增组件私有 Token。

## API 与 Figma

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `orientation` | `horizontal` 或 `vertical` | `horizontal` |
| `label` | 横向分割线文字 | — |
| `labelPosition` | `start`、`center` 或 `end` | `center` |

组件固定使用 `role="separator"` 并同步 `aria-orientation`。Figma 的 `Orientation` 与 `Label position` 对应 React 属性；`Label position=None` 表示不提供 `label`。权威 Contract 位于 `specs/component-contracts/divider.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。5 个变体、中文标签和纵向真实实例已独立复读。 映射位于 `figma/mappings/divider.json`，原始审计和源码指纹位于 `figma/mappings/evidence/divider-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Drawer 抽屉

状态：已验证。React、Token、Contract、中文 Demo、Figma 正式组件、场景、mapping 与自动化验证已形成闭环；JNBY GROUP Pro Full 席位下已复读组件 key，但 Code Connect 仍未发布。

本页展示正式 React Drawer 的当前实现，以及与 Figma 正式组件的映射边界。Figma 文件 `iyuQeUsUasVUlWIFUPIKrJ` 的 Drawer 页面为 `1625:2`，组件集为 `1679:2`，component key 为 `9e72c0012e194401aa0095ef3987eb04e0cb7f85`，publishStatus 为 `UNPUBLISHED`；使用 17 项 Drawer 变量和 `Drawer/Shadow`。PingFang SC 六个字重已由 MCP `loadFontAsync` 验证，截图和递归颜色绑定审计通过。Code Connect 尚未发布，不将其写成已完成。

## 整体预览

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/drawer/)

## 视觉基线

- 右侧进入，Small 400px、Medium 520px、Large 720px，默认 Medium；窄视口保留 24px 页面上下文。
- 全高直角贴右，固定 Header、唯一滚动 Body、固定 Footer。
- 默认遮罩不可点击关闭；关闭按钮与 Escape 可配置。
- 动画遵循减少动态效果设置。预览中的静态焦点图只用于说明样式。
- 抽屉内部按内容职责复用正式组件。需要在当前抽屉内完成必须回答的确认时，使用正式 Dialog。

## Figma 结构与叠层验收

- 三个正式变体 Small / Medium / Large 宽度为 400 / 520 / 720px，全高 1200px；Header、Body、Footer 为 72 / 1056 / 72px，Body 是唯一滚动区域。
- 标题区宽度为 304 / 424 / 624px，高度 54px，标题与说明间距 8px；Show Description=true 时标题与说明不重叠且不被 Header 裁切。
- Drawer → Dialog 场景使用两层遮罩与正式 Dialog；Drawer → Drawer 场景使用两层遮罩并在 Large 上叠加 Small。两种嵌套都保留父层上下文，只关闭最上层。
- 场景根节点 `1683:116`、`1683:157`、`1683:274` 已通过 metadata 与截图复核；递归未绑定 SOLID 颜色为 0。当时的本地 Demo 入口已验证。

## 叠层边界

- 原任务仍需保留且子任务需要独立查看或编辑时，可增加一层抽屉；需要确认或短时决策时增加对话框。子层应位于父层之上，尺寸按子任务内容选择。
- 只有最上层响应关闭动作。关闭子层时焦点回到父层中打开它的入口，保留父层滚动位置。点关闭按钮后显示适用的指针状态，按 Escape 关闭后保留键盘可见提示。父层退出时清理其子层。遮罩和滚动锁定详见[模态浮层通用标准](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)。

---

# Empty 空状态

Empty 用于说明当前内容区域为什么没有数据，并在必要时提供恢复操作。默认内容在所属可视范围内居中；Table 横向滚动时由 Table 以可视内容宽度定位，不跟随完整表格宽度偏移。

## 六种中文场景

基础空数据、搜索无结果和筛选无结果复用同一中性插图，通过业务文案和操作区分。加载失败使用 Danger 插图色并提供有效恢复路径；无权限不显示无效重试；紧凑模式用于 Select、Cascader 等有限空间。

操作必须直接传入正式 Button，Empty 不复制 Button 的样式和交互状态。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/empty/)

## 按真实结果选择反馈

| 已知情况 | 用户需要知道什么 | 下一步 |
| --- | --- | --- |
| 仍在请求 | 正在等待结果 | 用现有加载状态。 |
| 请求成功，当前范围确实无记录 | 当前范围没有数据 | 有适用且已授权的动作时，提供创建、导入等入口。 |
| 请求成功，当前条件无匹配 | 现有搜索或筛选条件下没有结果 | 保留生效条件；可调整时，引导修改或清除条件。 |
| 请求失败 | 这次读取失败，数据是否为空仍未知 | 给出可公开的原因；可恢复时提供有效重试。 |
| 已确认无权限 | 当前账号无法访问该内容 | 有明确的申请或联系渠道时提供入口。 |

以上状态由调用侧根据真实请求、查询条件与权限判定。文案、恢复动作及权限范围按项目定义。会动态出现的反馈，按[状态反馈与焦点](https://supply-chain-pds.zjhyydg.com/components/message/#状态反馈与焦点)核对可达性。

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `status` | `default` / `error` / `permission` | `default` |
| `size` | `default` / `compact` | `default` |
| `title` | 主标题；紧凑模式唯一文案 | `暂无数据` |
| `description` | 默认尺寸的补充说明 | — |
| `action` | 正式 Button 或业务操作 | — |
| `illustration` | 自定义装饰插图 | — |

完整权威 Contract 位于 `specs/component-contracts/empty.md`。

---

# Field 表单字段

## 概览

Field 统一表单字段的标签、必填或选填提示、控件插槽、两类说明、错误信息、只读展示和布局。它负责结构，不接管 Input、Select、DatePicker 等控件的值、禁用或校验逻辑。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/field/)

## 标签规则

- 中文标签推荐不超过 8 个汉字，最多 12 个汉字；超过时优先改写，不使用省略号。
- 标签后的信息图标解释字段含义或业务口径；控件下方说明解释如何填写。
- 必须阅读才能正确填写的信息应直接显示，不应藏在信息图标中。
- 错误信息替换填写说明，不同时堆叠。

## 字段错误与修正

- 标签关联到实际输入控件。占位符可提供输入示例，用户输入后仍可通过标签识别字段。关键格式、范围或必填条件在输入前可见。
- 校验失败时，在错误字段旁用文字指出问题；已知可行的修正方式时一起写明。例「结束日期须晚于或等于开始日期」。对应的规则和合法值由业务定义。
- 组合验收时，核对错误文字与字段一一对应；只看错误边框或只弹出「提交失败」无法帮助用户定位字段。检查读屏能识别字段名称、无效状态及对应的错误说明。

依据 [WCAG 2.2 标签或说明](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html)、[错误识别](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html)与[错误建议](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)。

## API

| Prop | 说明 | 默认值 |
| --- | --- | --- |
| `label` | 字段标签 | — |
| `htmlFor` | 关联控件的 `id` | — |
| `children` | 控件或只读内容 | — |
| `layout` | `vertical / horizontal` | `vertical` |
| `size` | `small / medium / large`，控制标签行与只读首行对齐高度 | `medium` |
| `required` | 显示必填星号 | `false` |
| `optional` | 非必填时显示“（选填）” | `false` |
| `labelHelp` | 字段含义或业务口径说明 | — |
| `labelHelpLabel` | 说明图标的无障碍名称 | 根据字符串标签生成 |
| `description` | 控件下方说明 | — |
| `descriptionVisibility` | `editable / always` | `editable` |
| `errorMessage` | 错误信息 | — |
| `invalid` | 当前字段是否无效 | `false` |
| `readOnly` | 当前字段是否只读 | `false` |

左右布局使用 144px 标签列，标签、24px 说明触发器与当前尺寸控件共享垂直中心线；`small / medium / large` 对应 24px / 32px / 40px，只读内容也使用相同首行高度。Field 不会改写子控件，因此使用 Input、Select、DatePicker 时，两者应显式传入相同 `size`。窄于 520px 时回落为上下布局。只读时默认隐藏填写指导，业务含义或数据来源可通过 `descriptionVisibility="always"` 保留。

权威 Contract 位于 `specs/component-contracts/field.md`。

---

# Grid 栅格

## 概览

Grid 使用 24 栏将页面内容组织为稳定的横向比例，适用于筛选表单、数据卡片、详情页主次栏和商品列表。`Row` 管理栏间距与整体对齐，`Col` 管理所占栏数和起始偏移。

## 数据卡片的四等份栅格

在 24 栏内按 6 栏一份组织数据卡片。按内容选 6+6+6+6、12+6+6、12+12、6+18 或 24，并按阅读顺序调整同一行中各卡片的位置。跨栏卡包含跨过的槽宽，同行卡片等高，相邻模块使用同一套列边界。

短统计通常占一份。字段较多的明细先给足列宽。窄窗按现有的项目断点换行或堆叠，保留阅读顺序。宽表的列宽与滚动见 [Table 使用约束](https://supply-chain-pds.zjhyydg.com/components/table/#使用约束)。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/grid/)

## API

### Row

| Prop | 说明 | 默认值 |
| --- | --- | --- |
| `gutter` | `0 / 8 / 16 / 24 / 32`，或 `[横向, 纵向]` | `0` |
| `justify` | `start / center / end / space-between / space-around / space-evenly` | `start` |
| `align` | `top / middle / bottom / stretch` | `top` |
| `wrap` | 总栏数超过 24 时是否换行 | `true` |

### Col

| Prop | 说明 | 默认值 |
| --- | --- | --- |
| `span` | 占用 1–24 栏 | `24` |
| `offset` | 起始位置向后偏移 0–23 栏 | `0` |

## V1 边界

V1 不提供 `xs/sm/md/lg/xl`、`push/pull`、`order` 或自由百分比。响应式能力必须在项目建立统一断点 Token 后单独扩展，不能由 Grid 私自定义。

Figma 使用本地 `grid/24` Style 表达 24 栏画布规则，并以代表性 Row、Col 示例桥接 React API。权威 Contract 位于 `specs/component-contracts/grid.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。14 个 Row、28 个 Col 代表变体及真实 Gutter、Span、Offset 实例已独立复读。颜色块是设计参考内容，不是运行时 Row/Col 的背景属性。 映射位于 `figma/mappings/grid.json`，原始审计和源码指纹位于 `figma/mappings/evidence/grid-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Icon 图标

## 概览

Icon 是 PC Design System 的基础图形资源：采用中性、克制的图形语言，服务中文企业中后台中的操作、导航、输入、状态反馈与专用场景插图。业务代码从 `@dg-pc/icons` 按名称导入，不复制 SVG 路径，也不建立字符串名称注册表。

```tsx | pure
import { CircleCheckFilledIcon, SearchIcon } from '@dg-pc/icons';

<SearchIcon size={16} />
<CircleCheckFilledIcon aria-label="保存成功" />
```

## 基础规则

- 统一使用 `24 × 24` viewBox；线性图标仅在 `24px` 尺寸下使用 `2px` 基准线宽，其他尺寸随图标等比缩放：12px 约为 1px、14px 约为 1.17px、16px 约为 1.33px、20px 约为 1.67px。圆端点与圆角连接，默认保留约 2px 安全区。
- 只允许 `12`、`14`、`16`、`20`、`24` 五档尺寸。12px 仅用于 Compact Tag 等受限空间；14、16、20、24 分别对应 24px 小控件、32px 中号控件、40px 大控件、独立展示或导航。默认是 16；不提供任意数值尺寸。
- Web 保持统一 viewBox 并缩放完整 SVG，不使用 `vector-effect="non-scaling-stroke"`；Figma 使用 Scale Tool 等比缩放 Glyph 实例，不允许仅缩小路径而保留固定 2px 描边。普通展示优先使用 `Icon / Container`；Button、Input、Tag 等需要向父组件暴露 Glyph Swap 的槽位可以直接嵌套 Glyph，但仍必须按 12/14/16/20/24px 等比缩放。
- 图标路径使用 `currentColor`。颜色放在父级或图标的语义 Token 上，例如 `--dg-color-icon-primary`，而不是在 SVG 内写颜色。
- 线性图标是默认语言，用于操作、输入、未选导航与辅助信息；Filled 图标只用于选中导航、强状态反馈和明确切换状态，不是可随意切换的通用 Variant。
- 52 / 24px 的空状态图形归入独立“场景插图”分类，不混入通用 Glyph 尺寸变体；它们采用统一 52 × 52 画布、40px 主视觉宽度和相同底部基线，并由 Empty 以组件实例引用。

## 图标粗细：每次使用必查

**2px 只适用于24px线性图标。小尺寸图标必须连同路径和描边一起等比缩放，禁止缩小外框后仍保留2px描边。此项适用于所有使用 Icon 的组件，不限于 Icon 页面。**

| 图标尺寸 | 12px | 14px | 16px | 20px | 24px |
| --- | ---: | ---: | ---: | ---: | ---: |
| 有效描边 | 1px | 约1.17px | 约1.33px | 约1.67px | 2px |

- Figma 使用 Scale Tool 或等价整体缩放；普通 Resize、改宽高或只缩路径不能保证描边正确。直接嵌入 Glyph 和使用 Icon Container 都必须遵守。
- Web 缩放完整24×24 SVG，禁止 `non-scaling-stroke` 或局部覆盖粗细。
- 使用、复制、缩放或 Instance Swap 后，必须复读真实嵌套实例的尺寸、缩放比例与实际描边，并查看正常比例下的代表场景；只检查母版或外框尺寸不足以通过验收。
- **实施者与Sol须在交付前主动检查，不能等用户指出偏粗后再修。粗细未验证或不合规，相关组件不得通过视觉验收。** Filled 图标按实心轮廓与视觉重量检查，不套用线性描边数值。

完整检查与修复方法见设计资产仓库 `docs/superpowers/specs/2026-08-02-icon-foundation-design.md` 第 2.4 节。离线核对时按本节检查实际嵌套实例，未取得读回证据时标记未验证。

## 使用与图层规范

1. 常规“文字 + 附属 Icon”使用正常横向 Auto Layout / Flex 布局。
2. 间距必须大于等于 0；禁止用负 gap、负 margin、图层重叠或允许图形溢出边界来微调视觉。Icon 与文字需要更紧时，调整正常 gap、Icon 画布或安全区。
3. Icon 实例边界必须完整包住实际渲染图形，包括描边；任何路径、描边或子图标都不得物理越出 Icon 图层。
4. 视觉 Icon 与点击热区分层：Icon 层只负责图形尺寸、完整边界和颜色；父级按钮或触发器负责最小点击面积、Hover / Pressed / Focus、键盘操作和可访问名称，并将 Icon 居中。
5. Icon 必须整体等比缩放，组件画板、路径和描边同步。源 Glyph 保持规范画板与安全内边距；Figma 使用 Scale Tool 等价的整体缩放，Web 缩放完整 SVG。
6. 附属 Icon 的视觉尺寸以邻近文字的实际字形/墨迹高度和场景密度为参照，不以文字 line-height 或外层点击热区为参照。点击热区变大不意味着图形也要变大。
7. 图标粗细必须与当前图形尺寸和场景匹配。不能固定描边后只改外框，也不能用局部路径的单独缩放补偿粗细。
8. 图标颜色服从邻近文字和场景层级：数值可以不同，但不能比其附属文字更突兀。排序、展开、结构提示等辅助 Icon 默认使用对应组件的 Secondary 层级；选中或激活状态再切换到组件定义的 Active 层级。
9. 复合 Icon 可因几何需要使用精确定位，例如排序的上下箭头；普通文字附属 Icon 不适用这一例外。
10. 复合 Icon 的每个子 Icon 必须来自正式 Glyph 组件、命名清楚、完整落在组合层边界内，并且不得产生无意义溢出。

### Table 筛选与排序案例

- 筛选表头使用横向 Auto Layout 组织“库存状态 + 筛选入口”，间距非负；入口提供独立 `24 × 24` 热区，正式 `Icon / Glyph / Filter` 实例在热区内居中，实例与内部描边完整包住图形。
- 排序保留已确认的 12px 图形、1px 有效描边、4px 文字关系间距和上下箭头组合位置；只统一内部图层命名、正式 Chevron 引用与 `Table/color/secondary` 默认颜色。激活方向使用 Table Active 层级。

## 语义颜色角色

图标颜色先由角色决定，再由组件状态决定。禁止直接使用 Neutral 或 Brand 原始色阶，也不能因为图标与文字相邻就一律继承文字颜色。

| 角色 | 场景 | Default | Hover / Pressed | Disabled / Selected |
| --- | --- | --- | --- | --- |
| 文案伴随图标 | Button 前后置图标、Tabs 前置图标、Link 图标 | `currentColor`，与文字一致 | 跟随文字状态 | 跟随文字状态 |
| 结构提示图标 | Select 箭头、DatePicker 日历 | `color.icon.secondary` | 保持次级色，不因 Focus / 展开变品牌色 | `color.icon.disabled`；不跟随选中文字 |
| 独立操作图标 | Tabs 关闭、Input 清除、密码显隐、Upload 图片查看与删除 | `color.icon.secondary`；图片遮罩上使用反色 | `color.icon.primary`；图片遮罩上继续使用反色 | `color.icon.disabled`；不继承父级 Selected 色 |
| 选中与状态图标 | Check、成功、警告、错误 | Selection / Feedback 对应语义色 | 由对应状态规范定义 | 禁用时使用禁用语义色 |
| 反色图标 | Primary Button 等实心组件 | 继承组件反色前景 | 跟随组件前景 | 跟随组件禁用前景 |

有色 Tag 是明确例外：Leading Icon 与 Close 都属于 Tag 的完整语义表面，继承当前 Tone 的前景色。

## 图标总览

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/icon/)

## 尺寸、颜色与真实场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/icon/)

## 无障碍与交互

图标只负责图形，不承担交互语义。默认图标是装饰性的，会输出 `aria-hidden="true"`；当图形本身需要被读出时，提供准确的 `aria-label`，组件会输出 `role="img"`。

Button 内的开始或结束图标通常保持装饰性，由中文按钮文案提供可访问名称。搜索清除、关闭、密码显隐等可操作图标必须由外层原生 `button` 承担点击、键盘 Focus 和可访问名称；不要把 SVG 本身变成可点击控件。本阶段不提供 IconButton，也不把加载旋转作为普通 Icon。

Figma 校验不能只读主组件数值。每次变更后还要复读画布上的真实嵌套实例，覆盖 Auto Layout、非负 gap、父子层尺寸、图形物理边界、居中、正式组件引用、描边缩放和颜色变量；结构复读与画布截图都通过后才算验证完成。

## 命名 API

每个图标都是独立命名导出，获得类型提示并避免无关图标集中引入：

```tsx | pure
import {
  ArrowLeftIcon,
  CalendarIcon,
  CircleInfoIcon,
  CircleXIcon,
  PlusIcon,
} from '@dg-pc/icons';

<ArrowLeftIcon size={16} />
<CalendarIcon size={20} aria-label="选择日期" />
<PlusIcon size={12} aria-label="添加标签" />
<button type="button" aria-label="查看字段说明"><CircleInfoIcon size={16} /></button>
<button type="button" aria-label="清除门店搜索条件">
  <CircleXIcon size={16} />
</button>
```

按钮中的“返回、进入、上一项、下一项”默认使用无横杆的 `ChevronLeftIcon` / `ChevronRightIcon`；`ArrowLeftIcon` / `ArrowRightIcon` 保留给需要表达明确移动或指向的场景。

公开属性仅包括 `size`、`className`、`style`、`id`、`aria-*` 与 `data-*`。不能传入任意尺寸、`strokeWidth`、`width`、`height`、`viewBox`、`stroke`、`fill`、业务 `tone` 或事件处理器；颜色通过 `currentColor` 和语义 Token 传递。

## 来源与许可

线性图标以冻结版本的 Lucide 路径为起点，再按本系统的线宽、占位和视觉位置规则校正；实心状态图标按同一几何语言单独校正。Lucide 的 ISC 许可及部分 Feather 继承图标的 MIT 许可允许商业使用、复制和修改，但分发时必须保留相应版权与许可声明。该说明不是法律意见，进入正式公司项目时仍应完成公司的开源软件审批与归档。

完整的冻结提交、导出映射与许可正文见源码仓库 `packages/icons/THIRD_PARTY_NOTICES.md`。图形、尺寸、无障碍和治理边界以设计资产仓库的 Icon 基础设计规格为准，路径见[图标粗细](https://supply-chain-pds.zjhyydg.com/components/icon/#图标粗细每次使用必查)。

---

# Image 图片

状态：已完成。Demo 与 Figma 视觉均经用户确认，正式 React / Token 已接入；Upload 缩略图与 Tag 图片叠加 Demo 已回填正式 Image。Figma 七个区块、36 个正式变体、非默认尺寸实例比例行为与正式 mapping 均有证据。Library 发布与 Code Connect 未执行，作为独立后续事项。

Image 用于结构稳定的图片展示和查看；不承担上传任务、商品/素材字段、瀑布流或资源管理。

## 展示与预览规则

- 按内容用途选择容器比例。强调填满表面时选 Cover，需要保留完整图像时选 Contain。加载、成功及失败使用同一容器几何，保持页面布局稳定。
- 可预览的图片加载成功后才允许打开预览，并提供可读的操作名称。需要在相关图片之间切换时使用 ImagePreviewGroup。导航到首尾时禁用对应方向，换图时恢复初始缩放和旋转。关闭预览后回到打开预览的那张图片。键盘关闭时显示图片入口的内部焦点反馈，指针关闭时显示当前适用的指针状态。
- 图片周围的说明、状态和操作由组合容器负责。常驻内容与预览入口遵循各自组件规则。

## 检查点示例

预览按以下顺序展示：

1. `00 Overview`：使用边界、尺寸责任、无障碍与正式依赖。
2. `01 Ratio`：`1:1`、`3:4`、`4:3`、`9:16`、`16:9`、`2:3` 六种比例，按方形、标准横竖、宽屏横竖与 LOOK 竖图分组。
3. `02 Fit`：相同 `320 × 200` 容器中的 Cover 与 Contain。
4. `03 State`：正式 Image 在同一 `180 × 180` 几何中的默认 Loading、Loaded、真实 Error 与 Custom fallback；Loading 为防止本地图片瞬时加载而使用明确 Demo-only 的正式 Skeleton 状态快照，Error / Fallback 均使用低强调中性色反馈。
5. `04 Preview Trigger`：三张正式 Image 组成一个 ImagePreviewGroup，点击任一图打开真实多图 Dialog；Hover 与 Focus Visible 的外层静态表现明确标注为 Demo-only。
6. `05 Preview Viewer`：页面内只展示一个接近真实 Dialog 尺寸和结构的代表性多图预览弹窗，不把预览状态拆成常驻卡片；它是 specimen-only 结构示意，真实交互由 `04 Preview Trigger` 的正式 ImagePreviewGroup 提供。
7. `06 Composition`：正式 Upload 图片模式、承载正式 Image 的 CardMedia、Image 外层容器中的 Tag 四角定位，以及以正式 Image 为表面的底部信息操作层。

Ratio、Fit、State、Preview Trigger 与 Composition 的图片表面均已切换为正式 Image；04 使用正式 ImagePreviewGroup 提供运行时 Dialog。正式预览复用 Dialog、Button 和 Icon；预览工具栏与页面内结构示意统一复用同一套正式 `ImagePreviewIconControl`（32 × 32 无外框图标控件，Hover / Focus Visible 使用不改变几何的内部反馈，悬浮以 Tooltip 说明）；Loading 使用 Image 默认 placeholder / Skeleton，Demo 另以正式 Skeleton 覆盖层固定展示该瞬时状态并明确标为 Demo-only 状态快照；Error 走真实失败流，Custom fallback 通过 `fallback` 提供。Error / Fallback 统一采用低强调中性色背景、图标和文字。工具栏只保留放大、缩小、逆时针旋转、顺时针旋转四个图标操作；不提供独立重置按钮。状态只显示缩放百分比，不显示旋转角度。

多图的上一张、下一张箭头分别叠放在图片 stage 左右两侧；序号在 stage 底部以低强调样式显示。键盘保留 `+` / `-` 缩放和左右方向键切换，不提供 `0` 重置。

底部信息操作层只属于 Composition，不进入 Image Prop 或比例 Variant。静态视频封面可以组合 Image + 播放按钮，视频播放、时长和进度仍留给未来 Video / Media 组件。

正式 Image React / Token、Upload 缩略图预览与 Tag 图片叠加 Demo 已完成，且未改写 Upload、Card、Tag 的既有 API 与职责。Figma 画布视觉已由用户确认；精确节点、变体、装饰性渐变例外与历史审计偏差记录于 `figma/mappings/image.json`。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/image/)

---

# InputNumber 数字输入

InputNumber 用于录入可计算、可限制范围的数值。组件采用已确认的横向分段结构“减号｜数值｜加号”，空值保留为空，不会擅自补成 `0`。

## 中文业务场景

以下场景用于判断单位、前缀、步长和小数精度在真实中文表单中的表现。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input-number/)

## 尺寸与状态

Small / Medium / Large 与 Input 保持 24 / 32 / 40 px。增减按钮是独立操作，Hover 和 Pressed 只反馈当前按钮；外框尺寸不变。达到上下限时只禁用对应方向，Disabled 与 ReadOnly 均不响应增减操作。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input-number/)

## 使用说明

- 使用 `minValue`、`maxValue` 与 `step` 约束范围和步长；达到边界时对应按钮自动禁用。
- 空值时默认显示“请输入数值”，可通过 `placeholder` 改成具体业务提示；出现有效数值后提示自动隐藏。
- 使用 `formatOptions` 处理人民币、百分比和分组数字，格式与可输入字符由同一套 Intl 规则管理。
- 键盘聚焦输入区后，`ArrowUp` / `ArrowDown` 按步长增减；Tab 可依次访问减号、数值和加号。
- 组合进复杂表单时由 Field 提供外层布局；InputNumber 自带的 `label`、`description` 与 `errorMessage` 适合独立字段。
- PlusIcon 与 MinusIcon 属于独立操作图标，使用 Icon 交互语义色，不继承输入文字颜色。

---

# Input 输入框

Input 负责普通文本和不可计算的编号；数量、价格、比例等需要步长与范围约束的数值请使用 [InputNumber 数字输入](https://supply-chain-pds.zjhyydg.com/components/input-number/)。

## 概览

Input 用于录入和编辑单行文本；TextArea 用于录入中文长文本。标签默认置于控件外部，标签与控件间距为 4 px。帮助文案、字数统计和错误文案都位于控件外，避免压缩输入空间。

## 基础结构、尺寸与状态

单行 Input 由外部标签、一个统一边框容器和可选的辅助信息构成。前缀、输入内容、后缀和操作按钮共享同一个边框容器，不增加局部分隔线或独立底色。

| 尺寸 | 高度 | 文字 | 水平内边距 | 图标 |
| --- | --- | --- | --- | --- |
| Small | 24 px | 12/16 | 8 px | 14 px |
| Medium | 32 px（默认） | 14/22 | 12 px | 16 px |
| Large | 40 px | 14/22 | 12 px | 16 px |

| 状态 | 视觉与行为 |
| --- | --- |
| Default | Neutral 4 边框、白色背景 |
| Hover | Neutral 6 边框，背景不变 |
| Focus Visible | Brand 6 本体边框，1 px 内部表达，不改变尺寸、内容起点或布局 |
| Disabled | Neutral 2 背景、Neutral 3 边框，不响应交互 |
| Error | Danger 6 边框、Danger 6 错误文案；基础错误态不使用红色外环 |

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input/)

## 前后缀与清除

图标或文本前后缀使用次要色，并与输入内容保持 8 px 间距。清除按钮仅在字段有值且可编辑时显示；点击后清空内容并把焦点返回输入框。协议、域名等带独立区块的组合输入不属于 Input v0.1，后续由 InputGroup 承担。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input/)

## 密码与字数统计

`type="password"` 默认隐藏内容，并提供 24 px 的显示/隐藏操作区。密码切换与清除按钮在同一实例上互斥，密码切换优先。字数统计通过 `showCount` 开启，置于控件外右下方；中文按字符计数，建议同时提供 `maxLength`。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input/)

## 中文长文本

TextArea 默认高度为 80 px，允许用户纵向拖动，适用于常规表单、弹窗、抽屉、批量录入和需要字段对齐的页面。`autoSize` 是可选模式，从 2 行自动增长到 6 行，超过后仅文本区内部滚动，适用于独立备注、商品描述、审核意见等“完整展示内容比布局稳定更重要”的场景。

固定高度与 `autoSize` 在同一实例上互斥；开启 `autoSize` 后不允许手动拖动。表格单元格、筛选区和紧凑型内联编辑不使用 `autoSize`。没有明确业务要求时，始终使用默认固定高度。字数统计与高度模式相互独立。

鼠标点击、键盘 Tab 和程序主动聚焦时，TextArea 都用自身的 1 px 边框提示焦点，不叠加浏览器原生的外部焦点环。单行 Input 沿用现有实现。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/input/)

## API

### Input

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `label` | 外部标签；省略时必须提供 `aria-label` | — |
| `size` | `small`、`medium`、`large` | `medium` |
| `disabled` | 禁止输入与操作 | `false` |
| `invalid` | 显示错误状态 | `false` |
| `description` / `errorMessage` | 帮助文案与错误文案 | — |
| `prefix` / `suffix` | 图标或文本前后缀 | — |
| `clearable` | 有值时提供清除按钮 | `false` |
| `type` | 原生输入类型；`password` 自动提供显隐按钮 | `text` |
| `showCount` / `maxLength` | 字数统计与最大长度 | `false` / — |
| `value` / `defaultValue` / `onChange` | 受控或非受控文本值 | — |

### TextArea

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `autoSize` | 启用 2–6 行自动增高，并关闭手动拖动 | `false` |
| `showCount` / `maxLength` | 字数统计与最大长度 | `false` / — |
| 其他字段 Props | 与 Input 的标签、状态、帮助和文本值规则一致 | — |

Input 和 TextArea 透传其余原生输入属性，并基于 React Aria 连接 Label、Description、FieldError 与键盘交互。权威 Contract 位于 `specs/component-contracts/input.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。Input 15、TextArea 10 个变体与 Large/Error、AutoSize 中文实例已独立复读；内部 __Field/Control 不属于公开 API。Figma 页面保留历史目录位置，文档仍归数据录入。 映射位于 `figma/mappings/input.json`，原始审计和源码指纹位于 `figma/mappings/evidence/input-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Layout 布局

## 概览

Layout 负责页面级区域结构。`Header`、`Sider`、`Content` 和 `Footer` 提供明确的语义区域，支持上下布局、侧栏布局及两者组合；区域内的菜单、面包屑、标题和业务内容由其他组件负责。

## 数据页面的区域顺序

用 Header 放置跨区域入口，Sider 承载侧栏导航，Content 按 [L2 页面模式与阅读顺序](https://supply-chain-pds.zjhyydg.com/playhook/architecture/#页面模式与阅读顺序)组织主内容。区域内部的分栏查 [Grid](https://supply-chain-pds.zjhyydg.com/components/grid/#数据卡片的四等份栅格)，面板查 [Card](https://supply-chain-pds.zjhyydg.com/components/card/#数据面板)。

布局容器只安排区域。筛选生效、统计入口与滚动联动查 [L3](https://supply-chain-pds.zjhyydg.com/playhook/flow/)，宽窄窗口与交互复查按 [L6](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/#验收原则)执行。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/layout/)

## API

### Layout

| Prop | 说明 | 默认值 |
| --- | --- | --- |
| `direction` | `vertical / horizontal` | `vertical` |

### Sider

| Prop | 说明 | 默认值 |
| --- | --- | --- |
| `width` | `200 / 240 / 280` | `240` |

`Header` 固定使用 64px 高度，`Content` 默认使用 24px 内边距。五个区域均透传适用的原生属性，但不开放 `className` 和 `style` 覆盖内部结构。

## V1 边界

V1 不提供侧栏折叠、吸顶、响应式断点或内置导航。需要组合布局时，在纵向 Layout 内嵌套一个横向 Layout；响应式能力必须等统一断点 Token 建立后再扩展。

权威 Contract 位于 `specs/component-contracts/layout.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。两套组件集、三个独立区域组件，以及 200/280 侧栏和 320 宽 Header 真实实例已独立复读；Footer 的 80px 仍是设计占位，运行时高度随内容。 映射位于 `figma/mappings/layout.json`，原始审计和源码指纹位于 `figma/mappings/evidence/layout-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Link 链接

## 概览

Link 用于导航到另一个页面、资源或当前页面中的位置。保存、提交、删除等即时操作使用 Button；危险操作不使用普通 Link 色。

## 链接颜色怎么选

| 场景 | 用色 | 示例 |
| --- | --- | --- |
| 供应链常规链接 | 默认灰色，沿用 `color.link.default`（#595959）和组件自身状态。 | 查看订单详情、进入列表、普通帮助 |
| 特殊说明链接 | 用 Info 蓝（#4263A0），用于需要单独提醒用户查看的规则、口径或格式说明。 | 录入对账资料前，查看日期和金额格式说明 |

链接文案要能说清会打开什么。完成操作前必须知道的条件就地写清，蓝色链接用于展开补充说明。下方蓝色示例属于场景用法，复用现有 Link。

## 状态

| 状态 | 视觉与行为 |
| --- | --- |
| Default / Visited | 使用 `color.link.default`，默认无下划线 |
| Hover | 使用 `color.link.hover`，显示下划线状态线 |
| Pressed | 使用 `color.link.pressed`，显示下划线状态线 |
| Focus Visible | 用键盘到达或经键盘操作返回该链接时，使用 Brand 颜色与下划线。用指针关闭浮层并返回时，按指针当前位置显示 Hover 或默认状态 |
| Disabled | 渲染为不可点击文本，不保留 `a`、`href` 或点击行为 |

## 中文文案

使用能够说明目标的文案，例如“查看订单详情”“编辑资料”“帮助说明”。避免“点击这里”“更多”等脱离上下文后无法理解的文案。

## 页内模块定位

用指向目标内容的页内链接定位模块。页内导航组合的当前项使用黑底白字，保留可见键盘焦点。点击跳转和滚动联动都按实际吸顶区高度偏移，保证目标标题完整露出。切换同一区域内的内容面板时使用 [Tabs](https://supply-chain-pds.zjhyydg.com/components/tabs/)。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/link/)

Demo 中的“键盘焦点（Demo-only）”是单独的键盘可见性示例。包装层只使用现有 Focus token 的内部反馈，不属于正式 Link variant 或 mapping，也不改变正式组件几何。

## Tokens

Link 使用 `color.link.default`、`color.link.hover`、`color.link.pressed`、`color.text.disabled`、`color.border.focus` 与 `typography.body`，不新增组件私有颜色。

## API 与 Figma

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `href` | 原生链接目标 | — |
| `disabled` | 移除链接语义与激活行为 | `false` |
| `children` | 链接文案 | — |

组件透传原生 Anchor 属性，例如 `target`、`rel`、`download` 与 `aria-*`。Figma 的 `State` 仅用于正式变体 Default、Hover、Pressed、Disabled；键盘焦点由 Demo-only 独立展示，不进入正式 variant 或 mapping。运行时不暴露 `state` prop。权威 Contract 位于 `specs/component-contracts/link.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。4 个正式状态与两个非默认中文文案实例已独立复读；键盘焦点仍为 Demo-only。 映射位于 `figma/mappings/link.json`，原始审计和源码指纹位于 `figma/mappings/evidence/link-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Menu 菜单

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/menu/)

## 当前状态

2026-10-09 · 正式交付已完成，技术验证与人工验收通过。Contract、Token、公开 React Menu、8 个中文交互场景、Figma 5 个组件集/54 个变体（含 3 个内部箭头变体）及 149 个真实实例、映射和审计证据已落位。初稿 v0.5 与正式 Demo 已获用户认可；Figma及图标粗细修正已于2026-10-09获用户最终确认。Library 未发布，Code Connect 未实施。

独立审计快照采集于 2026-10-08T09:31:48.458Z，当前沿用未变源码 SHA256 与真实节点读回证据，不能视为新一次在线查询。交付清单与最终检查见 `docs/handoffs/menu-formal-20261008/Sol-Final-Gate.md`；权威映射为 `figma/mappings/menu.json`。
## 导航行为

- 用菜单表达页面去向和导航层级。横向菜单空间不足时，将放不下的同级入口收进溢出菜单，并保留当前页的选中关系。键盘打开后可继续定位其中的入口，按 Escape 收起时将焦点还给所属触发器。当前页选中与键盘所在项分别可辨，鼠标收起后保留当前页选中及适用的指针反馈。
- 侧栏展开与收起只改变导航的展示方式，保留当前页和已展开节点。菜单、标题及面包屑采用同一当前路由作为展示依据。
- 功能菜单用于导航。当前页面的业务操作按其操作语义选择组件。启用局部深色时，仅菜单及其所属浮层使用局部配色。

## 悬浮路径与验收

外层悬浮菜单沿用 Popover 的打开与关闭延时。桌面鼠标向已展开的侧向子菜单斜移时，从离开父项前的指针位置到浮层近边的上下端形成安全三角。途经同级项时暂缓切换，进入当前子菜单后取消待切换。明确移出该方向、移向同级项或停留在同级项时应能正常切换。键盘聚焦、触屏和点击沿用原触发方式。

验收时分别检查快速掠过、从父项直线或斜向跨过间隙进入子菜单、明确移向同级项、移出菜单以及键盘关闭与焦点返回，记录路径和实际结果。悬浮展开的内容应允许指针移入并操作。 [WCAG 2.2 悬停或聚焦时出现的内容](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)

## 演示场景

- 一级顶部导航；“更多”只收纳同级项目。
- 内嵌导航、三级示例与分组标题。
- 侧栏展开与图标收起，保持当前页及展开状态。
- 同级手风琴展开。
- 悬浮导航与真实子项操作。
- 顶部宽度变化自动移入“更多”，以及长中文截断与 Tooltip。
- 中文工作台组合，导航、面包屑和标题同步，侧栏可独立切换浅色/黑色。
- 独立黑色侧栏：分组、三级、禁用、选中、收起及黑色弹出菜单。

正文14/22，垂直行40px、水平项48px；展开侧栏200px、收起64px。字体、颜色、图标、间距、圆角及内部焦点全部沿用本系统规范。内嵌箭头收起向下、展开向上；悬浮箭头保持向右。黑色模式仅作用于侧边菜单及其浮层，不改变全系统主题；悬浮按钮菜单、操作菜单及业务表格暂不纳入。

参考：[Arco Menu](https://arco.design/react/components/menu)。实施清单：`docs/handoffs/menu-refinement-v05-20261008/Execution-Brief.md`。

## 图标与局部黑色配色

菜单图标复用本系统 `@dg-pc/icons`：16px 伴随正文，24×24 母版、比例缩放描边和圆角端点；结构箭头使用次级图标色，禁用使用禁用色。当前日历、文件、搜索图标仅为业务示例占位，不能视为最终业务语义映射。

黑色菜单使用正式 --dg-menu-* 局部组件角色，映射现有规范：背景 Neutral 10、悬停 Neutral 9、按下 Neutral 8；主文字反色、次文字 Neutral 4、禁用 Neutral 7；选中底为 12% 白色透明层（悬停 16%、按下 24%）配反色文字，祖先项使用反色文字，内部焦点 Brand 4。正式 Menu Token 已落位，不扩展全局暗黑主题。

2026-11-24 调整：主题改为中性黑阶后，原「选中底 Brand 6、祖先 Brand 6」都与菜单底同为 Neutral 10，选中项只剩字重可辨、祖先项文字直接不可见。按用户裁决改为白色透明层与反色文字；Figma 对应变量待同步。

专项与视觉策略共21项测试、定向类型检查及1135×853浏览器核对通过；黑色普通文字及结构图标沿用已验证角色；Brand6选中白字实测4.104:1、Brand6祖先文字对Neutral10为3.931:1，均未达到小字4.5:1目标，按用户已确认视觉保留，作为本组件精确角色的已知限制，不能视为小字对比度验收通过。证据：`docs/handoffs/menu-refinement-v05-20261008/Acceptance.md`。初稿人工验收通过；正式代码和 Figma 已通过 Sol 独立技术验证，正式 Demo 人工验收通过；Figma及图标修正已于2026-10-09通过用户人工验收。以上 Brand 6 对比度数据是品牌蓝主题时期的记录；2026-11-24 选中底改为 12% 白色透明层后不再适用。按当前 Token 值计算，白字对选中 / 悬停 / 按下三层分别为 13.58:1、11.90:1、8.86:1，白字对菜单底为 18.88:1（计算值，未做截图取样）。

菜单行各操作态统一使用 `menu.radius`（当前为直角 0px）；横向选中底线为独立2px直角线。所有弹出层去掉可见标题和箭头，保留无障碍名称，外壳净间隙约7–8px；黑色浮层取消投影，用Neutral9边框与Neutral10底色分层。垂直菜单行内距8px，每级缩进16px。横向行内距保持12px，横向项没有图标时不保留图标槽、文字在项内居中（2026-11-25 起；此前每项都预留 16px 图标槽，使横向标签偏右）；收起行保持居中；菜单外宽仍为200/64px。

## 正式 API 与边界

从 `@dg-pc/components` 导入 `Menu`。`items` 使用 `leaf`、`submenu`、`group` 区分结构；叶子提供 `href`，保留原生链接行为。`mode` 支持 `inline`、`pop`、`horizontal`；横向只支持一级且使用浅色。`appearance="dark"` 仅改变侧栏及其浮层。`collapsed` 控制图标收起，`accordion` 控制同级手风琴。

选中和展开分别提供受控/非受控参数：`selectedKey`/`defaultSelectedKey`、`openKeys`/`defaultOpenKeys`，通过 `onNavigate`/`onOpenChange` 接收变化。`ariaLabel` 提供导航名称；`className`/`style` 由调用方控制外部宽度。键必须唯一，业务路由、权限、页面布局与全局暗黑主题由调用方负责。

设计侧根宽 184/48px，与外壳 200/64px 分开；运行时 Menu 宽度跟随调用方。Figma 行状态和箭头显隐是派生表达，不新增同名运行时 API。完整契约见 `specs/component-contracts/menu.md`。已验证真实浏览器选择、嵌套 Escape 与焦点恢复、宽度溢出和深层黑色浮层；Safari 与连续鼠标跨浮层间隙尚未单独验证。

2026-10-09 图标修正：Figma 内此前使用普通 Resize 缩到16px，却保留2px描边。现已按 Scale Tool 等比缩放：208个Glyph实例均为16×16、scaleFactor=2/3，518条矢量描边约1.33px，ROUND端点/连接、颜色绑定和物理边界检查通过。6个24px/2px图标母版及Menu布局/实例连接不变，Demo代码未改。证据：`figma/mappings/evidence/menu-icons-20261009.json`。

---

# Message 全局提示

Message 用于在当前页面顶部反馈操作结果，不打断用户正在进行的任务。成功、警告和错误状态均复用正式状态图标。

## 场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/message/)

## 使用约束

- 默认持续 3 秒；`duration: 0` 表示常驻，并强制显示手动关闭按钮。
- 常驻只用于持续时间未知或必须读完的反馈；需要操作或复杂说明时选 [Notification](https://supply-chain-pds.zjhyydg.com/components/notification/)，高风险确认使用 [Dialog](https://supply-chain-pds.zjhyydg.com/components/dialog/)。项目已有 Alert 时须先核实能力，本站未提供独立的 Alert 组件页。
- 宽度随内容自适应，最大 480px；超过最大宽度后文字换行。
- 正文引用 `typography.body`（PingFang SC Regular 14px / 22px）；主状态图标为 20px，与正文第一行居中，关闭图标保持 16px。
- 默认最多展示三条，新消息置顶，超出时移除最早消息。
- 常驻消息的关闭按钮可通过 Tab 访问；Focus Visible 使用内部 token，不增加外部 ring、offset 或几何空间。
- Message 表面只使用一层 `message.shadow.*` 效果样式。

## 状态反馈与焦点

- 保存结果、加载进度、查询结果数等若以非模态提示出现，保持当前操作焦点，并让辅助技术感知变化。查询结果数可作为状态播报；紧急错误根据影响选择更及时的反馈，避免同一条消息重复播报。
- 有明确归属的字段校验错误按 [Field 字段错误与修正](https://supply-chain-pds.zjhyydg.com/components/field/#字段错误与修正)就地提示。消息如果需要用户立即作出决定，按任务选用 [Dialog](https://supply-chain-pds.zjhyydg.com/components/dialog/)。

依据 [WCAG 2.2 状态消息](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)。

完整权威 Contract 位于 `specs/component-contracts/message.md`。

---

# Notification 通知提醒

Notification 用于在不打断当前任务的情况下，向用户提供更完整、停留更久的结果反馈。它通过 `NotificationProvider` 局部管理通知宿主，不会抢夺当前键盘焦点。

当前交付状态：已完成。React、Token、Demo 与自动化测试已验证；正式 Figma 已复读图标语义色、24px 标题行对齐、阴影安全区、四种状态场景文案与 Action、中文说明区和 PingFang SC 字体。组件 set 保持中性默认值，场景实例通过属性覆盖呈现业务状态，详见 mapping。

## 场景 Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/notification/)

## 使用约束

- 通知固定在容器右上角，宽度 400px；窄容器下自适应，距上、右边缘均为 24px。
- 最多堆叠 3 条，新消息置顶，卡片之间保持 12px 间距；长文案自然换行，不设置内部滚动。
- 卡片使用 16px 内边距、直角（`notification.radius.card` 为 0px）和独立 `notification.shadow.*` 单层阴影；状态图标 20px，标题使用 16/24 Medium，描述使用 14/22 Regular，关闭图标 16px。图标放在 24px 标题行盒中垂直居中。
- 支持 Info、Success、Warning、Error；默认 6000ms 自动关闭，选择常驻后使用 duration=0，由用户手动关闭。
- Hover 或 focus-within 时暂停倒计时，移出或失焦后继续；展示不会抢夺用户当前焦点。
- 同一 `key` 会更新既有通知并重置计时；`action` 直接传入正式 `Link` 或 `Button size="small"` 实例。
- Error 使用 `role="alert"`，其余类型使用 `role="status"`；关闭按钮保留内部键盘焦点状态，不增加外部 ring 或几何空间。

完整权威 Contract 位于 `specs/component-contracts/notification.md`。

---

# Pagination 分页

## 概览

Pagination 用于切换同一数据集的不同页。完整模式包含总数、每页条数、前后页、页码、省略号与前往页输入；数据为 0 或只有 1 页时默认不显示。

## 完整模式

每页条数直接复用 `Select`，保持相同的尺寸、触发框、浮层、悬停和焦点规范。页码过多时始终保留首尾页，并在中间使用省略号。切页后键盘焦点停留在触发的页码或方向按钮上。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/pagination/)

## 简洁模式

简洁模式只保留前后页和 `当前页 / 总页数 页`，适合表格底部空间紧凑的场景。页码信息使用与完整模式“共 186 条”一致的常规正文样式。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/pagination/)

## 表格分页

切换明细页后，把表格滚动区定位到新一页的表头，焦点仍留在可用的分页入口。键盘翻页保留当前位置的可见提示，指针翻页显示当前页和适用的指针状态。每页条数与单页隐藏沿用上文规则。

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `total` | 数据总数 | 必填 |
| `current` / `defaultCurrent` | 受控 / 非受控当前页（从 1 开始） | `1` |
| `pageSize` / `defaultPageSize` | 受控 / 非受控每页条数 | `10` |
| `pageSizeOptions` | 每页条数候选值 | `[10, 20, 50, 100]` |
| `onChange` | 页码或每页条数改变时回调 `(page, pageSize)` | — |
| `onPageSizeChange` | 每页条数改变时额外回调 | — |
| `showSizeChanger` / `showQuickJumper` | 显示每页条数 / 前往页输入 | `true` |
| `simple` | 简洁模式 | `false` |
| `hideOnSinglePage` | 0 条或只有 1 页时隐藏 | `true` |
| `size` | `small`（24 px）或 `medium`（32 px） | `medium` |

完整权威 Contract 位于 `specs/component-contracts/pagination.md`。

---

# Popover 气泡卡片

Popover 用于结构化信息、轻量筛选和低风险确认。简短只读说明使用 Tooltip；复杂任务和高风险确认使用 Dialog。

## 场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/popover/)

## 使用约束

- 点击、Hover＋Focus 和受控手动模式按业务场景选择，不混用两套状态来源。
- 筛选内容复用 Checkbox，操作复用 Button；Popover 不复制业务组件。
- 简洁筛选不重复触发器标题，也不在操作区上方增加分割线。
- Disabled 不打开浮层；解释禁用原因时使用 Tooltip 的外层触发方式。
- 浮层只使用一层 `popover.shadow.*` 效果样式。弹层含操作时，键盘能从触发器进入内容。用 Escape 关闭并返回触发器时保留其内部键盘焦点提示，指针关闭返回时按触发器的指针状态显示。

完整权威 Contract 位于 `specs/component-contracts/popover.md`。

---

# Radio 单选框

Radio 用于在互斥选项中选择一个值；Radio Button 是共享浅灰轨道的分段式表达。选择型组件遵循 Selected 吸收 Hover / Pressed：选中项在鼠标停留、按下和移开后保持同一主体视觉，Focus Visible 仅在键盘操作时出现并复用 Hover/Selected 的内部反馈，不改变几何，Disabled 不响应交互。

## 基础用法

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/radio/)

## 校验、禁用与尺寸

普通 Radio 的错误只在当前没有有效选值时显示，选择后立即恢复。Radio Button 的 24 / 32 / 40 px 指整组轨道高度，内部选中块保留 2 / 3 / 3 px 轨道内边距。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/radio/)

## 使用边界

- Radio / Radio Button 用于改变互斥值；Tabs 用于切换内容区域，Button 用于执行可重复动作。
- Radio Button 适合 2–5 个简短选项，内容过长或选项较多时使用普通 Radio 或 Select。
- Radio Button 只在 Group 中使用；尺寸由 Group 统一管理，组内不混用高度。
- 选中项吸收 Hover / Pressed；未选项 Hover / Pressed 只改变文字，不叠加局部背景。

## API

`RadioGroup` 支持 `horizontal` / `vertical`、受控或非受控 `value`、必选校验和中文错误文案。`RadioButtonGroup` 固定横向排列，额外支持 `small` / `medium` / `large` 三种高度；选中 Brand 6 实心，未选项透明并以细分隔线区分。

---

# Select 选择器

## 概览

Select 用于从预定义列表中选择一个或多个值。它支持中文搜索、异步状态、分组、完整路径长文本和数量受控的多选。基础 Select 始终是扁平选项；带 `/` 的文案只是完整路径展示，真正的层级选择由后续 Cascader 或 TreeSelect 承担。

## 基础结构、尺寸与状态

标签、帮助与错误文案全部位于控件外部。默认高度为 32 px，Small / Medium / Large 分别为 24 / 32 / 40 px。展开面板与控件间隔 4 px、默认同宽、最大高度 256 px。

点击值区或可见的箭头可展开列表。清除按钮出现时，值区仍可展开。组合内嵌标题时，调用方将标题接入同一展开操作，清除键单独响应。可搜索时，点击输入区展开并保留编辑焦点。Tab 到选择器后可用方向键打开和浏览选项，Escape 关闭。箭头在展开和收起时均朝下，距控件右缘 8 px。

控件本体边框保持 1 px。默认用 `color.border.subtle`，悬停用 `color.neutral.5`，指针展开时用 `color.border.strong`。键盘可见焦点及搜索框编辑焦点使用组件的焦点 Token，搜索框因鼠标打开而进入编辑时也显示焦点色。错误文案保持可见，关闭并失焦时恢复错误边框。Disabled 保留禁用样式，点击与键盘操作均无法展开。

开启 `clearable` 且已有选中值时，鼠标移入控件或键盘焦点到达清除按钮，右侧显示与箭头同中心的 12 px `CloseIcon`。点击 × 或用 Enter、Space 激活时，关闭列表并将焦点交还触发器或搜索输入框。单选清除返回 `null`，多选清除全部返回 `[]`。在 × 上同一次鼠标双击只执行一次清除，下一次独立点击箭头即可展开。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/select/)

## 搜索与异步数据

选项超过 10 项、名称难以扫读或数据来自远程接口时开启 `searchable`。搜索直接发生在触发框内。默认匹配展示文字；拼音、首字母和业务编码通过 `keywords` 提供，组件不自动生成拼音。

`filterMode="manual"` 用于远程搜索。请求 Loading、无结果和失败都在面板中表达；加载失败不把字段边框改成红色。已有结果继续加载时使用 `loadingMore`，不覆盖原列表。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/select/)

## 多选

通过 `selectionMode="multiple"` 开启多选，不创建另一套 MultiSelect。标签模式是默认值，单行展示并将溢出项汇总为 `+N`；大量选择可显式使用 `displayMode="count"`。组件不会按数量自动切换模式，也不会自动换行增高。多选值正式复用 Tag：Small / Medium / Large 分别使用 20 / 24 / 28 px 标签，并始终保留控件内的垂直留白。

选择或取消立即生效，面板保持打开。标签内的 × 移除单项，控件右侧的 × 清除全部选中值。达到 `maxSelected` 后只禁用未选项，已选项仍可取消。

`showSelectAll` 默认关闭。开启时只选择当前本地筛选结果中的可用项，并显示“选择当前结果（N）”。远程分页数据默认不提供批量选择。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/select/)

## 分组与完整路径长文本

组标题只分类、不参与选择。默认选项为 32 px 单行省略；必须依靠完整路径区分时，显式设置 `optionTextMode="two-line"`，整张面板统一使用 48 px 双行选项。同一面板不混用两种高度。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/select/)

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `options` | 选项数组，支持 `keywords`、`disabledReason` 与 `group` | 必填 |
| `selectionMode` | `single` 或 `multiple` | `single` |
| `size` | `small`、`medium`、`large` | `medium` |
| `searchable` | 启用触发框内搜索 | `false` |
| `filterMode` | `local` 或 `manual` | `local` |
| `clearable` | 提供清除操作 | `false` |
| `optionTextMode` | `single-line` 或 `two-line` | `single-line` |
| `displayMode` | 多选的 `tags` 或 `count` | `tags` |
| `maxSelected` | 多选数量上限 | — |
| `showSelectAll` | 本地数据的“选择当前结果” | `false` |
| `loading` / `loadingMore` / `loadError` | 异步状态 | — |
| `value` / `defaultValue` / `onChange` | 单选 Key / `null`；多选 Key 数组 | — |

完整权威 Contract 位于 `specs/component-contracts/select.md`。

---

# Skeleton 骨架屏

状态：已完成（Library 未发布）。React、Token、Contract、中文 Demo、自动化测试、Figma 正式 set 与真实 ID mapping 已形成闭环并完成复读验收；Library 发布未执行，Code Connect 受当前 MCP 返回的席位权限限制，仍需独立处理。

Skeleton 在内容正在加载、但页面结构已知时显示中性占位。它不表达加载结果、错误、业务字段或数据请求状态，也不承担整页模板与复杂业务布局。

## 已锁定的页面顺序

Figma 页面、Demo 标题与 mapping 已按以下顺序一一对应：`00 Overview`、`01 Component`、`02 Primitive`、`03 Composition`、`04 Motion`。其中 Component 对应正式 React primitive 和 15 个真实 Figma 变体；Loading 保持为单独演示，不进入正式变体矩阵。

## 占位与加载反馈

- 内容结构已知且正在加载时，按最终内容的角色和几何关系组合占位。文本行、标题、头像、图片与按钮占位均提供 Small / Medium / Large。尺寸、圆角、间距和色彩使用组件 Token。使用中性占位色，在白色和浅灰表面上保持轮廓可辨。矩形占位使用直角，头像占位使用圆形。
- 容器和加载生命周期由调用方管理。Skeleton 仅提供视觉占位且对辅助技术隐藏。加载结束时，由调用方替换为实际内容或对应的空、失败反馈。
- 默认使用静态占位，动效显式开启。系统偏好减少动态效果时，动效降级为静态。

预览演示了列表、详情和概览三类占位组合。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/skeleton/)

---

# Space 间距容器

## 概览

Space 用于在一组相邻内容之间建立一致间距，适合操作按钮、纵向字段、可换行标签以及金额与单位等组合。它只管理子项之间的方向、间距与对齐，不承担 Grid 页面布局，也不代替 Divider。

## Demo

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/space/)

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `direction` | `horizontal` 或 `vertical` | `horizontal` |
| `size` | `4`、`8`、`16`、`24` 或 `32` | `8` |
| `align` | `start`、`center`、`end`、`baseline` 或 `stretch` | `center` |
| `wrap` | 横向内容空间不足时换行；纵向模式不可用 | `false` |

## Tokens 与边界

间距只允许映射到 `space.4`、`space.8`、`space.16`、`space.24` 和 `space.32`，不接受任意数值。Space 没有背景、边框、Hover、Pressed、Focus 或 Disabled 状态，也不提供分割线属性。

Figma 使用同名 `Direction`、`Size`、`Align` 与 `Wrap` 语义；由于完整笛卡尔组合会制造大量低价值变体，V1 提供常用组合与全部能力的代表变体。权威 Contract 位于 `specs/component-contracts/space.md`。

## 交付记录

2026-10-12 独立映射回补已通过技术验证。18 个代表变体与横向换行、纵向拉伸真实实例已独立复读。代码默认 size=8，Figma 插入默认 Size=4，使用时明确选择；参考颜色块不属于 Space 自身。 映射位于 `figma/mappings/space.json`，原始审计和源码指纹位于 `figma/mappings/evidence/space-20261012.json`。Library 发布与 Code Connect 不由本轮映射回补推导。

---

# Steps 步骤条

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/steps/)

## 当前状态

正式组件 · 已验收。技术验收：已验证/验收通过（Sol Gate4）；人工验收：已验证/验收通过（2026-10-07 用户确认）。2026-10-06本轮全量712/712通过、类型检查及文档构建通过。权威 `figma/mappings/steps.json` 与逐节点证据、专项回归已落位；Figma整页Gate3已通过，正式32变体、31实例与七场景对应，序号label-small12/16、标题body-strong14/22、说明caption12/18一致，112间距绑定与三宽真实伸缩通过。Library实际UNPUBLISHED，未执行发布；Code Connect读取因套餐/seat受限，实际连接状态未知，不将本地mapping冒充连接交付。Safari未单独实测，不声称跨浏览器全面通过。下方日期记录均为历史快照，不覆盖本段当前状态。

2026-10-09 图标粗细修正已验证：14px 线性图标按 14/24 整体缩放，描边由 2px 修正为约 1.17px；13个源实例及56个下游图标读回通过，10个实心图标保持原样，布局、组件连接与母版保持。证据：`figma/mappings/evidence/steps-icons-20261009.json`。

## 历史验收记录

2026-10-06 22:24 最新状态：Figma画布整页Gate3及caption12/18三宽真实实例伸缩已验证/验收通过，Steps整体仍执行中。Sol独立确认320/420/880宽高度170/134/98、正文完整换行、marker/connector联动；112既有间距变量绑定和4说明更新正确，5受保护set/32正式变体/31Steps实例保持，文本实际样式与颜色/effect绑定审计零issue。全部本轮试验对象已精确清理，Sol跨调用读取45个新旧临时ID均不存在，页面恢复六section/1043节点。Library两set新读均UNPUBLISHED；Code Connect读取受团队套餐/seat限制，实际连接状态未知，未执行发布或连接。正式mapping与全端最终/人工验收尚未完成；旧候选保留历史快照。本轮没有代码返工。独立证据：worktree `docs/handoffs/steps-gate3-final-20261006/Sol-Gate3.md`。下文带时间记录均为历史；质量Gate3通过不代表本轮效率达标。

2026-10-06 21:26 最新状态：本地代码同步、浏览器交付证据与新版映射候选子阶段已验证/验收通过，Steps整体仍执行中。Sol本轮独立重跑候选25/25、浏览器记录14/14、Steps36/36，并逐一查看七区块与新版Tooltip截图；两set的variantKeys各16项与不可变输入一致，代码序号label-small12/16、说明caption12/18与垂直64组件token同步完成。Enter通过来自上一轮Sol真实浏览器复测，不是小Z IAB通过；旧mtime仅作产物时间参考，不能证明浏览器准确起止。新版候选仍为本地验收快照，不是正式mapping；本次文档状态同步后不能将其旧文档SHA当作当前指纹重跑。Figma整页Gate3、caption更新后的三宽实例伸缩复验、正式mapping及全端/人工最终验收仍待完成；Library/Code Connect本次未执行，实际状态待新读。独立验收见worktree `docs/handoffs/steps-code-mapping-batch-20261006/Sol-Correction-Gate.md`。下文带时间的记录为历史，不覆盖此最新状态。

本页面使用 `@dg-pc/components` 导出的正式 `Steps` 组件，Contract 位于 `specs/component-contracts/steps.md`，组件 Token 位于 `packages/tokens/src/components/steps.ts`。独立最终报告入口：`docs/handoffs/steps-final-20261006/Sol-Gate4.md`；旧候选与失败记录保留为历史，不更新其旧SHA。

Steps 只表达分步流程的状态与进度，不承担路由、页面标题、业务数据组织或复杂业务操作。

## API

| Prop | 说明 |
| --- | --- |
| `items` | 必填有序步骤：`{ key, title, description?, icon?, status?, disabled? }`；空数组不渲染。 |
| `current` | 当前索引，默认 `0`，运行时夹取到 `0...items.length - 1`。 |
| `direction` | `horizontal`（默认）或 `vertical`；水平布局不会自动转为垂直。 |
| `onChange` | 传入后步骤主体为原生按钮；任意非当前且非禁用步骤可点击切换，当前项可聚焦但点击无变化。 |
| `aria-label` | 可访问名称，默认"步骤条"。 |

状态派生：`index < current` 为 finish，`index === current` 为 process，`index > current` 为 wait；`items[].status` 显式给出时优先覆盖。`disabled` 是正交的交互可用性，不改变生命周期状态。

## 使用规范

- 同一实例要么所有步骤都有 `description`，要么全部没有。
- 同一实例统一使用序号型或图标型；`finish` 固定使用对勾图标、`error` 固定使用错误图标覆盖普通图标，自定义图标仅作用于 process / wait，且需具备真实业务语义。
- 完成态与当前态同属主色（中性黑阶）进度体系；错误态保留红色；Wait 节点不使用描边。
- 水平结构为"节点 + 标题 + 连接线 → 下一节点"：连接线从标题后 12px 开始、距下一节点 24px 处结束，不穿过节点、标题、说明或图标；说明位于标题下方 4px，不参与决定连接线起点。
- 水平标题与说明最多两行，截断时经 Tooltip 显示完整内容；窄容器保持水平并横向滚动。垂直模式标题与说明完整换行。
- 组件保留可见键盘焦点，焦点仅改变节点内部颜色，不改变几何。

2026-10-05 状态：正式实现候选，整体未验收。水平真实实例伸缩与 Checkpoint 布局子阶段已验证/验收通过，proof 原值保持；专项测试本轮实际重跑为32/32通过，8000服务正常。Terra-low新增7场景、29个真实 Steps 实例及 Usage/Evidence 说明；Sol于2026-10-05T12:50:50.976Z独立读取并查看三处截图，确认新增包装与卡片颜色绑定、Search/File业务图标、四个长中文实例的两行截断覆盖和指定文案已修正，新增可见未绑定颜色0，29个实例连接保持。

Gate3仍为RETURN：正式H/V基元12个序号文字未绑定Text Style，8个水平描述未设置默认两行截断；新增V Process实例的描述超出其内部内容框8px。长中文示例的实例覆盖不代表正式基元默认能力完成。下一阶段为统一原位加固并复验，之后才进入mapping及全端最终验收。Library未发布，Code Connect未完成。本轮独立证据位于worktree `figma-plugin/steps-evidence/step3-20261005-sol-gate.md` 和 `step3-20261005-sol-v12-readback.json`；Terra早期报告未补本批账本，不作为本批完整验收证据。

2026-10-06 基元加固执行状态：阻塞，正式对象零写入。隔离探针的连接线约束顺序已修正，320/420/880宽随长文增高；Sol独立复读880宽节点88px/线64px，但不等于正式基元验收。用户打开文件后，原生 `/Applications/Figma+EX.app` 已确认可访问正确目标，旧客户端不可用的诊断不再适用。一次原生Cleanup响应仅保留部分字段，不能以按钮点击或缺失账本证明删除成功；Sol独立解析完整最终Inspect，2310:432–440九个临时ID仍可读取，root parent=null，清理门禁未通过，停止重复删除并冻结正式实施。两套基元各16变体及keys、proof属性、Checkpoint尺寸、六section保持。12序号Text Style、8水平描述默认截断及16垂直真实伸缩仍待正式实施；须先解决精确临时对象的删除/复读一致性，不重建set、不换模型、不要求用户重复打开文件。最新证据见worktree `figma-plugin/steps-evidence/step4-20261006-native-inspect-report.md`；此前探针证据保留。

2026-10-06 14:47（Asia/Shanghai）本地清理已验证完成：六个旧Steps任务插件目录及四份过期说明，共23文件已移入本地回收站，可恢复；源路径移除、逐文件内容一致、正式实现与保留证据未变。按集中清理与独立复核流程完成，不再使用旧插件/过期Brief。本地清理不等于Figma九旧对象查询问题已解决，也不等于Steps整体通过验收；本轮未重复Figma删除。清理收据位于worktree `figma-plugin/steps-evidence/steps-cleanup-20261006.md`。

此前Checkpoint布局与保护对象证据保留于 `step2-20261005-terra-layout.json` 和 `step2-20261005-sol-layout-gate.md`。`2243:39–2243:47`此前已逐ID确认不存在，历史FAIL不改写，消失原因不推测；不归功于本批零创建的修复。

2026-10-06 15:25 最新状态（取代上文旧清理阻塞及零正式写入状态）：Sol MCP逐ID确认2310:432–440全部不存在，消失原因未确认。本轮Luna-low已原位绑定12处序号Text Style、设置8处水平描述默认两行截断，并将16个垂直基元改为HUG/FILL伸缩结构；Sol独立复读上述字段、原set keys/props、proof原值、29实例连接，overflow0/unbound0。专项测试本轮实际32/32通过。垂直真实实例的三宽root/content/marker/connector高度仍缺验证数据（补测代码遇到空bbox及关闭Connector的缺省子节点，已停止重试），不能以主组件字段或说明三行代替真实伸缩验收。Primitive截图部分Process与连接线呈黑色，虽变量绑定正确仍须核对默认绘制值与实例一致性。Gate3仍RETURN；mapping尚未启动，Library和Code Connect未发布。最新证据：worktree `figma-plugin/steps-evidence/step5-20261006-sol-gate.md`、`step5-20261006-sol-audit.json`。

2026-10-06 15:44 最新状态：Figma基元剩余两项修复已验证/验收通过。Sol独立复读58处原变量绑定保持、两set156项SOLID paint色值与resolved变量一致且未绑定0，独立查看Primitive/Composition截图确认黑色异常消除。真实2285:370实例在320/420/880宽root/content/marker高132/110/88、连接线高108/86/64，Sol从原始几何独立重算联动通过；live复读已恢复原props、880×80、main/parent及子几何。32基元、29真实实例、两proof和Checkpoint保持，旧9ID均null。上一轮12style/8cap/16V结构通过证据保持；15:19专项32/32为上一轮实测，本轮代码零变未重跑。本次基元修复子阶段PASS，整体仍执行中；后续mapping准备与Gate3整包/全端最终验收未完成，Library/Code Connect未发布。最新独立证据：worktree `figma-plugin/steps-evidence/step6-20261006-sol-gate.md`、`step6-20261006-sol-audit.json`、`step6-20261006-sol-protection.json`。

2026-10-06 20:16 最新状态：Figma文字样式子阶段已验证/验收通过，Steps整体仍执行中。Luna原位修改32处说明和12处旧检查点序号，23处实例说明自然继承；Sol通过官方MCP独立确认55处说明caption12/18、41处序号label-small12/16、88处标题body-strong14/22，未绑定Text Style为0、当前整页未绑定SOLID颜色为0，32变体key/props、31Steps实例连接和宽度保持，并独立查看Composition与Checkpoint两张截图。本轮不是整页Gate3，也未重测非默认三宽伸缩；15:44三宽高度属于旧body14/22时点，不作为caption12/18的新高度证据。Sol已锁定Contract序号label-small并定义垂直最小高度组件token64，token构建与现有64/64测试通过。代码序号仍待同步；用户已选择小Z集中实施两处CSS声明、回归测试、构建/浏览器验证及新版映射候选。旧候选保留历史时点，不能按新源码重新宣称旧SHA通过。正式mapping、整页Gate3、全端最终及人工验收仍待完成；Library/Code Connect本次未执行，实际发布状态未新读。独立验收见worktree `docs/handoffs/steps-typography-20261006/sol-gate.md`；新任务包见worktree `docs/handoffs/steps-code-mapping-batch-20261006/Execution-Brief.md`。

---

# Switch 开关

Switch 用于立即开启或关闭一个独立设置。React、Token、测试、Contract、Demo 与 Figma 已形成闭环。

## 中文业务场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/switch/)

## 尺寸与状态对照

Small 使用 28×16 px，Medium 使用 40×20 px。Loading 保留当前开关值，但暂时不可操作。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/switch/)

## 交互规则

- Hover / Pressed 作用于整条轨道，不产生左右分块或额外局部底色。
- 开启和关闭都保留当前值语义，再用同色系深浅变化提示 Hover / Pressed。
- Focus Visible 只在键盘操作时显示，复用 checked/unchecked 对应 Hover 的内部轨道反馈，不改变几何；Disabled 和 Loading 不响应 Hover / Pressed。
- 有说明文字时优先把文字放在开关外侧，本体只承担二元状态表达。

## 使用约束

- 需要点击“保存”后才生效的选择不使用 Switch，改用 Checkbox、Radio 或表单操作。
- `checked` 与 `defaultChecked` 不同时使用；Loading 保留当前值并暂时禁止操作。
- 键盘使用 Tab 聚焦、Space 切换；Focus Visible 不在鼠标点击后残留。

完整规则见仓库中的 `specs/component-contracts/switch.md`。

---

# Table 表格

Table 用于展示结构化中文业务数据。基础组件负责表格语义、排序、筛选、行选择、固定表头与列、展开行和空状态组合；请求、分页数据边界及跨页选择由业务层管理。

## 交互场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/table/)

## 使用约束

- 每列保持一种对齐方式，表头与单元格对齐。文本默认左对齐，数值、日期和时间按[排版与数字](https://supply-chain-pds.zjhyydg.com/foundation/typography/#数字与单位)执行。列宽按内容分配，排序只调整行顺序和排序指示，保持列宽不变。排序依据与列中展示的日期、时区及业务口径一致。
- 排序按未排序、升序、降序循环；筛选内容复用 Popover、Checkbox 和 Button。
- 表头文字与附属 Icon 使用正常横向布局且不使用负间距。筛选入口由 24px 父级热区包住并居中正式 Filter Icon；排序复用正式 Chevron，默认服从 Secondary 层级。
- 表头全选只处理当前结果中的可选行，禁用行不计入全选与半选。
- 宽表在表格容器内滚动。为表头文字、附属控件和单元格分配可读列宽。以横滚容纳宽表时，表头保持单行完整，需要持续访问的右侧操作列固定，并在滚至两端时确认可见、可操作。固定列提供明确宽度。双向滚动时检查固定表头、固定列背景和交界层级，保留组件的固定列阴影。
- 截断单元格查看全文按 [Tooltip](https://supply-chain-pds.zjhyydg.com/components/tooltip/#选择提示方式) 执行。空数据及筛选无结果复用 Empty，并以当前可视内容宽度居中。
- 表格和 Dialog 组合时，按[表格弹窗宽度与横滚](https://supply-chain-pds.zjhyydg.com/components/dialog/#表格弹窗宽度与横滚)确定何时开启横滚。分页后表头的定位按[表格分页](https://supply-chain-pds.zjhyydg.com/components/pagination/#表格分页)执行。
- 展开内容是表格行的补充信息，不承载完整详情页或高风险操作。
- 排序、筛选和展开按钮均可通过键盘访问。排序后继续停在排序入口，筛选浮层关闭时按其触发器的规则处理。用键盘操作时复用表格内部 Hover / Active token 提示当前位置，鼠标操作按当前悬停、排序或展开状态显示，保持原按钮尺寸。

## 明细表布局

供应链工作台的明细表可选以下密度。这些是工作台密度选项，基础 Table 的默认尺寸按组件规范执行。

| 结构 | 行高 |
| --- | ---: |
| 带商品图的页面明细 | 96px |
| 带商品图的弹窗明细 | 80px |
| 不带图的紧凑明细 | 48px |

紧凑文字沿用[看板与密集数据的排版角色](https://supply-chain-pds.zjhyydg.com/foundation/typography/#看板与密集数据的排版角色)中的 12px / 18px，明细示例单元格内边距 8px。表头用浅底，表体用细线分隔。商品列可组合 56px 缩略图、主标识与次级信息。同一商品的缩略图保持一致，有图时省去占位描边。

多个行操作使用同一操作列，并排时按 8px 间距组织，表头与操作对齐。进入详情时参照 [Link](https://supply-chain-pds.zjhyydg.com/components/link/)，在当前页打开编辑或处理入口时采用相应的操作控件。工作台组合中，查看入口用常规链接色，需要处理的入口用信息色。表内长文本按场景设置可见行数，确实截断时按 [Tooltip](https://supply-chain-pds.zjhyydg.com/components/tooltip/#选择提示方式)提供全文。

完整权威 Contract 位于 `specs/component-contracts/table.md`。

---

# Tabs 标签页

## 概览

Tabs 在一个内容区域内切换同级视图。包含 Line、Card、Pill，以及固定两层的 NestedTabs；不用于页面路由、纵向导航或拖拽工作区。

鼠标点选时呈现当前标签的选中样式。用键盘移动或切换时，通过标签内部的状态反馈辨认实际焦点，保持当前项的选中样式和标签尺寸。程序移动焦点时沿用触发动作的输入方式。

## Line 与 Card

Line 适合订单列表等平级内容；Card 适合已打开的工作项。选中项吸收 Hover / Pressed，鼠标仍停留在刚选中的标签上时，主体视觉不会从选中态跳成中性态；关闭图标作为独立操作仍保留自己的 Hover。Card 的关闭由父级移除数据，关闭当前项后非受控 Tabs 会优先选择左侧相邻可用项并把键盘焦点移过去。最后一个可用项的关闭入口保持禁用。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tabs/)

## Pill

Pill 用于紧凑的条件或子级切换。选中项使用浅 Brand 背景和 Brand 文字；此示例展示受控选择。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tabs/)

## 两级 NestedTabs

NestedTabs 只支持两级：一级固定为 Medium Line，二级固定为 Small Pill。切换一级时，二级自动回到新组的第一个可用项。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tabs/)

## 溢出与关闭

当完整标签内容确实超过整行宽度时才出现滚动箭头：起点仅显示右箭头，中间两侧均显示，终点仅显示左箭头。箭头不会因自身占位制造溢出。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tabs/)

## API

### Tabs

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `items` | `TabItem[]`；每项含 `key`、`label`，可带 `content`、`icon`、`disabled`、`closable`、`tooltip` | 必填 |
| `variant` | `line` / `card` / `pill` | `line` |
| `size` | `small`（24 px）/ `medium`（32 px） | `medium` |
| `activeKey` / `defaultActiveKey` | 受控 / 非受控选中项 | — |
| `onChange` | 选择有效项时回调 `(key)` | — |
| `onClose` | Card 关闭入口回调 `(key)`，父级移除 item | — |
| `aria-label` | TabList 可访问名称 | `标签页` |

### NestedTabs

| React Prop | 说明 |
| --- | --- |
| `groups` | 一级组，每组含 `key`、`label`、可选 `disabled` 与二级 `items` |
| `primaryKey` / `defaultPrimaryKey` | 一级受控 / 非受控选中项 |
| `secondaryKey` / `defaultSecondaryKey` | 二级受控 / 非受控选中项 |
| `onChange` | 一级或二级改变时回调 `(primaryKey, secondaryKey)` |

完整权威 Contract 位于 `specs/component-contracts/tabs.md`。

---

# Tag 标签

## 概览

Tag 用于表达简短的业务状态、分类属性和已选条件。基础 Tag 是静态信息，不提供整体 Hover；关闭按钮是唯一独立交互。文字统一使用 Regular（400），采用 Tag component token 提供的浅实色背景与文字对比，并保持单行省略；这些语义不改写全局功能色板。

## 状态、尺寸与关闭

Small、Medium、Large 分别为 20、24、28 px。颜色只表达稳定语义，不应用于区分任意商品类别：Neutral 用于普通分类，Brand 表示进行中或重点，Success、Warning、Danger 表示明确业务状态。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tag/)

## 组合场景

Tag 不负责图片的绝对定位；卡片或媒体容器负责将它放在四角，并保持 8 px 安全距离。图片上不使用关闭或输入状态；20px 仅用于紧凑角标，24px 用于常规角标，左上等重点信息可使用带 Icon 的 28px Tag。多选 Select 复用 Small Tag；`+N` 由 Select 管理溢出与展开语义。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tag/)

## 添加标签

`TagInput` 负责标签组的添加和删除。点击“添加标签”后原位置变成单层主题色外框输入 Tag；仅 Enter 确认创建一个标签后立即退出输入态。Escape 和失焦取消；空值和重复值不新增，并保留输入态供用户修正；中文输入法的组合输入期间 Enter 不提交。Close Focus 使用内部 token 状态，不增加外部 ring 或 offset。

## API

### Tag

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `children` | 标签文字，建议不超过 12 个中文字 | 必填 |
| `tone` | `neutral` / `brand` / `success` / `warning` / `danger` | `neutral` |
| `size` | `small`（20 px）/ `medium`（24 px）/ `large`（28 px） | `medium` |
| `leadingIcon` | 左侧正式 Icon 组件 | — |
| `closable` / `onClose` | 显示关闭入口 / 关闭回调 | `false` / — |
| `disabled` | 禁用关闭入口 | `false` |

### TagInput

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `value` / `defaultValue` | 受控 / 非受控标签数组 | `[]` |
| `onChange` | 新增或删除后回调完整数组 | — |
| `maxLength` | 单个标签最大字符数 | `12` |
| `size` / `tone` | 内部 Tag 与添加入口的视觉规格 | `medium` / `brand` |
| `addLabel` | 添加入口文字 | `添加标签` |

完整权威 Contract 位于 `specs/component-contracts/tag.md`。

---

# Tooltip 文字提示

Tooltip 用于与当前控件、指标或文本相关的只读提示。

## 选择提示方式

| 用户需要了解什么 | 建议呈现 |
| --- | --- |
| 完成任务前必须知道的条件、后果或用法 | 就近展示，放在字段、数值或操作附近 |
| 容易误读的指标、术语或图标 | 用 Tooltip。指标说明放在所属标题旁，写清对象和判定范围，说明图标使用普通箭头光标 |
| 表格或列表中被截断的全文 | 文本确实溢出时，通过悬停或键盘焦点查看全文。内容完整可见时省去同样的提示 |
| 有结构的信息、筛选或轻量操作 | 使用 [Popover](https://supply-chain-pds.zjhyydg.com/components/popover/) |
| 操作提交、失败或完成后的反馈 | 按场景使用 [Message](https://supply-chain-pds.zjhyydg.com/components/message/) 或 [Notification](https://supply-chain-pds.zjhyydg.com/components/notification/) |

提示只补充界面上还缺的信息。单纯可点击的数值用自身的交互反馈表达入口，说明与点击各占对应区域。

## 场景

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tooltip/)

## 使用约束

- 默认从上方出现，空间不足时自动翻转；内容最大宽度 240px。
- 支持 Hover、键盘 Focus 与触屏点击兜底，Escape 可关闭。
- `onlyWhenTruncated` 检查触发文本是否实际发生横向或纵向溢出。截断全文提示应绑定被截断的文本，并让该触发器可用键盘到达。
- 图标触发器必须具有清晰的无障碍名称，并复用 `@dg-pc/icons`。
- 解释禁用原因时使用可 Hover/Focus 的 `aria-disabled` 外层触发器，不直接依赖原生 `disabled`。
- Tooltip 不承载按钮、链接或其他交互内容。
- 面板只使用一层 `tooltip.shadow.*` 效果样式；键盘 Focus 由触发器内部状态表达，不增加外部 ring 或 offset。

完整权威 Contract 位于 `specs/component-contracts/tooltip.md`。

---

# Tree 树形控件

2026-10-10：正式 React、Demo、Figma 与映射已通过独立技术验收，Tree 专项及映射回归 40/40 通过。2026-10-12 用户确认正式版本，人工验收通过。Library 未发布，Code Connect 未实施。

Tree 用于浏览有层级关系的数据，提供单选、逐项独立多选与父子级联勾选。多选和勾选是两种模式：多选互不联动，勾选通过 Checkbox 与半选表达父子关系。

正式 Tree 复用已完成的 Checkbox、Icon 与 Tooltip；空状态由调用方组合 Empty。Tree 负责层级、展开、选择与键盘行为。拖拽、虚拟滚动、异步加载、节点编辑与业务操作不在当前范围。

节点使用全树唯一的 `key`、纯文字 `label` 和可选 `children`、`icon`、`disabled`。空 `children` 视作叶节点；重复或空 key 会报错。宽度由调用方控制，高度随内容增长。

| 属性 | 默认值 | 用途 |
| --- | --- | --- |
| `nodes` | 必填 | 递归节点数据 |
| `mode` | `browse` | `browse` / `single` / `multiple` / `cascade` |
| `size` | `default` | Default 40 / Compact 32 |
| `disabled` | `false` | 禁用整棵树的交互 |
| `wrapLabels` | `false` | 标签自然换行；否则真实截断时显示 Tooltip |
| `ariaLabel` | 树形控件 | 可访问名称 |
| `selectedKeys` / `defaultSelectedKeys` | 空 | 单选或独立多选的受控/初始值 |
| `onSelectionChange` | — | 回传完整选中 key 列表 |
| `expandedKeys` / `defaultExpandedKeys` | 空 | 受控/初始展开的父节点 |
| `onExpandedChange` | — | 回传完整展开 key 列表 |
| `checkedKeys` / `defaultCheckedKeys` | 空 | 级联勾选的受控/初始值，回传叶 key |
| `onCheckedChange` | — | 回传完整勾选叶 key 列表 |
| `className` / `style` | — | 调用方布局与样式 |

选择与展开互相独立。独立多选逐项切换，不要求 Ctrl / Meta；级联父项只操作可用叶子，保留禁用叶的既有值。禁用节点仍可展开浏览，整树禁用时全部交互关闭。每棵可用树只有一个行 Tab 入口，方向键、Home / End 负责导航；Enter / Space 负责选择，级联模式以 Space 勾选。收起或删除当前节点后，焦点恢复到可见祖先。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/tree/)

---

# Upload 上传

## 通用文件与拖拽

标准文件入口直接复用 Button / Secondary / Medium。拖拽模式用于批量导入，上传进度、成功、失败、重试、取消和删除属于 Upload 的文件任务状态。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/upload/)

## 图片上传（最多 9 张）

图片本身作为容器，不增加外框。Hover 或键盘 Focus 时，左侧 Eye 查看大图、右侧 Trash 删除，两个无底框操作净间距 16px。失败项不展示背景图，主题色重试、红色取消；取消后释放名额。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/upload/)

## 校验与状态

类型、大小、数量校验不会把无效文件加入列表，并在组件内展示明确中文错误。Disabled 禁止选择、拖放与任务操作；字段错误与单文件上传失败分开表达。

[在线交互示例](https://supply-chain-pds.zjhyydg.com/components/upload/)

## API

| React Prop | 说明 | 默认值 |
| --- | --- | --- |
| `mode` | `file` 或 `picture` | `file` |
| `dragger` | 使用拖拽入口 | `false` |
| `fileList` / `defaultFileList` | 受控 / 非受控文件列表 | `[]` |
| `request` | 业务上传函数，支持进度与 AbortSignal | 立即成功 |
| `accept` / `maxSize` / `maxCount` | 类型、字节和数量上限 | 图片最多 9 张 |
| `onReject` | 返回 `type`、`size` 或 `count` | — |
| `onPreview` / `onRemove` | 查看和删除回调 | — |
| `onRetry` | 接管没有原始 File 的外部失败任务重试 | — |

完整权威 Contract 位于 `specs/component-contracts/upload.md`。
