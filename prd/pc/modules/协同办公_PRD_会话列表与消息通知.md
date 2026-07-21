# 协同办公 PRD - 会话列表与消息通知

## 1. 文档信息

| 项目 | 内容 |
|---|---|
| 产品名称 | 协同办公 |
| 模块名称 | 会话列表与消息通知 |
| 需求前缀 | CONVERSATION |
| 关联总览 | [协同办公_PRD_总览.md](../协同办公_PRD_总览.md) |
| 文档版本 | V1.18-websocket-realtime |
| 更新日期 | 2026-07-19 |

### 1.1 版本变更记录

| 版本 | 日期 | 变更说明 |
|---|---|---|
| V1.17-conversation-notification | 2026-07-09 | 新增会话列表与消息通知模块，覆盖最近会话、未读数、置顶、免打扰、删除会话列表项和新消息通知 |

### 1.2 维护规则

1. 本模块只维护会话列表、会话用户状态和消息通知相关规则。
2. 单聊消息发送、群聊消息发送、附件上传和消息右键菜单仍以对应消息模块为准。
3. `REQ-CONVERSATION-*`、`AC-CONVERSATION-*`、`TS-CONVERSATION-*` 编号保持稳定，后续新增能力从末尾追加。

---

## 2. 业务目标

会话列表与消息通知模块负责把单聊、群聊和新消息反馈聚合到主页面左侧会话区，让用户像使用企业微信一样快速识别最近沟通对象、未读消息、重要会话和免打扰状态，并在收到新消息时通过站内或桌面提醒及时回到会话。

---

## 3. 用户角色

| 角色 | 说明 |
|---|---|
| 已登录用户 | 可查看自己参与的单聊和群聊会话列表，维护自己的会话状态和通知偏好 |
| 单聊参与者 | 与好友存在 direct 会话，可接收单聊未读和通知 |
| 群成员 | 群聊 active 成员可接收群消息未读和通知 |
| 非参与者 / 登录过期用户 | 不可查看或操作任何无权会话 |

---

## 4. 用户流程

```text
用户登录进入主页面
-> 系统加载最近会话列表
-> 用户查看未读数、最后消息摘要和置顶状态
-> 用户点击会话进入单聊或群聊
-> 系统标记该会话已读并清零未读数
-> 新消息到达时，系统按通知偏好和免打扰策略展示提醒
```

```text
用户在会话列表中右键或点击更多操作
-> 选择置顶 / 取消置顶 / 免打扰 / 删除会话
-> 系统只更新当前用户视角下的会话状态
-> 会话列表重新排序或隐藏对应会话
```

---

## 5. 功能需求

| 需求 ID | 功能 | 说明 | 页面/入口 | API/服务 | 数据实体 | 优先级 |
|---|---|---|---|---|---|---|
| REQ-CONVERSATION-001 | 查看最近会话 | 主页面聚合展示当前用户参与的单聊和群聊最近会话 | 主页面会话列表 | `GET /conversations` | Conversation、Message、ConversationUserState | P0 |
| REQ-CONVERSATION-002 | 展示会话摘要 | 会话项展示头像、名称、最后消息摘要、最后消息时间、会话类型和发送状态 | 会话列表项 | `GET /conversations` | Conversation、Message、Group、User | P0 |
| REQ-CONVERSATION-003 | 展示未读与排序 | 会话列表展示未读数，并按置顶优先、更新时间倒序排序 | 会话列表 | `GET /conversations` | ConversationUserState | P0 |
| REQ-CONVERSATION-004 | 标记会话已读 | 用户打开会话或手动标记已读后，未读数清零并记录最后已读消息 | 会话列表、会话页 | `POST /conversations/{conversationId}/read` | ConversationUserState | P0 |
| REQ-CONVERSATION-005 | 删除会话列表项 | 用户可删除自己视角下的会话列表项，不删除实际消息；后续新消息或主动发起会话可恢复显示 | 会话列表更多菜单 | `PATCH /conversations/{conversationId}/visibility` | ConversationUserState | P1 |
| REQ-CONVERSATION-006 | 设置置顶与免打扰 | 用户可对单个会话设置置顶、取消置顶、开启或关闭免打扰，设置仅自己可见 | 会话列表更多菜单 | `PATCH /conversations/{conversationId}/settings` | ConversationUserState | P0/P1 |
| REQ-CONVERSATION-007 | 接收消息通知 | WebSocket 新消息到达时实时更新会话摘要和排序，并按全局通知偏好和会话免打扰策略展示站内通知、桌面通知或角标提醒 | 主页面、系统通知 | WebSocket `message:new`、`GET/PATCH /notifications/preferences` | NotificationPreference、ConversationUserState、REQ-REALTIME-008 | P0/P1 |
| REQ-CONVERSATION-008 | 权限与异常保护 | 未登录、登录过期、非会话参与者、被移除群成员或关系失效用户不能查看或操作无权会话 | 全局 | 会话与通知服务 | Conversation、ConversationUserState、GroupMember、Friendship | P0 |

