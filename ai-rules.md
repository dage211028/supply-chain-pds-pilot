# AI规则

用这份规则生成或调整江南布衣供应链 PC 界面 Demo。把需求、目标页面和现有 Demo 一起交给 AI。文中的尺寸以 px 表示。组件的状态、尺寸、API 和示例以各自的文档为准。

AI 按本页执行通用的页面设计与 Demo 规则。遇到工作台、筛选下钻或异常处理等具体任务，继续读取下方对应细则。设计人员可沿同一入口查阅规则，用可操作的 Demo 审核结果。

| 当前任务 | 继续阅读 |
| --- | --- |
| 需求还需要拆成可评审的页面规格 | [六层任务规格](https://supply-chain-pds.zjhyydg.com/playhook/task-spec/) |
| 需要决定页面结构或组件组合 | [结构与组件选用](https://supply-chain-pds.zjhyydg.com/playhook/design-decisions/) |
| 确定数据页面的区域顺序 | [Layout 的区域顺序](https://supply-chain-pds.zjhyydg.com/components/layout/#数据页面的区域顺序) |
| 定义筛选、指标或下钻 | [筛选生命周期](https://supply-chain-pds.zjhyydg.com/playhook/scenario-rules/#筛选生命周期)、[指标契约](https://supply-chain-pds.zjhyydg.com/playhook/scenario-rules/#指标契约)或[下钻契约](https://supply-chain-pds.zjhyydg.com/playhook/scenario-rules/#下钻契约) |
| 设计编辑、保存反馈与返回 | [编辑、保存与返回](https://supply-chain-pds.zjhyydg.com/playhook/scenario-rules/#编辑保存与返回) |
| 验收页面与交互 | [验收清单与正反例](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/) |

[查看设计实践全部细则](https://supply-chain-pds.zjhyydg.com/playhook/)

## 1. 先确定页面和任务

1. 写清谁在什么场景用、先看什么、要完成什么、完成后去哪里。把主任务放在容易找到的位置。
2. 修改已有页面时，从用户本轮要求和最新确认的 Demo 接续，复用同一页面上相同角色的布局和交互。正式组件以[江南布衣供应链设计系统](https://supply-chain-pds.zjhyydg.com/guide/)现行规范为准。
3. 完全复用就直接使用已有组件。部分复用交代改了哪一处。新增组合说清入口、可操作范围、状态与操作后的结果。发现规范、参考图或旧稿冲突时，按本轮已确认要求和最新规范处理，影响流程的歧义集中提问。
4. 字段、权限、数据来源、统计口径和跳转条件来自需求。演示用合成数据并标明假设；缺少真实来源时保留适用的空值或待确认状态。实际内容只保留理解、导航与操作所需的信息。
5. 用户用一个实例指出共性问题时，先提炼适用规则，再按信息角色、操作目的或状态机制找出采用同一规则的控件、入口和交互路径。在本轮适用范围内统一修正并逐类验证，示例只用于定位。用户明确限定场景的调整按对应范围执行。

## 2. 页面结构、卡片与间距

- 页面先分区，再排模块与卡内信息。工作台常见顺序是筛选与模块锚点、总览、各模块统计与明细。卡内按标题、主数据、辅助数据或比例条、明细与操作组织。同类卡片对齐标题、主数基线与首行。
- 供应链工作台使用暖灰页面底色 `surface.page`（`#F4F3F0`），业务外卡用 `surface.panel`（80% 白底、0px 圆角），常态平铺、无描边和装饰性投影。只有卡片底色半透明。正文、数据及明细放在卡内，底色上可留少量说明和模块标题。输入控件及弹层使用实白 `surface.container`。需要分组时先用信息层级和留白，再用 `border-subtle`（`#E5E5E5`）表达有意义的分隔。
- 工作台桌面共用四等份栅格，按内容选 `1+1+1+1`、`2+1+1`、`2+2`、`1+3` 或 `4`，并可调换顺序。跨栏卡包含跨过的槽宽，同行等高，相邻模块对齐同一组列边界。优先给宽表和长信息足够宽度。窄窗换行或堆叠，保留阅读顺序，宽表只在自身容器内横滚。
- 通用间距用 4 / 8 / 16 / 24 / 32。4 用于紧密关联，8 用于组内，16 用于常规内边距，24 用于关联模块分隔，32 用于区段切换。工作台常用模块间 32、外卡内边距与卡间槽 16、筛选控件间 8。比例条到状态列表留 16，由一侧负责。6、12 等精细间距只在已有组件或明确定义的紧凑关系中沿用。
- 同一信息组优先通过对齐、字重和间距组织。只去掉重复或装饰性的副标题、标签和说明，避免装饰性内框和分割线。保留独立区分所需的结构，以及会影响判断、填写或操作的信息。参照[设计原则](https://supply-chain-pds.zjhyydg.com/guide/principles/#清晰优先)。
- 检查整页、卡内和表内三个层级。纵横空隙由相邻关系中的一方统一控制。长文案先换行或调列宽，同层元素的基线、间距和高度保持一致。

参考 [Layout](https://supply-chain-pds.zjhyydg.com/components/layout/#数据页面的区域顺序)、[Grid](https://supply-chain-pds.zjhyydg.com/components/grid/#数据卡片的四等份栅格)、[Card](https://supply-chain-pds.zjhyydg.com/components/card/#数据面板)与[间距](https://supply-chain-pds.zjhyydg.com/foundation/spacing/#数据页面间距)。

## 3. 颜色、排版与数字

优先绑定语义 Token 和组件 Token。色板值可用于理解和校对，具体交互状态读组件示例。列出 Common 通用色时用 `#RRGGBB`，有透明度时用 `#RRGGBBAA`。

| 信息角色 | 现行颜色 |
| --- | --- |
| 重要标题、主题墨色、主数据 | `text-strong` · `#111111` |
| 标题、列表标题 | `text-title` · `#262626` |
| 正文 | `text-primary` · `#434343` |
| 次级正文 | `text-secondary` · `#595959` |
| 供应链常规链接 | `link.default` · `#595959`。查看详情、进入列表和普通帮助沿用灰色。 |
| 特殊说明链接 | Info · `#4263A0`。需要单独提醒用户查看的规则、口径或格式说明用蓝色。 |
| 辅助说明、弱化信息、输入占位 | `text-tertiary` · `#8C8C8C` |
| 异常或风险 / 跟进或警示 / 完成或按时 / 明确信息与操作 | Danger `#A3383D` / Warning `#B77928` / Success `#4F7754` / Info `#4263A0` |

功能色只落在有语义的数值、标签、比例条段或操作上。以「风险数 / 总数」为例，仅风险数用风险色。图标按自己的语义和交互 Token 取色。状态同时用文字表达。

常规中文正文用 14 / 22、400，强调用 500。中文字体首选 PingFang SC，沿用系统字体栈；数字角色用现有数字字体栈和等宽数字。工作台按下表选用角色。

| 工作台信息角色 | 字号 / 行高 / 字重 |
| --- | --- |
| 总览主指标 | 36 / 44 / 300 |
| 模块核心数据 | 28 / 36 / 300 |
| 处理状态统计 | 24 / 32 / 300 |
| 独立次级统计 | 20 / 28 / 300 |
| 卡内紧凑细分 | 16 / 24 / 400 |
| 模块标题 | 16 / 24 / 500 |
| 卡片标题 | 14 / 22 / 500 |
| 列表标题、正文、表头、明细与常规操作 | 12 / 18 / 400 |
| 异常简述 | 10 / 14 / 400 |

- 工作台统计数值 ≥20px 时，用样式在数值和中文业务单位间留 4px。小于 20px 时连续显示，如「12款」。比较型数字保持等宽。表格中的金额、数量、比例、日期和时间右对齐；具体精度、格式和时区按业务。
- 概览允许按规则缩写大数，并提供完整值。明细、精确金额与导出保留实际值。缺失值、未接入值或分母为零时用半角短横 `-`；真实零计数为 `0`，有效分母下的零比例为 `0%`。
- 中文名称允许自然换行，排序列与日期列口径一致。文本输入和搜索保留中文输入法组合输入，组合完成后再提交、检索或校验。

参考[颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/)、[排版与数字](https://supply-chain-pds.zjhyydg.com/foundation/typography/)及[中文优先](https://supply-chain-pds.zjhyydg.com/guide/chinese-first/)。

## 4. 交互、提示与可达性

- 先画出真实点击区。带内嵌标题的筛选框将标题纳入展开热区。Select 的值区和可见箭头用于展开，右侧显示清除按钮时仍可从值区打开。展开、焦点和清除规则见 [Select 选择器](https://supply-chain-pds.zjhyydg.com/components/select/)。工作台常用 32px 白底筛选控件。可点击统计值或整行在热区内响应，展示数值和相邻留白保持普通光标。检查移入、移出、按下和选中态。用键盘经过同一入口时应能辨认当前位置，字号、字重和组件几何保持稳定。
- 主操作和常用入口直接显示。次要操作按对象和任务决定是否收纳，保证鼠标、键盘和无悬停设备都能到达，显隐时保持布局稳定。参照[次要操作什么时候显示](https://supply-chain-pds.zjhyydg.com/playhook/design-decisions/#次要操作什么时候显示)。悬浮菜单按 [Menu 悬浮路径与验收](https://supply-chain-pds.zjhyydg.com/components/menu/#悬浮路径与验收)逐条实测。
- 模块锚点用于同页定位，当前项黑底白字。跳转和滚动跟随考虑实际吸顶区高度，确保标题露出。需要切换同一区域的内容时选 Tabs。点选页签时显示当前项选中样式，用键盘切换时同时保留可见的键盘位置。比例条与对应状态列表使用同一口径，段与状态能相互对照。
- 表格按列对齐，排序保留列宽，固定列和表头在滚动时保持可用。根据是否带图、是否在弹窗内选择明细密度。确实截断时才显示全文提示。参照 [Table 明细表布局](https://supply-chain-pds.zjhyydg.com/components/table/#明细表布局)。
- 确认、简短提示和常规表单选固定宽度，宽度档按任务选择。多列明细或尺寸变化明显的预览可选自适应宽高，最大宽度为可视宽度的 90%，同时受安全留白和场景更小上限约束。两种尺寸均按内容增高，桌面高度上限为可视高度减 96px，超出时只滚动正文。[Dialog 尺寸与选用](https://supply-chain-pds.zjhyydg.com/components/dialog/#尺寸与选用)。
- 表格弹窗先随可读列宽与内容区内边距增宽。达到尺寸上限还放不下时，才在表格内横滚，并保持右侧操作可达。参照 [Dialog 表格弹窗宽度与横滚](https://supply-chain-pds.zjhyydg.com/components/dialog/#表格弹窗宽度与横滚)。
- 必须在操作前知道的条件、影响或填法直接写在附近。补充解释选 Tooltip，含结构化内容或轻量操作选 Popover，提交结果按任务选择 Message 或 Notification。指标说明贴所属标题，写清对象和判定范围。
- 模态容器按标题、可滚动内容区、操作区组织。遮罩覆盖整个浏览器可视区域，隐藏背景滚动条并锁定背景滚动，保留原滚动位置和布局空间，确保页面内容与固定顶栏不横跳。弹窗内正文和表格仍可滚动。嵌套时，关闭最后一层才恢复背景滚动条及滚动能力。参照 [Dialog 模态浮层通用标准](https://supply-chain-pds.zjhyydg.com/components/dialog/#模态浮层通用标准)。阅读型长列表优先定位标题，编辑型先到首个可填字段。关闭后把焦点交还原触发处，列表内编辑回来定位该行。指针关闭显示组件当前适用的指针或业务状态，键盘关闭保留可见焦点。打开与返回分别实测，并检查中途切换输入方式。按任务安排禁用、加载、空数据、筛选无结果与错误。
- 用真实结果区分加载、无数据、筛选无结果、请求失败与无权限，并按实际可用动作引导下一步。见 [Empty 按真实结果选择反馈](https://supply-chain-pds.zjhyydg.com/components/empty/#按真实结果选择反馈)。
- 状态和风险同时提供可识别线索；字段错误就地指出问题与已知修正方式；非模态动态反馈应能被辅助技术感知并保留当前焦点。见[状态信息与颜色](https://supply-chain-pds.zjhyydg.com/foundation/colors/#状态信息与颜色)、[字段错误与修正](https://supply-chain-pds.zjhyydg.com/components/field/#字段错误与修正)、[状态反馈与焦点](https://supply-chain-pds.zjhyydg.com/components/message/#状态反馈与焦点)。

参考 [Tabs](https://supply-chain-pds.zjhyydg.com/components/tabs/)、[Link 页内模块定位](https://supply-chain-pds.zjhyydg.com/components/link/#页内模块定位)与 [Pagination 表格分页](https://supply-chain-pds.zjhyydg.com/components/pagination/#表格分页)。

## 5. 组件选用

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

## 6. 生成与验收

1. 先做可操作的主流程，再补适用的分支与状态。最少用实际示例数据验证一次筛选到明细、从明细到查看或编辑、保存后回显等本任务涉及的路径。
2. 工作台按 1440px、1920px 和实际使用窗口检查。用浏览器真实画面核对层级、对齐、换行、留白和遮挡，操作后复查弹窗与表格。窄窗横滚应能到最末列，吸顶区不得挡住标题和操作。参照[验收原则](https://supply-chain-pds.zjhyydg.com/playhook/acceptance/#验收原则)。
3. 实点入口及旁边的普通区域，核对清除、排序、分页、关闭、键盘焦点及空数据反馈。用中文输入法测试涉及录入或搜索的路径。
4. 交付可打开的 Demo，附上复用的组件或组合、验证的浏览器与尺寸、实际操作结果及待确认项。涉及 Safari 时，用 Safari 实测关键流程并单列结果。
