# calendar.notification · 日程通知卡（统一单包）

Octo 日程模块统一的 IM 通知卡片包，合并覆盖**待回复邀请**、**已应答/会前提醒**与**失效/取消终态**全生命周期，完全兼容 `octo-card-forge` (`adaptivecards-templating`) 与 `octo-server/pkg/cardtmpl/jsontmpl` 双引擎。

## 视图与状态映射

| View | Wire Profile | 业务状态 (`state`) | 核心交互与视觉 |
| --- | --- | --- | --- |
| `pending` | `octo/v2` | `needs_action` | 顶栏无右上状态徽章；上半内容 `body[0]` 整卡 `Container.selectAction` 跳日程详情；会议链接列独立 `Column.selectAction`；底部独立 `body[1]` `octo-surface-footer-default-actions` 分割线 + 右对齐 3 个 RSVP 按钮（`拒绝`/`待定`/`接受`，无左下重复「查看详情」） |
| `active` | `octo/v1` | `accepted`, `tentative`, `declined`, `reminder` | 顶栏 `${headerTitle}` 数据驱动（`日程邀请`/`日程提醒`）；右上角 0/1 项条件数组渲染语义徽章（`octo-badge-good-status` / `octo--badge-warning--uid-status` `#a95500` / `octo-badge-attention-status` / `octo-badge-accent-status`）；整卡 `body[0]` 跳详情 + 会议链接列可点；无底部操作栏 |
| `closed` | `octo/v1` | `cancelled`, `event_cancelled`, `modified` | 整卡置灰容器 `octo--surface-subtle--inset-md--uid-card` + 右上角 `octo-badge-neutral-status`；会议链接降级为纯文本不可点；无底部操作栏；全卡零 `selectAction` |

## 跨端红线说明

- 严格遵守双引擎兼容规范：零 `$when`、零 `equals()`、零点路径 `${a.b}`、零根节点 `selectAction`、所有 `Action.OpenUrl` 均为受信任 `https://`。
- 所有元数据行统一采用 `ColumnSet`（左列 60px + 右列 `stretch`，同规格 `TextBlock` `size: "Small"`, `spacing: "None"`），保证左右 0px 垂直对齐、相邻行距完全一致；参与人行 `+N` 胶囊紧跟人名右侧并垂直居中。
- 头部 16px 日历图标已使用公司自有 COS CDN 静态资源（有效态 `https://cdn.deepminer.com.cn/forge-icon/calendar-accent.svg`，置灰终态 `https://cdn.deepminer.com.cn/forge-icon/calendar-muted.svg`），无第三方外链、零 `data:image/` 内联图片，可直接通过 `octo-server` `cardmsg` 与客户端 `https://` 校验规则。