---

## 6. 页面与交互

| 页面/组件 | 元素 | 说明 | 状态 |
|---|---|---|---|
| 主页面会话列表 | 会话项 | 展示头像、名称、最后消息摘要、时间、未读数、置顶标识、免打扰标识 | 加载中 / 已加载 / 空状态 / 加载失败 |
| 会话项 | 单击 | 打开单聊或群聊工作区，并触发标记已读 | 正常 / 无权限 / 会话失效 |
| 会话项更多菜单 | 置顶 / 取消置顶 | 当前用户私有排序设置，置顶会话展示在普通会话之前 | 操作中 / 成功 / 失败 |
| 会话项更多菜单 | 免打扰 / 取消免打扰 | 免打扰会话仍累计未读，但不触发强提醒 | 操作中 / 成功 / 失败 |
| 会话项更多菜单 | 标记已读 | 清空当前会话未读数 | 操作中 / 成功 / 失败 |
| 会话项更多菜单 | 删除会话 | 二次确认后隐藏当前用户视角下的会话列表项 | 确认中 / 已隐藏 / 失败 |
| 通知偏好入口 | 桌面通知、声音提醒、消息预览 | 用户可维护全局通知偏好 | 已开启 / 已关闭 / 权限受限 |
| 新消息通知 | 站内通知 / 桌面通知 / 角标 | 根据全局通知偏好、会话免打扰和系统权限决定是否展示 | 已触达 / 已抑制 / 失败 |

---

## 7. 字段校验

| 页面 | 字段 | 规则 | 错误提示 |
|---|---|---|---|
| 会话设置 | isPinned | boolean | 会话置顶设置无效 |
| 会话设置 | mutedUntil | 可为空；如为时间值必须晚于当前时间或符合长期免打扰约定 | 免打扰时间无效 |
| 会话可见性 | hiddenAt | 删除会话时由服务端写入，不允许客户端伪造历史时间 | 会话删除状态无效 |
| 通知偏好 | quietHoursStart / quietHoursEnd | 可为空；填写时必须为 `HH:mm` 格式，且成对出现 | 静默时间格式不正确 |

---

## 8. 状态与数据流转

| 状态 | 触发条件 | 下一状态 | 说明 |
|---|---|---|---|
| 会话列表未加载 | 用户进入主页面 | 加载中 / 登录过期 | 初始状态 |
| 会话列表加载中 | 调用 `GET /conversations` | 已加载 / 空状态 / 加载失败 | 展示 Spin 或骨架屏 |
| 会话列表已加载 | 获取列表成功 | 会话选中 / 刷新中 / 操作中 | 可进行打开、置顶、免打扰、删除 |
| 会话有未读 | 收到非当前用户发送的新消息 | 已读 / 免打扰未提示 | 未读数增加 |
| 会话已读 | 用户打开会话或标记已读 | 有未读 | `unreadCount` 清零 |
| 通知待触达 | 新消息保存成功 | 已触达 / 已抑制 / 触达失败 | 受全局偏好和会话免打扰影响 |
| 会话已隐藏 | 用户删除会话列表项 | 已恢复 | 新消息到达或用户主动重新打开会话时恢复 |

---

## 9. 权限规则

| 角色/状态 | 是否允许 | 规则说明 |
|---|---|---|
| 未登录用户 | 否 | 不可查看会话列表、未读数或通知偏好 |
| 登录态过期用户 | 否 | 请求返回登录过期，并引导重新登录 |
| 会话参与者 | 是 | 可查看自己参与的会话摘要和未读数 |
| 非会话参与者 | 否 | 不可通过会话 ID 查询、标记已读或设置会话偏好 |
| active 群成员 | 是 | 可接收群会话未读和通知 |
| 已退群 / 被移除成员 | 部分允许 | 默认仅可按群聊模块规则只读历史，不再接收新消息通知 |
| 被删除好友关系 | 部分允许 | 历史会话可按消息模块规则只读，新消息通知不得继续触发 |
| 当前用户 | 是 | 置顶、免打扰、隐藏和通知偏好只影响当前用户 |

---

## 10. 异常与边界

| 场景 | 期望结果 | 覆盖需求 |
|---|---|---|
| 当前用户没有任何会话 | 展示空状态，并提供添加好友或进入通讯录入口 | REQ-CONVERSATION-001 |
| 最后一条消息为图片、视频、文件或压缩文件 | 摘要展示类型文案，如“[图片]”“[文件]”，不直接暴露敏感存储地址 | REQ-CONVERSATION-002 |
| 未读数超过 99 | 角标展示 `99+`，实际数值仍由服务端保存 | REQ-CONVERSATION-003 |
| 用户连续快速标记已读 | 服务端幂等处理，未读数不出现负数 | REQ-CONVERSATION-004 |
| 用户删除会话后收到新消息 | 会话重新出现在列表，并按规则累计未读 | REQ-CONVERSATION-005 |
| 会话免打扰开启 | 不弹出强通知，但会话列表仍展示未读数和弱提醒 | REQ-CONVERSATION-006、REQ-CONVERSATION-007 |
| 浏览器或系统通知权限被禁用 | 站内角标和会话未读正常展示，并提示可在系统中开启通知 | REQ-CONVERSATION-007 |
| 非参与者猜测 conversationId 操作 | 服务端返回无权限或不存在，不泄露会话信息 | REQ-CONVERSATION-008 |
| 网络异常或服务端失败 | 保留当前列表状态，展示失败提示和重试入口 | REQ-CONVERSATION-008 |

---

## 11. 验收标准

| AC ID | 关联需求 | 验收标准 | 类型 |
|---|---|---|---|
| AC-CONVERSATION-001 | REQ-CONVERSATION-001 | Given 用户已登录且存在单聊或群聊 When 进入主页面 Then 会话列表展示当前用户有权访问的最近会话 | 正常 |
| AC-CONVERSATION-002 | REQ-CONVERSATION-001 | Given 用户没有任何会话 When 进入主页面 Then 展示会话空状态和可继续操作的入口 | 空状态 |
| AC-CONVERSATION-003 | REQ-CONVERSATION-002 | Given 会话存在最后一条消息 When 会话列表加载完成 Then 会话项展示头像、名称、摘要、时间和类型标识 | 正常 |
| AC-CONVERSATION-004 | REQ-CONVERSATION-003 | Given 会话存在未读消息 When 会话列表加载完成 Then 对应会话展示未读角标 | 正常 |
| AC-CONVERSATION-005 | REQ-CONVERSATION-003 | Given 同时存在置顶和普通会话 When 会话列表排序 Then 置顶会话在前，普通会话按最后更新时间倒序排列 | 正常 |
| AC-CONVERSATION-006 | REQ-CONVERSATION-004 | Given 会话有未读消息 When 用户打开会话或标记已读 Then 未读数清零并记录最后已读消息 | 正常 |
| AC-CONVERSATION-007 | REQ-CONVERSATION-005 | Given 用户删除某个会话列表项 When 二次确认成功 Then 该会话从当前用户会话列表隐藏，历史消息不被删除 | 正常 |
| AC-CONVERSATION-008 | REQ-CONVERSATION-005 | Given 隐藏会话收到新消息 When 会话列表刷新 Then 该会话重新出现并展示未读 | 边界 |
| AC-CONVERSATION-009 | REQ-CONVERSATION-006 | Given 用户设置会话置顶 When 保存成功 Then 该会话在当前用户列表中置顶展示 | 正常 |
| AC-CONVERSATION-010 | REQ-CONVERSATION-006 | Given 用户开启会话免打扰 When 新消息到达 Then 不展示强通知但未读数正常增加 | 正常 |
| AC-CONVERSATION-011 | REQ-CONVERSATION-007 | Given 用户开启通知且会话未免打扰 When 收到新消息 Then 系统展示站内或桌面通知 | 正常 |
| AC-CONVERSATION-012 | REQ-CONVERSATION-007 | Given 用户关闭通知预览 When 收到新消息 Then 通知不展示具体消息内容 | 隐私 |
| AC-CONVERSATION-013 | REQ-CONVERSATION-008 | Given 未登录或登录过期 When 请求会话列表或通知偏好 Then 系统拒绝并引导重新登录 | 权限 |
| AC-CONVERSATION-014 | REQ-CONVERSATION-008 | Given 当前用户不是会话参与者 When 操作会话设置或标记已读 Then 系统拒绝且不泄露会话详情 | 权限 |
| AC-CONVERSATION-015 | REQ-CONVERSATION-002 / REQ-CONVERSATION-003 / REQ-CONVERSATION-007 / REQ-REALTIME-008 | Given 用户停留在主页面 When 收到单聊或群聊实时新消息 Then 对应会话摘要、时间和排序无需刷新即可更新 | 实时 |

---

## 12. 测试关注点

| 测试场景 ID | 覆盖需求 | 场景 | 测试层级 |
|---|---|---|---|
| TS-CONVERSATION-001 | REQ-CONVERSATION-001 | 会话列表加载当前用户单聊和群聊 | API/UI/E2E |
| TS-CONVERSATION-002 | REQ-CONVERSATION-001 | 无会话时展示空状态和入口 | UI/E2E |
| TS-CONVERSATION-003 | REQ-CONVERSATION-002 | 文本、图片、视频、文件等不同最后消息摘要展示正确 | 单元/UI |
| TS-CONVERSATION-004 | REQ-CONVERSATION-003 | 未读数展示、`99+` 边界和清零逻辑 | 单元/API/UI |
| TS-CONVERSATION-005 | REQ-CONVERSATION-003 | 置顶会话和普通会话排序规则 | 单元/API/UI |
| TS-CONVERSATION-006 | REQ-CONVERSATION-004 | 打开会话和手动标记已读的幂等处理 | API/E2E |
| TS-CONVERSATION-007 | REQ-CONVERSATION-005 | 删除会话列表项不删除历史消息 | API/UI/E2E |
| TS-CONVERSATION-008 | REQ-CONVERSATION-005 | 隐藏会话收到新消息后恢复显示 | API/E2E |
| TS-CONVERSATION-009 | REQ-CONVERSATION-006 | 置顶、取消置顶、免打扰、取消免打扰操作反馈 | API/UI/E2E |
| TS-CONVERSATION-010 | REQ-CONVERSATION-006 | 会话偏好仅对当前用户生效 | API/集成 |
| TS-CONVERSATION-011 | REQ-CONVERSATION-007 | 新消息触发站内通知和未读角标 | UI/E2E |
| TS-CONVERSATION-012 | REQ-CONVERSATION-007 | 免打扰、静默时段和关闭预览时通知被正确抑制或脱敏 | 单元/API/UI |
| TS-CONVERSATION-013 | REQ-CONVERSATION-008 | 未登录、登录过期请求被拒绝 | API/E2E |
| TS-CONVERSATION-014 | REQ-CONVERSATION-008 | 非参与者无法查看或操作会话 | API/安全测试 |
| TS-CONVERSATION-015 | REQ-CONVERSATION-002 / REQ-CONVERSATION-003 / REQ-CONVERSATION-007 / REQ-REALTIME-008 | WebSocket 新消息实时更新会话摘要、时间和排序 | 单元、WebSocket 集成、UI/E2E |

---

## 13. 待确认问题

| 问题 ID | 问题 | 影响 | 默认处理建议 |
|---|---|---|---|
| Q-CONVERSATION-001 | 桌面端是否使用系统级通知，还是仅使用站内通知？ | 影响技术实现和 E2E 验证方式 | PRD 先要求同时支持站内通知，系统级通知作为可用时增强 |
| Q-CONVERSATION-002 | 多端同时在线时未读数是否实时同步？ | 影响 WebSocket 或轮询策略 | 本期先要求当前客户端内刷新，后续多端同步单独扩展 |

---

## 14. PRD 使用说明

1. 开发会话列表时，优先实现 `REQ-CONVERSATION-001` 至 `REQ-CONVERSATION-004`，确保主页面、单聊和群聊能形成基础闭环。
2. 开发通知能力时，必须同时校验全局通知偏好、会话免打扰和当前用户对会话的访问权限。
3. 删除会话列表项只影响当前用户视角，不得删除 `Message`、`Conversation` 或其他用户的会话状态。
