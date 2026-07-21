# 协同办公 PRD 总览

## 1. 文档信息

| 项目 | 内容 |
|---|---|
| 产品名称 | 协同办公 |
| 产品类型 | 企业即时通讯 / 协同办公客户端 |
| 当前版本范围 | 登录与注册、主页面、个人信息、添加好友、好友申请处理、通讯录、企业组织通讯录、好友管理、好友消息、群聊、实时通讯、群公告、群文件、共享协作文档、会话列表与消息通知、会话分组、全局消息搜索、搜索历史、搜索结果导出、消息已读回执、消息撤回与删除、语音消息 |
| 目标用户 | 企业个人用户、团队成员、项目协作者 |
| 目标平台 | 桌面端优先（Windows / macOS），Web 基础适配 |
| UI 风格 | Ant Design 5.x，浅色主题 |
| 文档版本 | V1.30-shared-xlsx |
| 更新日期 | 2026-07-20 |

### 1.1 版本变更记录

| 版本 | 日期 | 变更说明 |
|---|---|---|
| V1.5-friend-add | 2026-07-07 | 在原单文件 PRD 中新增添加好友模块 |
| V1.6-prd-split-friend | 2026-07-07 | 按新版 prd-normalizer 规则拆分为总览 PRD + 独立模块 PRD，并重新整理添加好友需求 |
| V1.7-profile-info | 2026-07-07 | 新增个人信息模块，支持修改昵称、地址，并补充添加好友时展示公开个人信息 |
| V1.8-friend-request-confirm | 2026-07-07 | 将好友申请验证消息、对方已申请时直接同意入口纳入本期范围 |
| V1.9-friend-message | 2026-07-07 | 新增好友消息模块，支持已互为好友的用户发送、接收和查看文本消息 |
| V1.10-message-types | 2026-07-08 | 扩展好友消息类型，支持文本、图片、表情、视频、文件和压缩文件 |
| V1.11-message-context-menu | 2026-07-08 | 新增聊天框鼠标右键操作菜单，支持复制、粘贴、转发和引用 |
| V1.12-main-page | 2026-07-08 | 新增主页面模块，参考企业微信式桌面协同 IM 布局，串联个人信息、添加好友和好友消息入口 |
| V1.13-friend-request-center | 2026-07-09 | 新增好友申请处理模块，支持独立查看收到和发出的申请、同意、拒绝、取消待处理申请和状态反馈 |
| V1.14-contact-list | 2026-07-09 | 新增通讯录模块，支持好友联系人列表、搜索、详情查看、空状态引导和发起单聊 |
| V1.15-friend-management | 2026-07-09 | 新增好友管理模块，支持好友备注、标签、删除好友、拉黑/解除拉黑和关系状态同步 |
| V1.16-group-chat | 2026-07-09 | 新增群聊模块，支持创建群聊、邀请好友入群、成员列表、群消息、退群、移除成员和群主解散 |
| V1.17-conversation-notification | 2026-07-09 | 新增会话列表与消息通知模块，支持最近会话、未读数、置顶、免打扰、会话删除和新消息通知 |
| V1.18-global-message-search | 2026-07-10 | 新增全局消息搜索模块，支持跨单聊和群聊搜索历史消息、筛选结果并跳转消息位置 |
| V1.19-message-read-receipt | 2026-07-10 | 新增消息已读回执模块，支持单聊已读/未读、群聊已读人数、未读人数和已读明细 |
| V1.20-prd-traceability-fix | 2026-07-10 | 新增登录注册独立模块 PRD，统一旧模块 REQ/AC/TS 追踪格式，并同步待确认问题表 |
| V1.21-message-recall-delete | 2026-07-12 | 新增消息撤回与删除模块，支持发送方限时撤回、个人视角删除、撤回占位、会话列表和搜索结果联动 |
| V1.22-voice-message | 2026-07-12 | 新增语音消息模块，支持单聊和群聊录制语音、试听、发送、播放、权限与异常反馈 |
| V1.23-org-directory | 2026-07-12 | 新增企业组织通讯录模块，支持部门树、部门成员、员工搜索、员工详情和从组织联系人发起沟通 |
| V1.24-group-announcement | 2026-07-12 | 新增群公告模块，支持群主发布、编辑、删除群公告，群成员查看最新公告和公告历史 |
| V1.25-group-file | 2026-07-12 | 新增群文件模块，支持群成员查看、上传、下载群文件，上传者和群主删除群文件 |
| V1.26-conversation-group | 2026-07-12 | 新增会话分组模块，支持用户私有分组、分组筛选、创建、重命名、删除和移动会话 |
| V1.27-search-history | 2026-07-12 | 新增搜索历史模块，支持保存、查看、复用、删除单条和清空个人搜索历史 |
| V1.28-search-result-export | 2026-07-12 | 新增搜索结果导出模块，支持按当前搜索条件导出可见搜索结果摘要 |
| V1.29-realtime-websocket | 2026-07-19 | 新增实时通讯模块，明确使用 WebSocket 完成单聊和群聊在线收发、鉴权、发送确认、重连及漏消息补拉 |
| V1.30-shared-xlsx | 2026-07-20 | 新增共享协作文档模块，支持单聊/群聊 XLSX 上传、逐人授权、浏览器内嵌、多人协同编辑、后台版本和离群撤权 |

### 1.2 维护规则

1. 总览 PRD 只维护产品范围、模块地图、全局规则、全局需求索引和模块链接。
2. 具体业务规则、页面交互、验收标准和测试关注点写入对应模块 PRD。
3. 已有 `REQ-*`、`AC-*`、`TS-*` 编号保持稳定，不因拆分文档而重排。
4. 新增桌面端独立业务域时，优先在 `prd/pc/modules/` 下新增模块 PRD，并同步更新本总览；移动端需求独立维护在 `prd/mob/`。
5. 不允许在 PRD 中写入真实密钥、真实数据库连接串、密码哈希、token 等敏感信息。

---

## 2. 产品概述

协同办公系统首期以账号体系和登录认证为基础，逐步扩展到主页面、个人信息、好友关系、通讯录、会话消息、组织协作和文件协作。当前版本覆盖“主页面”“个人信息”“根据账号添加好友”“好友申请处理”“通讯录”“企业组织通讯录”“好友管理”“好友消息”“群聊”“群公告”“群文件”“会话列表与消息通知”“会话分组”“全局消息搜索”“搜索历史”“搜索结果导出”“消息已读回执”“消息撤回与删除”和“语音消息”：用户登录后进入参考企业微信信息架构的主页面，通过侧边导航、会话列表、通讯录、好友入口和个人信息入口进入核心功能；用户可在通讯录中查看好友联系人，也可进入组织通讯录按部门树、员工搜索和员工详情找到同事并发起沟通；用户可在会话列表中查看最近单聊与群聊、未读数、最后一条消息摘要、置顶与免打扰状态，可按自己的工作习惯创建会话分组并筛选会话，并通过新消息通知及时回到沟通现场；用户可跨单聊和群聊搜索历史消息，按会话、消息类型、发送人和时间范围筛选，跳转到对应消息上下文，可查看、复用、删除和清空个人搜索历史，并可将当前权限范围内的搜索结果摘要导出；用户可查看自己发送消息的单聊已读状态、群聊已读统计和群聊已读成员明细；用户可集中查看收到和发出的好友申请，并对申请执行同意、拒绝、取消待处理申请等操作；双方建立好友关系后，新联系人进入通讯录，用户可查看联系人详情、设置备注/标签、删除好友、拉黑或解除拉黑，并从联系人发起单聊；用户也可选择好友创建群聊，在群会话中与多个成员发送和查看消息，群主可发布公告，群成员可集中查看群公告和群共享文件；在单聊或群聊会话中可发送和查看文本、图片、表情、语音、视频、文件、压缩文件消息，并可通过聊天框右键菜单完成复制、粘贴、转发、引用、撤回和删除。

## 3. 当前版本范围

| 模块 | 包含能力 | 优先级 | 模块 PRD |
|---|---|---|---|
| 登录与注册 | 登录、注册、自动登录、路由守卫、登录态失效、退出登录 | P0/P1 | [协同办公_PRD_登录注册.md](modules/协同办公_PRD_登录注册.md) |
| 主页面 | 登录后默认进入主页面，提供侧边导航、会话列表、好友入口、个人信息入口、添加好友入口、单聊工作区和全局登录态反馈 | P0 | [协同办公_PRD_主页面.md](modules/协同办公_PRD_主页面.md) |
| 个人信息 | 查看当前个人信息、修改昵称、修改地址、为好友搜索提供公开资料 | P0 | [协同办公_PRD_个人信息.md](modules/协同办公_PRD_个人信息.md) |
| 添加好友 | 根据账号搜索用户、发送带验证消息的好友申请、处理重复申请与已是好友状态、对方已申请时直接同意、登录态保护 | P0 | [协同办公_PRD_添加好友.md](modules/协同办公_PRD_添加好友.md) |
| 好友申请处理 | 独立查看收到和发出的好友申请，支持同意、拒绝、取消待处理申请、状态展示和异常反馈 | P0/P1 | [协同办公_PRD_好友申请处理.md](modules/协同办公_PRD_好友申请处理.md) |
| 通讯录 | 查看好友联系人列表、搜索联系人、查看联系人详情、从联系人发起单聊，并在空状态引导添加好友 | P0 | [协同办公_PRD_通讯录.md](modules/协同办公_PRD_通讯录.md) |
| 企业组织通讯录 | 查看组织部门树、部门成员、员工搜索、员工详情，并从组织联系人发起沟通 | P0/P1 | [协同办公_PRD_企业组织通讯录.md](modules/协同办公_PRD_企业组织通讯录.md) |
| 好友管理 | 维护好友关系，支持好友备注、标签、删除好友、拉黑/解除拉黑，并同步影响通讯录和消息发送权限 | P0/P1 | [协同办公_PRD_好友管理.md](modules/协同办公_PRD_好友管理.md) |
| 好友消息 | 已互为好友的用户可进入单聊会话、发送文本、图片、表情、视频、文件、压缩文件消息，查看消息列表，通过右键菜单复制、粘贴、转发、引用消息，并处理空消息、超长消息、超大附件、登录态失效和非好友发送拦截 | P0 | [协同办公_PRD_好友消息.md](modules/协同办公_PRD_好友消息.md) |
| 群聊 | 创建群聊、邀请好友入群、查看成员列表、发送群消息、普通成员退群、群主移除成员和解散群聊 | P0/P1 | [协同办公_PRD_群聊.md](modules/协同办公_PRD_群聊.md) |
| 实时通讯 | 使用 WebSocket 建立已鉴权长连接，支持单聊和群聊实时收发、发送确认、去重、自动重连、漏消息补拉和会话摘要更新 | P0/P1 | [协同办公_PRD_实时通讯.md](modules/协同办公_PRD_实时通讯.md) |
| 群公告 | 群主发布、编辑和删除群公告，群成员查看最新公告和公告历史，并处理权限与异常反馈 | P0/P1 | [协同办公_PRD_群公告.md](modules/协同办公_PRD_群公告.md) |
| 群文件 | 群成员查看、上传和下载群共享文件，上传者和群主删除群文件，并复用附件安全校验 | P0/P1 | [协同办公_PRD_群文件.md](modules/协同办公_PRD_群文件.md) |
| 共享协作文档 | 单聊和群聊上传 XLSX、逐人授予查看/编辑权限、发送文档卡片、浏览器内嵌并多人协同编辑，后台保留版本 | P0/P1 | [协同办公_PRD_共享协作文档.md](modules/协同办公_PRD_共享协作文档.md) |
| 会话列表与消息通知 | 聚合单聊和群聊最近会话，展示最后消息、未读数、置顶、免打扰和通知状态，支持打开会话、标记已读、删除会话入口和新消息提醒 | P0/P1 | [协同办公_PRD_会话列表与消息通知.md](modules/协同办公_PRD_会话列表与消息通知.md) |
| 会话分组 | 用户可创建私有会话分组、按分组筛选会话，并将单聊或群聊移动到指定分组 | P0/P1 | [协同办公_PRD_会话分组.md](modules/协同办公_PRD_会话分组.md) |
| 全局消息搜索 | 支持跨单聊和群聊搜索历史消息，按会话、联系人/群聊、消息类型和时间范围筛选，并跳转到消息上下文 | P0/P1 | [协同办公_PRD_全局消息搜索.md](modules/协同办公_PRD_全局消息搜索.md) |
| 搜索历史 | 自动保存用户搜索关键词和筛选条件，支持查看、复用、删除单条和清空搜索历史 | P0/P1 | [协同办公_PRD_搜索历史.md](modules/协同办公_PRD_搜索历史.md) |
| 搜索结果导出 | 支持按当前搜索条件导出当前用户有权查看的搜索结果摘要，覆盖字段选择、格式选择、进度反馈和权限保护 | P0/P1 | [协同办公_PRD_搜索结果导出.md](modules/协同办公_PRD_搜索结果导出.md) |
| 消息已读回执 | 支持单聊展示已读/未读，群聊展示已读人数、未读人数和成员明细，并与会话级已读状态同步 | P0/P1 | [协同办公_PRD_消息已读回执.md](modules/协同办公_PRD_消息已读回执.md) |
| 消息撤回与删除 | 支持发送方限时撤回自己发送的单聊/群聊消息，支持当前用户删除自己视角消息，并同步会话摘要、搜索和消息展示状态 | P0/P1 | [协同办公_PRD_消息撤回与删除.md](modules/协同办公_PRD_消息撤回与删除.md) |
| 语音消息 | 支持单聊和群聊录制语音、试听、发送、播放、时长校验、权限保护和异常反馈 | P0/P1 | [协同办公_PRD_语音消息.md](modules/协同办公_PRD_语音消息.md) |

## 4. 当前版本不包含

| 暂不包含模块 | 说明 |
|---|---|
| 好友申请批量处理 | 本期好友申请处理模块支持单条同意、拒绝和取消待处理申请，不支持批量处理、自动通过和申请分组 |
| 组织架构编辑 / 组织管理后台 | 本期企业组织通讯录仅支持客户端查看和发起沟通，不支持部门、员工和权限配置管理 |
| 语音转文字 / 实时语音通话 | 本期语音消息仅支持异步录制、发送和播放，不支持语音转文字或实时通话 |
| 消息物理删除 / 管理员强制删除 | 本期仅支持发送方限时撤回和当前用户个人视角删除，不支持管理员强制删除或全员物理删除历史消息 |
| 企业管理后台 | 不属于当前版本 |
| 第三方登录 / 找回密码 | 不属于当前版本 |

---

## 5. 模块地图

| 模块 | 业务目标 | 依赖关系 | 后续扩展 |
|---|---|---|---|
| 登录与注册 | 建立用户身份和登录态 | User、AuthSession、JWT | 找回密码、刷新 token、第三方登录 |
| 主页面 | 作为登录后的第一工作区，统一承载导航、会话入口、好友入口、个人信息入口和单聊内容区 | 登录态、User、Conversation、Friendship、Message | 工作台、应用中心 |
| 个人信息 | 让用户维护可展示的基础资料 | 登录态、User | 头像、部门、职位、个人签名、隐私设置 |
| 添加好友 | 让已登录用户通过账号建立好友申请关系，并通过公开个人信息确认目标用户；当对方已发来申请时可直接同意 | 登录态、User、个人信息、FriendRequest、Friendship | 好友申请列表、通讯录、单聊入口 |
| 好友申请处理 | 统一处理收到和发出的好友申请，承接添加好友模块的申请生命周期 | 登录态、User、FriendRequest、Friendship | 批量处理、自动通过、申请分组 |
| 通讯录 | 管理和查看已建立好友关系的联系人，提供联系人详情和单聊入口 | 登录态、User、Friendship、Conversation | 好友分组排序、通讯录导出 |
| 企业组织通讯录 | 让企业员工按组织架构查找同事、查看工作资料并发起内部沟通 | 登录态、User、Organization、Department、OrganizationMember、Conversation | 组织架构编辑、跨组织通讯录、通讯录导出 |
| 好友管理 | 维护已建立或曾建立的好友关系，管理备注、标签、删除和黑名单状态 | 登录态、User、Friendship、FriendRelationSetting、FriendTag、Conversation | 隐私设置、关系审计、批量标签 |
| 好友消息 | 让已互为好友的用户在单聊会话中发送和查看文本、图片、表情、视频、文件、压缩文件消息 | 登录态、User、Friendship、Conversation、Message、MessageAttachment | 消息编辑、自定义表情包 |
| 群聊 | 让多个群成员在同一群会话中协作沟通，支持基础成员管理和群消息 | 登录态、User、Friendship、FriendRelationSetting、Group、GroupMember、Conversation、Message、MessageAttachment | 群管理员、群禁言、群二维码 |
| 实时通讯 | 让在线用户无需刷新即可可靠收发单聊和群聊消息，并在网络恢复后补齐遗漏消息 | 登录态、AuthSession、Conversation、GroupMember、Message、好友消息、群聊、会话列表 | 在线状态、输入中提示、跨实例广播 |
| 群公告 | 让群主向群成员发布重要通知，群成员可查看最新公告和公告历史 | 登录态、User、Group、GroupMember、GroupAnnouncement | 公告确认回执、富文本公告、群管理员发布公告 |
| 群文件 | 让群成员集中管理群共享文件，支持上传、查看、下载和权限删除 | 登录态、User、Group、GroupMember、MessageAttachment、GroupFile | 文件夹、在线预览、容量配额、附件正文搜索 |
| 共享协作文档 | 让单聊或群聊成员共同编辑同一份表格，并由上传者逐人控制查看和编辑权限 | 登录态、Conversation、GroupMember、Message、MessageAttachment、SharedDocument、在线 Office 服务 | DOCX、用户可见版本恢复、容量配额 |
| 会话列表与消息通知 | 让用户在主页面快速识别最近沟通、未读消息和提醒优先级，并从通知或列表回到单聊/群聊 | 登录态、User、Conversation、Message、ConversationUserState、NotificationPreference | 多端同步、系统通知中心 |
| 会话分组 | 让用户按项目、客户或工作习惯整理自己的单聊和群聊会话 | 登录态、User、Conversation、ConversationUserState、ConversationGroup | 多级分组、智能分组、分组颜色和图标 |
| 全局消息搜索 | 让用户跨单聊和群聊找回历史消息，并从搜索结果跳转到会话上下文 | 登录态、User、Conversation、Message、MessageAttachment、GroupMember、Friendship、SearchQuery、SearchResult | 附件正文搜索 |
| 搜索历史 | 让用户快速复用最近搜索关键词和筛选条件，减少重复输入 | 登录态、User、SearchQuery、SearchHistory | 热门搜索、搜索建议、多端实时同步 |
| 搜索结果导出 | 让用户将可见搜索结果沉淀为本地文件，用于复盘、交接和离线查阅 | 登录态、User、SearchQuery、SearchResult、SearchExportRequest、SearchExportResult | 批量后台导出、导出模板、审计水印 |
| 消息已读回执 | 让发送方确认单聊或群聊消息是否被对方/成员阅读，并支持群聊已读统计 | 登录态、User、Conversation、Message、MessageReadReceipt、ConversationUserState、Friendship、GroupMember | 视口级已读、多端已读同步、已读隐私设置 |
| 消息撤回与删除 | 让发送方在误发后限时撤回消息，并让用户隐藏自己视角下不想保留的消息 | 登录态、User、Conversation、Message、MessageAttachment、MessageUserState、ConversationUserState、SearchResult、MessageReadReceipt | 撤回后重新编辑、批量删除、管理员强制删除 |
| 语音消息 | 让用户在单聊或群聊中录制、发送和播放异步语音消息 | 登录态、User、Conversation、Message、MessageAttachment、Friendship、GroupMember、ConversationUserState | 语音转文字、倍速播放、实时语音通话 |

---

## 6. 全局 API 需求清单

| API | 方法 | 鉴权 | 用途 | 关联需求 |
|---|---|---|---|---|
| `/auth/register` | POST | 无 | 注册账号，成功后返回当前用户和登录态 | REQ-AUTH-002、REQ-AUTH-003 |
| `/auth/login` | POST | 无 | 使用账号密码登录 | REQ-AUTH-001 |
| `/auth/me` | GET | 需要 | 获取当前登录用户，校验登录态 | REQ-AUTH-004、REQ-AUTH-005 |
| `/auth/logout` | POST | 需要 | 退出登录并使当前会话失效 | REQ-AUTH-006 |
| `/app/bootstrap` | GET | 需要 | 主页面初始化时获取当前用户、导航可见性、最近会话摘要和基础入口状态 | REQ-MAIN-001、REQ-MAIN-002、REQ-MAIN-003、REQ-MAIN-006 |
| `/users/me/profile` | GET | 需要 | 获取当前用户个人信息 | REQ-PROFILE-001、REQ-PROFILE-004 |
| `/users/me/profile` | PATCH | 需要 | 修改当前用户昵称、地址等个人信息 | REQ-PROFILE-002、REQ-PROFILE-003、REQ-PROFILE-004 |
| `/friends/search?account=` | GET | 需要 | 根据账号精确搜索用户，并返回目标用户公开个人信息、可添加状态、已是好友、已申请、待我处理等关系状态 | REQ-FRIEND-002、REQ-FRIEND-004、REQ-FRIEND-005、REQ-FRIEND-006 |
| `/friends/requests` | POST | 需要 | 向指定用户发送好友申请，支持填写验证消息，服务端必须做重复关系与并发幂等校验 | REQ-FRIEND-003、REQ-FRIEND-004、REQ-FRIEND-005、REQ-FRIEND-007 |
| `/friends/requests` | GET | 需要 | 获取当前用户收到和发出的好友申请列表，支持方向、状态和分页筛选 | REQ-REQUEST-002、REQ-REQUEST-005、REQ-REQUEST-007、REQ-REQUEST-008 |
| `/friends/requests/{requestId}/accept` | POST | 需要 | 当前用户直接同意对方已发来的待处理好友申请，并建立好友关系 | REQ-FRIEND-004、REQ-FRIEND-005、REQ-FRIEND-008 |
| `/friends/requests/{requestId}/reject` | POST | 需要 | 当前用户拒绝自己收到的待处理好友申请 | REQ-REQUEST-004、REQ-REQUEST-007、REQ-REQUEST-008 |
| `/friends/requests/{requestId}/cancel` | POST | 需要 | 当前用户取消自己发出的待处理好友申请 | REQ-REQUEST-006、REQ-REQUEST-007、REQ-REQUEST-008 |
| `/contacts` | GET | 需要 | 获取当前用户的好友通讯录列表，支持关键字、分页和分组信息 | REQ-CONTACT-002、REQ-CONTACT-003、REQ-CONTACT-007、REQ-CONTACT-008 |
| `/contacts/{userId}` | GET | 需要 | 获取当前用户某个好友联系人的详情信息 | REQ-CONTACT-004、REQ-CONTACT-007、REQ-CONTACT-008 |
| `/contacts/{userId}/conversation` | POST | 需要 | 从联系人详情获取或创建一对一会话，并返回好友消息入口所需信息 | REQ-CONTACT-005、REQ-CONTACT-007、REQ-CONTACT-008、REQ-MESSAGE-001、REQ-MESSAGE-002 |
| `/organization` | GET | 需要 | 获取当前用户所属组织摘要和组织通讯录可见状态 | REQ-ORG-001、REQ-ORG-007、REQ-ORG-008 |
| `/organization/departments/tree` | GET | 需要 | 获取当前用户有权查看的组织部门树 | REQ-ORG-002、REQ-ORG-007、REQ-ORG-008 |
| `/organization/departments/{departmentId}/members` | GET | 需要 | 获取指定部门下当前用户有权查看的员工列表 | REQ-ORG-003、REQ-ORG-007、REQ-ORG-008 |
| `/organization/users/search?keyword=` | GET | 需要 | 按姓名、账号、部门或职位搜索当前组织员工 | REQ-ORG-004、REQ-ORG-007、REQ-ORG-008 |
| `/organization/users/{userId}` | GET | 需要 | 获取当前用户有权查看的组织员工工作资料详情 | REQ-ORG-005、REQ-ORG-007 |
| `/organization/users/{userId}/conversation` | POST | 需要 | 从组织员工详情发起或打开单聊会话；如需先加好友则返回添加好友流程状态 | REQ-ORG-006、REQ-ORG-007、REQ-MESSAGE-001 |
| `/friends/{friendUserId}/relation` | GET | 需要 | 获取当前用户与目标用户的好友关系状态、备注、标签和可用操作 | REQ-RELATION-001、REQ-RELATION-002、REQ-RELATION-008 |
| `/friends/{friendUserId}/relation` | PATCH | 需要 | 修改当前用户对好友的备注名和标签关联 | REQ-RELATION-003、REQ-RELATION-004、REQ-RELATION-008 |
| `/friends/{friendUserId}` | DELETE | 需要 | 删除当前用户与目标用户的好友关系，并同步消息发送权限 | REQ-RELATION-005、REQ-RELATION-008 |
| `/friends/{friendUserId}/block` | POST | 需要 | 将目标用户加入当前用户黑名单 | REQ-RELATION-006、REQ-RELATION-008 |
| `/friends/{friendUserId}/block` | DELETE | 需要 | 解除当前用户对目标用户的拉黑状态 | REQ-RELATION-007、REQ-RELATION-008 |
| `/friend-tags` | GET/POST/PATCH/DELETE | 需要 | 管理当前用户自己的好友标签，用于好友管理和通讯录筛选 | REQ-RELATION-004、REQ-RELATION-008 |
| `/conversations/direct` | POST | 需要 | 根据好友用户 ID 获取或创建一对一会话，非好友关系不得创建 | REQ-MESSAGE-001、REQ-MESSAGE-002、REQ-MESSAGE-006 |
| `/conversations/{conversationId}/messages` | GET | 需要 | 分页获取当前用户有权限访问的会话消息列表 | REQ-MESSAGE-003、REQ-MESSAGE-006 |
| `/conversations/{conversationId}/messages` | POST | 需要 | 在当前用户有权限访问的一对一会话中发送文本、图片、表情、语音、视频、文件或压缩文件消息，支持携带引用消息 ID | REQ-MESSAGE-004、REQ-MESSAGE-005、REQ-MESSAGE-006、REQ-MESSAGE-007、REQ-MESSAGE-010、REQ-VOICE-004 |
| WebSocket `/realtime` | CONNECT | 需要 | 建立用户级实时通讯连接，执行登录态鉴权、连接恢复和用户通道绑定 | REQ-REALTIME-001、REQ-REALTIME-002、REQ-REALTIME-006 |
| WebSocket `message:send` | EVENT | 需要 | 发送并持久化单聊文本、表情、引用或转发消息，返回服务端确认并向在线参与者推送 | REQ-REALTIME-003、REQ-REALTIME-005 |
| WebSocket `group-message:send` | EVENT | 需要 | 发送并持久化群文本消息，向全部在线有效成员推送 | REQ-REALTIME-004、REQ-REALTIME-005 |
| WebSocket `message:new` | EVENT | 需要 | 向在线客户端推送新单聊或群聊消息，并触发会话摘要更新 | REQ-REALTIME-003、REQ-REALTIME-004、REQ-REALTIME-008 |
| `/message-attachments` | POST | 需要 | 上传图片、视频、文件或压缩文件附件，返回可用于发送消息的附件引用 | REQ-MESSAGE-007、REQ-MESSAGE-008、REQ-MESSAGE-009 |
| `/voice-attachments` | POST | 需要 | 上传或保存录制完成的语音附件，返回可用于发送语音消息的附件引用和时长信息 | REQ-VOICE-002、REQ-VOICE-004、REQ-VOICE-007 |
| `/messages/{messageId}/forward` | POST | 需要 | 将当前用户有权访问的消息转发给指定好友会话 | REQ-MESSAGE-006、REQ-MESSAGE-010 |
| `/messages/{messageId}/recall` | POST | 需要 | 撤回当前用户自己发送且仍在撤回窗口内的单聊或群聊消息，成功后原内容不再展示 | REQ-RECALL-002、REQ-RECALL-003、REQ-RECALL-006、REQ-RECALL-007 |
| `/messages/{messageId}/visibility` | PATCH | 需要 | 删除或恢复当前用户视角下的单条消息可见性，不删除其他用户可见的消息记录 | REQ-RECALL-004、REQ-RECALL-005、REQ-RECALL-006、REQ-RECALL-007 |
| `/groups` | POST | 需要 | 当前用户选择至少 2 位好友创建群聊，并自动成为群主 | REQ-GROUP-001、REQ-GROUP-002、REQ-GROUP-011 |
| `/groups` | GET | 需要 | 获取当前用户参与的群聊列表，用于主页面消息列表和群聊入口 | REQ-GROUP-003、REQ-GROUP-011 |
| `/groups/{groupId}` | GET | 需要 | 获取群资料和当前用户在群内的成员状态 | REQ-GROUP-003、REQ-GROUP-011 |
| `/groups/{groupId}` | DELETE | 需要 | 群主解散群聊 | REQ-GROUP-010、REQ-GROUP-011 |
| `/groups/{groupId}/members` | GET | 需要 | 获取群成员列表 | REQ-GROUP-004、REQ-GROUP-011 |
| `/groups/{groupId}/members` | POST | 需要 | 群主邀请好友入群 | REQ-GROUP-005、REQ-GROUP-011 |
| `/groups/{groupId}/members/{memberUserId}` | DELETE | 需要 | 群主移除普通群成员 | REQ-GROUP-006、REQ-GROUP-011 |
| `/groups/{groupId}/leave` | POST | 需要 | 普通群成员主动退出群聊 | REQ-GROUP-009、REQ-GROUP-011 |
| `/groups/{groupId}/messages` | GET | 需要 | 分页获取当前用户有权限查看的群消息 | REQ-GROUP-008、REQ-GROUP-011 |
| `/groups/{groupId}/messages` | POST | 需要 | 群成员发送文本、图片、表情、语音、视频、文件或压缩文件群消息 | REQ-GROUP-007、REQ-GROUP-011、REQ-VOICE-004 |
| `/groups/{groupId}/announcements` | GET | 需要 | 获取当前用户有权查看的群公告列表和最新公告 | REQ-ANNOUNCE-002、REQ-ANNOUNCE-003、REQ-ANNOUNCE-006 |
| `/groups/{groupId}/announcements` | POST | 需要 | 群主发布群公告 | REQ-ANNOUNCE-004、REQ-ANNOUNCE-006、REQ-ANNOUNCE-007 |
| `/groups/{groupId}/announcements/{announcementId}` | GET | 需要 | 获取当前用户有权查看的群公告详情 | REQ-ANNOUNCE-002、REQ-ANNOUNCE-003、REQ-ANNOUNCE-006 |
| `/groups/{groupId}/announcements/{announcementId}` | PATCH | 需要 | 群主编辑群公告 | REQ-ANNOUNCE-005、REQ-ANNOUNCE-006、REQ-ANNOUNCE-007 |
| `/groups/{groupId}/announcements/{announcementId}` | DELETE | 需要 | 群主删除群公告 | REQ-ANNOUNCE-005、REQ-ANNOUNCE-006、REQ-ANNOUNCE-007 |
| `/groups/{groupId}/files` | GET | 需要 | 获取当前用户有权查看的群文件列表 | REQ-GFILE-002、REQ-GFILE-006、REQ-GFILE-007 |
| `/groups/{groupId}/files` | POST | 需要 | 群成员上传或登记群文件 | REQ-GFILE-003、REQ-GFILE-006、REQ-GFILE-007 |
| `/groups/{groupId}/files/{fileId}` | GET | 需要 | 获取群文件详情或下载信息 | REQ-GFILE-004、REQ-GFILE-006 |
| `/groups/{groupId}/files/{fileId}` | DELETE | 需要 | 上传者或群主删除群文件 | REQ-GFILE-005、REQ-GFILE-006、REQ-GFILE-007 |
| `/conversations/{conversationId}/shared-documents` | POST | 需要 | 上传者使用已安全校验的 XLSX 创建共享文档、逐人授权并发送消息卡片 | REQ-SDOC-001、REQ-SDOC-002、REQ-SDOC-003 |
| `/shared-documents/{documentId}` | GET | 需要 | 获取当前用户有权查看的共享文档卡片和权限信息 | REQ-SDOC-003、REQ-SDOC-004、REQ-SDOC-007 |
| `/shared-documents/{documentId}/editor-config` | POST | 需要 | 校验会话成员和文档权限后生成短时有效的内嵌编辑配置 | REQ-SDOC-004、REQ-SDOC-005、REQ-SDOC-010 |
| `/shared-documents/{documentId}/permissions` | PUT | 需要 | owner 批量调整 viewer/editor 或撤销权限 | REQ-SDOC-002、REQ-SDOC-007、REQ-SDOC-008 |
| `/shared-documents/{documentId}` | DELETE | 需要 | owner 逻辑删除共享文档、撤销权限并停止在线会话 | REQ-SDOC-009、REQ-SDOC-010 |
| `/internal/onlyoffice/callback/{documentId}` | POST | 服务 JWT | 接收在线 Office 保存状态并幂等持久化后台版本 | REQ-SDOC-006、REQ-SDOC-010 |
| `/conversations` | GET | 需要 | 获取当前用户最近会话列表，聚合单聊和群聊的最后消息、未读数、置顶、免打扰和会话可见状态 | REQ-CONVERSATION-001、REQ-CONVERSATION-002、REQ-CONVERSATION-003、REQ-CONVERSATION-008 |
| `/conversations/{conversationId}/read` | POST | 需要 | 将当前用户有权访问的会话标记为已读，并更新未读数和最后已读消息 | REQ-CONVERSATION-004、REQ-CONVERSATION-008 |
| `/conversations/{conversationId}/visibility` | PATCH | 需要 | 删除或恢复当前用户视角下的会话列表项，不删除实际消息记录 | REQ-CONVERSATION-005、REQ-CONVERSATION-008 |
| `/conversations/{conversationId}/settings` | PATCH | 需要 | 设置当前用户对会话的置顶、免打扰等私有会话偏好 | REQ-CONVERSATION-006、REQ-CONVERSATION-008 |
| `/notifications/preferences` | GET/PATCH | 需要 | 获取或修改当前用户消息通知偏好，如桌面通知、声音提醒、摘要展示策略 | REQ-CONVERSATION-007、REQ-CONVERSATION-008 |
| `/conversation-groups` | GET | 需要 | 获取当前用户会话分组列表和每组会话数量 | REQ-CONVGROUP-002、REQ-CONVGROUP-006、REQ-CONVGROUP-007 |
| `/conversation-groups` | POST | 需要 | 创建当前用户自定义会话分组 | REQ-CONVGROUP-003、REQ-CONVGROUP-007 |
| `/conversation-groups/{groupId}` | PATCH | 需要 | 重命名或调整当前用户自定义会话分组 | REQ-CONVGROUP-004、REQ-CONVGROUP-007 |
| `/conversation-groups/{groupId}` | DELETE | 需要 | 删除当前用户自定义会话分组，组内会话回到未分组 | REQ-CONVGROUP-004、REQ-CONVGROUP-007 |
| `/conversations/{conversationId}/group` | PATCH | 需要 | 将当前用户有权查看的会话移动到指定分组或未分组 | REQ-CONVGROUP-005、REQ-CONVGROUP-007 |
| `/messages/search` | GET | 需要 | 按关键词、会话范围、消息类型、发送人和时间范围搜索当前用户有权访问的单聊和群聊历史消息 | REQ-SEARCH-002、REQ-SEARCH-003、REQ-SEARCH-004、REQ-SEARCH-006、REQ-SEARCH-007 |
| `/conversations/{conversationId}/messages?aroundMessageId=` | GET | 需要 | 围绕指定消息加载会话上下文，用于搜索结果跳转定位 | REQ-SEARCH-005、REQ-SEARCH-006 |
| `/messages/search-history` | GET | 需要 | 获取当前用户最近搜索历史列表 | REQ-SHISTORY-003、REQ-SHISTORY-007 |
| `/messages/search-history` | POST | 需要 | 保存或更新当前用户一条搜索历史 | REQ-SHISTORY-002、REQ-SHISTORY-007 |
| `/messages/search-history/{historyId}` | DELETE | 需要 | 删除当前用户指定搜索历史 | REQ-SHISTORY-005、REQ-SHISTORY-007 |
| `/messages/search-history` | DELETE | 需要 | 清空当前用户全部搜索历史 | REQ-SHISTORY-006、REQ-SHISTORY-007 |
| `/messages/search/export` | POST | 需要 | 按当前搜索条件导出当前用户有权查看的搜索结果摘要 | REQ-SEXPORT-002、REQ-SEXPORT-005、REQ-SEXPORT-006、REQ-SEXPORT-007 |
| `/messages/read` | POST | 需要 | 批量上报当前用户对可见消息的已读状态 | REQ-READ-001、REQ-READ-005、REQ-READ-006、REQ-READ-007 |
| `/messages/{messageId}/read-summary` | GET | 需要 | 获取当前用户发送消息的单聊已读状态或群聊已读统计 | REQ-READ-002、REQ-READ-003、REQ-READ-006 |
| `/messages/{messageId}/read-members` | GET | 需要 | 获取当前用户发送群消息的已读成员和未读成员明细 | REQ-READ-004、REQ-READ-006 |

---

## 7. 全局数据实体

### 7.1 User

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 用户唯一标识 | 主键 |
| username | string | 用户账号名 | 唯一，可用于添加好友搜索 |
| email | string | 邮箱 | 可选，唯一 |
| passwordHash | string | 密码哈希 | 必填，不可返回给前端 |
| nickname | string | 昵称 | 可选 |
| address | string | 地址 / 所在地 | 可选，可在添加好友搜索结果中展示 |
| avatarUrl | string | 头像地址 | 可选 |
| isActive | boolean | 用户是否启用 | 默认 true |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

### 7.2 AuthSession

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 会话唯一标识 | 主键 |
| userId | string | 用户 ID | 外键 |
| tokenHash | string | token 哈希或会话标识 | 必填 |
| expiresAt | datetime | 过期时间 | 必填 |
| revokedAt | datetime | 注销时间 | 可选 |
| createdAt | datetime | 创建时间 | 必填 |

### 7.3 FriendRequest

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 好友申请唯一标识 | 主键 |
| requesterId | string | 申请方用户 ID | 外键，关联 User |
| receiverId | string | 被申请方用户 ID | 外键，关联 User |
| status | enum | `pending` / `accepted` / `rejected` / `cancelled` / `expired` | 必填，默认 `pending` |
| message | string | 申请备注 | 可选，本期不强制填写 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |
| handledAt | datetime | 处理时间 | 可选 |

### 7.4 Friendship

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 好友关系唯一标识 | 主键 |
| userId | string | 用户 ID | 外键，关联 User |
| friendId | string | 好友用户 ID | 外键，关联 User |
| status | enum | `active` / `deleted` | 必填，默认 `active` |
| createdAt | datetime | 建立好友关系时间 | 必填 |
| deletedAt | datetime | 删除好友关系时间 | 可选 |

约束：好友关系为双向业务关系。实现可使用双记录或规范化 pair 记录，但 API 必须能判断两名用户是否已是好友。

### 7.4.1 ContactView（派生视图）

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| contactUserId | string | 联系人用户 ID | 必须是当前用户的好友 |
| friendshipId | string | 好友关系 ID | 关联 Friendship |
| username | string | 联系人账号 | 可用于通讯录搜索 |
| nickname | string | 联系人昵称 | 可为空 |
| remarkName | string | 当前用户设置的备注名 | 可为空，优先于 nickname 展示 |
| avatarUrl | string | 联系人头像 | 可为空 |
| address | string | 地区或地址 | 可为空 |
| tagIds | string[] | 当前用户给该联系人设置的标签 ID | 可为空 |
| friendSince | datetime | 建立好友关系时间 | 必填 |
| isActive | boolean | 联系人账号是否可用 | 禁用用户不可发起新消息 |
| relationStatus | enum | `friend` / `blocked` / `deleted` / `disabled` | 用于通讯录和消息入口状态展示 |

说明：`ContactView` 为通讯录展示视图，可由 User 与 Friendship 派生，不要求作为独立持久化实体。

### 7.4.2 FriendRelationSetting

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 好友关系设置唯一标识 | 主键 |
| ownerUserId | string | 设置所属用户 ID | 外键，关联 User |
| targetUserId | string | 被设置的目标用户 ID | 外键，关联 User |
| remarkName | string | 备注名 | 可为空，trim 后 0-32 字符 |
| tagIds | string[] | 当前用户给该好友设置的标签 ID | 可为空，必须归属 ownerUserId |
| isBlocked | boolean | 当前用户是否拉黑目标用户 | 默认 false |
| blockedAt | datetime | 拉黑时间 | 可选 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：该设置仅对 `ownerUserId` 可见。删除好友不强制删除设置记录，便于重新添加好友后保留或审计历史状态；具体保留策略由实现层按隐私要求处理。

### 7.4.3 FriendTag

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 标签唯一标识 | 主键 |
| ownerUserId | string | 标签所属用户 ID | 外键，关联 User |
| name | string | 标签名称 | 1-20 字符，同一用户下唯一 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：好友标签仅对创建者可见，本期只支持一级标签，不支持多级分组。

### 7.5 Group

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 群聊唯一标识 | 主键 |
| name | string | 群名称 | 1-40 字符，可由系统生成默认名称 |
| ownerUserId | string | 群主用户 ID | 外键，关联 User |
| conversationId | string | 群聊对应会话 ID | 外键，关联 Conversation，type 必须为 `group` |
| status | enum | `active` / `dissolved` | 必填，默认 `active` |
| createdAt | datetime | 创建时间 | 必填 |
| dissolvedAt | datetime | 解散时间 | 可选 |

约束：群聊创建者自动成为群主。群聊解散后不得继续发送新消息。

### 7.6 GroupMember

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 群成员记录唯一标识 | 主键 |
| groupId | string | 群聊 ID | 外键，关联 Group |
| userId | string | 成员用户 ID | 外键，关联 User |
| role | enum | `owner` / `member` | 必填，本期仅支持群主和普通成员 |
| status | enum | `active` / `left` / `removed` | 必填，默认 `active` |
| joinedAt | datetime | 入群时间 | 必填 |
| leftAt | datetime | 退出或被移除时间 | 可选 |

约束：同一群内同一用户只能存在一条有效成员记录。只有 `active` 成员可查看新消息并发送群消息。

### 7.7 Conversation

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 会话唯一标识 | 主键 |
| type | enum | `direct` / `group` | 本期支持单聊和群聊 |
| participantUserIds | string[] | 会话参与用户 ID 列表 | `direct` 会话必须且只能包含 2 名互为好友的用户；`group` 会话参与者由 GroupMember 决定 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：同一对好友只能存在一个有效 `direct` 会话。每个有效群聊只能绑定一个 `group` 会话。

### 7.8 Message

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 消息唯一标识 | 主键 |
| conversationId | string | 所属会话 ID | 外键，关联 Conversation |
| senderId | string | 发送方用户 ID | 外键，关联 User，必须是 direct 会话参与者或 active 群成员 |
| contentType | enum | `text` / `image` / `emoji` / `voice` / `video` / `file` / `archive` | 必填，本期支持文本、图片、表情、语音、视频、普通文件和压缩文件 |
| content | string | 文本内容、表情编码或附件说明 | 文本消息必填且 trim 后长度 1-1000 个字符；非文本消息可为空或保存说明文案 |
| attachmentId | string | 附件 ID | 图片、语音、视频、文件、压缩文件消息必填，关联 MessageAttachment |
| quoteMessageId | string | 被引用消息 ID | 可选；引用消息时必填，必须属于当前用户可访问的会话 |
| forwardSourceMessageId | string | 转发来源消息 ID | 可选；转发消息时记录来源，便于审计和展示 |
| status | enum | `sent` / `failed` / `recalled` / `deleted` | 本期用户侧支持 `recalled`；`deleted` 仅用于服务端合规删除或历史兼容，不作为普通用户物理删除 |
| recalledAt | datetime | 消息撤回时间 | 可选；撤回成功后必填 |
| recalledBy | string | 撤回操作者用户 ID | 可选；本期必须等于消息发送者 ID |
| createdAt | datetime | 发送时间 | 必填 |

### 7.9 MessageAttachment

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 附件唯一标识 | 主键 |
| uploaderId | string | 上传用户 ID | 外键，关联 User |
| attachmentType | enum | `image` / `audio` / `video` / `file` / `archive` | 必填，不包含文本和表情；语音消息使用 `audio` |
| fileName | string | 原始文件名 | 必填 |
| mimeType | string | 文件 MIME 类型 | 必填，必须在允许列表内 |
| fileSize | number | 文件大小，单位 byte | 必填，必须满足各类型大小限制 |
| storageUrl | string | 文件存储访问地址或对象 key | 必填，不直接暴露内部存储密钥 |
| thumbnailUrl | string | 图片或视频缩略图地址 | 可选 |
| durationMs | number | 音频或视频时长，单位毫秒 | 语音和视频消息必填 |
| waveform | number[] | 语音波形摘要 | 可选，用于前端展示播放进度 |
| scanStatus | enum | `pending` / `safe` / `blocked` | 必填，默认 `pending`；被拦截附件不得发送 |
| createdAt | datetime | 上传时间 | 必填 |

### 7.10 ConversationUserState

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 会话用户状态唯一标识 | 主键 |
| conversationId | string | 会话 ID | 外键，关联 Conversation |
| userId | string | 用户 ID | 外键，关联 User |
| lastReadMessageId | string | 当前用户最后已读消息 ID | 可选，必须属于该会话 |
| unreadCount | number | 当前用户在该会话中的未读消息数量 | 默认 0，不小于 0 |
| isPinned | boolean | 当前用户是否置顶该会话 | 默认 false，仅自己可见 |
| groupId | string | 当前用户为该会话设置的会话分组 ID | 可选；为空表示未分组，必须归属当前 userId |
| mutedUntil | datetime | 免打扰截止时间 | 可选；为空表示未开启免打扰，特殊远期值可表示长期免打扰 |
| hiddenAt | datetime | 当前用户从会话列表删除该会话的时间 | 可选；仅隐藏列表项，不删除消息 |
| lastNotifiedMessageId | string | 最近一次已触达通知的消息 ID | 可选，用于避免重复通知 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：`ConversationUserState` 是用户视角下的会话状态。同一 `conversationId + userId` 只能有一条有效记录，置顶、分组、免打扰、隐藏和未读数均不得影响其他用户。

### 7.10.1 ConversationGroup

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 会话分组唯一标识 | 主键 |
| userId | string | 分组所属用户 ID | 外键，关联 User |
| name | string | 分组名称 | trim 后 1-20 字符，同一用户下唯一 |
| sortOrder | number | 分组排序 | 可选，默认按创建时间排序 |
| isSystem | boolean | 是否系统分组 | 默认 false；未分组等系统视图不可删除 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：会话分组仅对创建者可见；删除自定义分组时，该分组下会话回到未分组，不删除会话和消息。

### 7.11 NotificationPreference

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 通知偏好唯一标识 | 主键 |
| userId | string | 用户 ID | 外键，关联 User，唯一 |
| desktopEnabled | boolean | 是否允许桌面通知 | 默认 true |
| soundEnabled | boolean | 是否开启声音提醒 | 默认 true |
| showMessagePreview | boolean | 通知中是否展示消息摘要 | 默认 true；关闭后仅展示“收到新消息” |
| quietHoursStart | string | 免打扰开始时间 | 可选，格式 `HH:mm` |
| quietHoursEnd | string | 免打扰结束时间 | 可选，格式 `HH:mm` |
| updatedAt | datetime | 更新时间 | 必填 |

### 7.12 SearchQuery（派生请求对象）

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| keyword | string | 搜索关键词 | trim 后 1-50 字符 |
| conversationId | string | 限定会话 ID | 可选；必须为当前用户有权访问的会话 |
| conversationType | enum | `all` / `direct` / `group` | 默认 `all` |
| contentTypes | string[] | 消息类型筛选 | 可选；仅允许 `text` / `image` / `emoji` / `voice` / `video` / `file` / `archive` |
| senderId | string | 发送人筛选 | 可选；必须为当前用户可见用户 |
| startAt | datetime | 开始时间 | 可选 |
| endAt | datetime | 结束时间 | 可选；不得早于 `startAt` |
| page | number | 页码 | 默认 1 |
| pageSize | number | 每页数量 | 默认 20，最大 50 |

说明：`SearchQuery` 为搜索请求结构，不要求作为持久化实体。

### 7.12.1 SearchHistory

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 搜索历史唯一标识 | 主键 |
| userId | string | 历史归属用户 ID | 外键，关联 User |
| keyword | string | 搜索关键词 | trim 后 1-50 字符，不能为空 |
| filters | object | 搜索筛选条件快照 | 可选，结构与 SearchQuery 筛选字段一致 |
| filterSummary | string | 筛选条件展示摘要 | 可选 |
| searchedAt | datetime | 最近搜索时间 | 必填，用于倒序展示 |
| createdAt | datetime | 首次创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：搜索历史仅当前用户可见；相同用户、关键词和筛选条件去重保存，默认保留最近 20 条和 90 天。

### 7.12.2 SearchExportRequest（派生请求对象）

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| query | SearchQuery | 导出使用的搜索条件快照 | 必填，必须按当前用户权限过滤 |
| format | enum | 导出格式 | `csv` / `xlsx`，默认 `csv` |
| fields | string[] | 导出字段列表 | 至少 1 项，仅允许白名单字段 |
| maxRows | number | 最大导出行数 | 默认 1000，超过上限需提示缩小范围 |

说明：`SearchExportRequest` 为导出请求结构，不要求作为持久化实体。

### 7.12.3 SearchExportResult（派生返回对象）

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| exportId | string | 导出标识 | 可选，待 SDD 确定 |
| fileName | string | 导出文件名 | 必填，不包含 token、密码或内部敏感 ID |
| fileUrl | string | 临时下载地址 | 可选，必须鉴权或短期有效 |
| rowCount | number | 实际导出条数 | 必填，不超过导出上限 |
| generatedAt | datetime | 导出生成时间 | 必填 |

说明：`SearchExportResult` 为导出结果返回对象；导出文件默认不长期服务端留存。

### 7.13 SearchResult（派生返回对象）

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| messageId | string | 命中的消息 ID | 必须为当前用户可访问消息 |
| conversationId | string | 所属会话 ID | 必须为当前用户可访问会话 |
| conversationType | enum | `direct` / `group` | 必填 |
| conversationName | string | 会话展示名称 | 单聊为对方展示名，群聊为群名称 |
| senderId | string | 发送人 ID | 必填 |
| senderName | string | 发送人展示名 | 必填 |
| contentType | enum | 消息类型 | 同 Message.contentType |
| snippet | string | 命中摘要 | 不直接暴露内部存储地址或敏感字段 |
| highlightedRanges | object[] | 命中高亮范围 | 可选 |
| sentAt | datetime | 消息发送时间 | 必填 |

说明：`SearchResult` 为搜索结果展示对象，可由 Message、Conversation、User、Group 派生。

### 7.14 MessageReadReceipt

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 已读回执唯一标识 | 主键 |
| messageId | string | 已读消息 ID | 外键，关联 Message |
| conversationId | string | 会话 ID | 外键，关联 Conversation，必须与 Message.conversationId 一致 |
| userId | string | 已读用户 ID | 外键，关联 User |
| readAt | datetime | 服务端确认已读时间 | 必填 |
| source | enum | `conversation_open` / `manual_mark_read` / `viewport` | 表示已读触发来源 |
| createdAt | datetime | 创建时间 | 必填 |

约束：同一 `messageId + userId` 只能存在一条有效回执；已读用户必须在消息可读时间点是会话参与者或 active 群成员；重复上报必须幂等返回成功。

### 7.15 MessageUserState

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 消息用户状态唯一标识 | 主键 |
| messageId | string | 消息 ID | 外键，关联 Message |
| conversationId | string | 会话 ID | 外键，关联 Conversation，必须与 Message.conversationId 一致 |
| userId | string | 用户 ID | 外键，关联 User |
| hiddenAt | datetime | 当前用户隐藏或删除自己视角消息的时间 | 可选；为空表示仍可见 |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：`MessageUserState` 只影响单个用户对单条消息的可见性，不改变其他用户的消息记录；同一 `messageId + userId` 只能存在一条有效记录；当前用户已隐藏的消息不得进入该用户的搜索结果、引用候选和会话上下文展示。

### 7.16 Organization

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 组织唯一标识 | 主键 |
| name | string | 组织名称 | 必填 |
| status | enum | `active` / `disabled` | 必填，默认 `active` |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

### 7.17 Department

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 部门唯一标识 | 主键 |
| organizationId | string | 所属组织 ID | 外键，关联 Organization |
| parentDepartmentId | string | 上级部门 ID | 可选；为空表示根部门 |
| name | string | 部门名称 | 必填 |
| sortOrder | number | 部门排序 | 可选 |
| status | enum | `active` / `disabled` | 必填，默认 `active` |
| createdAt | datetime | 创建时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |

### 7.18 OrganizationMember

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 组织成员唯一标识 | 主键 |
| organizationId | string | 所属组织 ID | 外键，关联 Organization |
| departmentId | string | 所属部门 ID | 外键，关联 Department |
| userId | string | 用户 ID | 外键，关联 User |
| displayName | string | 组织内展示姓名 | 必填 |
| title | string | 职位 | 可选 |
| workEmail | string | 工作邮箱 | 可选，是否展示由权限规则决定 |
| officeLocation | string | 办公地点 | 可选 |
| memberStatus | enum | `active` / `disabled` / `left` | 必填，默认 `active` |
| joinedAt | datetime | 加入组织时间 | 可选 |
| updatedAt | datetime | 更新时间 | 必填 |

约束：组织通讯录只能返回当前用户有权查看的 OrganizationMember 资料；手机号等敏感字段默认不进入本期展示范围，若后续需要展示必须补充隐私规则和验收标准。

### 7.19 GroupAnnouncement

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 群公告唯一标识 | 主键 |
| groupId | string | 所属群聊 ID | 外键，关联 Group |
| publisherId | string | 发布人用户 ID | 外键，关联 User；本期必须为群主 |
| title | string | 公告标题 | trim 后 1-40 字符 |
| content | string | 公告内容 | trim 后 1-2000 字符，本期纯文本 |
| status | enum | `published` / `deleted` | 必填，默认 `published` |
| publishedAt | datetime | 发布时间 | 必填 |
| updatedAt | datetime | 更新时间 | 必填 |
| deletedAt | datetime | 删除时间 | 可选 |

约束：只有 active 群成员可以查看 `published` 公告；本期只有群主可以发布、编辑和删除群公告；群解散后公告只读。

### 7.20 GroupFile

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 群文件唯一标识 | 主键 |
| groupId | string | 所属群聊 ID | 外键，关联 Group |
| uploaderId | string | 上传人用户 ID | 外键，关联 User；必须是上传时的 active 群成员 |
| attachmentId | string | 附件 ID | 外键，关联 MessageAttachment |
| fileName | string | 文件名 | 必填，默认取附件原始文件名 |
| fileSize | number | 文件大小，单位 byte | 必填 |
| fileType | enum | `image` / `video` / `file` / `archive` | 与 MessageAttachment.attachmentType 保持一致 |
| status | enum | `active` / `deleted` / `blocked` | 必填，默认 `active` |
| uploadedAt | datetime | 上传时间 | 必填 |
| deletedAt | datetime | 删除时间 | 可选 |

约束：只有 active 群成员可以查看、上传和下载群文件；上传者和群主可以删除群文件；文件必须通过附件安全规则后才可进入 `active` 状态。

### 7.21 SharedDocument

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 共享文档唯一标识 | 主键 |
| conversationId | string | 来源会话 | 外键，关联 Conversation |
| ownerId | string | 上传者/所有者 | 外键，关联 User |
| sourceAttachmentId | string | 初始安全附件 | 外键，关联 MessageAttachment |
| title | string | 文档标题 | 必填 |
| format | enum | `xlsx` / `docx` | 本期仅允许 `xlsx` |
| status | enum | `active` / `deleted` / `blocked` | 必填 |
| currentVersionId | string | 当前后台版本 | 外键，关联 SharedDocumentVersion |
| currentDocumentKey | string | 当前协同编辑会话 key | 同一有效会话一致，最终保存后更新 |
| createdAt / updatedAt / deletedAt | datetime | 生命周期时间 | deletedAt 可选 |

### 7.22 SharedDocumentPermission

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| documentId | string | 共享文档 ID | 与 userId 唯一 |
| userId | string | 被授权用户 ID | 必须是来源会话成员 |
| role | enum | `viewer` / `editor` | owner 权限由文档所有权派生 |
| grantedBy | string | 授权人 ID | 本期必须为 owner |
| grantedAt / revokedAt | datetime | 授权生命周期 | revokedAt 可选 |

### 7.23 SharedDocumentVersion

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| id | string | 后台版本 ID | 主键 |
| documentId | string | 共享文档 ID | 外键 |
| versionNo | number | 递增版本号 | documentId + versionNo 唯一 |
| objectKey | string | 私有对象存储键 | 不向普通客户端返回 |
| fileSize / sha256 | number / string | 文件完整性元数据 | 必填 |
| source | enum | `upload` / `final_save` / `force_save` | 标记版本来源 |
| createdAt | datetime | 创建时间 | 必填 |

约束：共享文档只允许 owner 管理权限；viewer/editor 还必须持续满足当前会话成员条件。后台版本不可由普通用户枚举或直接下载。

---

## 8. 全局权限规则

| 功能 | 未注册用户 | 已注册未登录用户 | 已登录用户 | 登录态过期用户 |
|---|---:|---:|---:|---:|
| 访问登录页 | 是 | 是 | 可重定向主应用 | 是 |
| 访问注册页 | 是 | 是 | 可重定向主应用 | 是 |
| 提交注册 | 是 | 是 | 否 | 是 |
| 提交登录 | 是 | 是 | 否 | 是 |
| 访问主应用 | 否 | 否 | 是 | 否 |
| 获取当前用户 | 否 | 否 | 是 | 否 |
| 查看个人信息 | 否 | 否 | 是 | 否 |
| 修改个人信息 | 否 | 否 | 是，仅可修改自己 | 否 |
| 退出登录 | 否 | 否 | 是 | 否 |
| 访问主页面 | 否 | 否 | 是 | 否 |
| 查看主页面导航与入口 | 否 | 否 | 是 | 否 |
| 搜索用户添加好友 | 否 | 否 | 是 | 否 |
| 发送好友申请 | 否 | 否 | 是 | 否 |
| 同意收到的好友申请 | 否 | 否 | 是，仅可处理发给自己的待处理申请 | 否 |
| 查看好友申请列表 | 否 | 否 | 是，仅可查看自己收到或发出的申请 | 否 |
| 拒绝收到的好友申请 | 否 | 否 | 是，仅可处理发给自己的待处理申请 | 否 |
| 取消发出的好友申请 | 否 | 否 | 是，仅可取消自己发出的待处理申请 | 否 |
| 查看通讯录 | 否 | 否 | 是，仅可查看自己的好友联系人 | 否 |
| 查看联系人详情 | 否 | 否 | 是，仅可查看与自己互为好友的联系人 | 否 |
| 从通讯录发起单聊 | 否 | 否 | 是，仅可向互为好友的联系人发起 | 否 |
| 查看企业组织通讯录 | 否 | 否 | 是，仅可查看自己所属且有权访问的组织通讯录 | 否 |
| 搜索组织员工 | 否 | 否 | 是，仅返回当前用户有权查看的组织员工 | 否 |
| 查看组织员工详情 | 否 | 否 | 是，仅展示允许公开的工作资料和可用操作 | 否 |
| 从组织员工发起沟通 | 否 | 否 | 是，默认同组织 active 员工可发起单聊；是否必须先加好友待确认 | 否 |
| 查看好友管理信息 | 否 | 否 | 是，仅可查看自己与目标用户的关系设置 | 否 |
| 修改好友备注和标签 | 否 | 否 | 是，仅可修改自己的好友关系设置 | 否 |
| 删除好友 | 否 | 否 | 是，仅可删除自己的好友关系，需二次确认 | 否 |
| 拉黑 / 解除拉黑 | 否 | 否 | 是，仅可维护自己的黑名单状态，需二次确认 | 否 |
| 进入好友单聊会话 | 否 | 否 | 是，仅可进入与自己互为好友用户的会话 | 否 |
| 发送好友消息 | 否 | 否 | 是，仅可向互为好友且同一会话参与者发送文本、图片、表情、语音、视频、文件、压缩文件消息 | 否 |
| 查看好友消息列表 | 否 | 否 | 是，仅可查看自己参与的会话 | 否 |
| 使用消息右键菜单 | 否 | 否 | 是，仅可对自己有权访问的消息复制、转发、引用；粘贴仅作用于当前可编辑输入框 | 否 |
| 撤回自己发送的消息 | 否 | 否 | 是，仅发送者可在撤回窗口内撤回自己发送的单聊或群聊消息 | 否 |
| 删除自己视角消息 | 否 | 否 | 是，仅影响当前用户自己的消息可见性，不删除其他用户消息记录 | 否 |
| 录制和发送语音消息 | 否 | 否 | 是，仅可在自己有发送权限的单聊或群聊中录制并发送语音 | 否 |
| 播放语音消息 | 否 | 否 | 是，仅可播放自己有权查看且未被撤回/隐藏的语音消息 | 否 |
| 创建群聊 | 否 | 否 | 是，仅可邀请自己的有效好友 | 否 |
| 查看群聊和群成员 | 否 | 否 | 是，仅 active 群成员可查看 | 否 |
| 邀请好友入群 | 否 | 否 | 是，本期仅群主可邀请自己的有效好友 | 否 |
| 移除群成员 | 否 | 否 | 是，本期仅群主可移除普通成员 | 否 |
| 发送群消息 | 否 | 否 | 是，仅 active 群成员可发送文本、图片、表情、语音、视频、文件和压缩文件消息 | 否 |
| 退出群聊 | 否 | 否 | 是，仅普通群成员可主动退出 | 否 |
| 解散群聊 | 否 | 否 | 是，仅群主可解散 | 否 |
| 查看群公告 | 否 | 否 | 是，仅 active 群成员可查看本群已发布公告 | 否 |
| 发布 / 编辑 / 删除群公告 | 否 | 否 | 是，本期仅群主可操作 | 否 |
| 查看 / 下载群文件 | 否 | 否 | 是，仅 active 群成员可查看和下载本群文件 | 否 |
| 上传群文件 | 否 | 否 | 是，仅 active 群成员可上传，且必须通过附件安全校验 | 否 |
| 删除群文件 | 否 | 否 | 是，仅上传者或群主可删除 | 否 |
| 创建共享表格 | 否 | 否 | 是，仅可在有发送权限的单聊或 active 群聊中创建 | 否 |
| 查看共享文档 | 否 | 否 | 是，需 viewer/editor/owner 权限且持续满足会话成员条件 | 否 |
| 编辑共享文档 | 否 | 否 | 是，仅 owner/editor 可编辑，viewer 只读 | 否 |
| 管理共享文档权限 | 否 | 否 | 是，仅 owner 可在当前会话成员范围内授权或撤权 | 否 |
| 删除共享文档 | 否 | 否 | 是，仅 owner 可删除并撤销全部非 owner 权限 | 否 |
| 查看会话列表 | 否 | 否 | 是，仅可查看自己参与且未隐藏的会话 | 否 |
| 标记会话已读 | 否 | 否 | 是，仅可标记自己有权访问的会话 | 否 |
| 删除会话列表项 | 否 | 否 | 是，仅影响自己的会话列表可见性，不删除消息 | 否 |
| 设置会话置顶 / 免打扰 | 否 | 否 | 是，仅可设置自己的会话偏好 | 否 |
| 查看会话分组 | 否 | 否 | 是，仅可查看自己的会话分组 | 否 |
| 创建 / 重命名 / 删除会话分组 | 否 | 否 | 是，仅可管理自己的自定义分组 | 否 |
| 移动会话到分组 | 否 | 否 | 是，仅可移动自己有权查看的会话到自己的分组 | 否 |
| 修改消息通知偏好 | 否 | 否 | 是，仅可修改自己的通知偏好 | 否 |
| 使用全局消息搜索 | 否 | 否 | 是，仅可搜索自己有权访问的单聊和群聊历史消息 | 否 |
| 跳转搜索结果 | 否 | 否 | 是，仅可跳转到自己有权查看的消息上下文 | 否 |
| 查看 / 复用搜索历史 | 否 | 否 | 是，仅可查看和复用当前用户自己的搜索历史 | 否 |
| 删除 / 清空搜索历史 | 否 | 否 | 是，仅可删除或清空当前用户自己的搜索历史，清空需二次确认 | 否 |
| 导出搜索结果 | 否 | 否 | 是，仅可导出当前用户有权查看的搜索结果摘要，导出内容不得包含不可见消息或内部敏感字段 | 否 |
| 写入消息已读回执 | 否 | 否 | 是，仅可为自己有权查看的消息写入自己的已读状态 | 否 |
| 查看单聊消息已读状态 | 否 | 否 | 是，仅消息发送者可查看自己发送单聊消息的对方已读状态 | 否 |
| 查看群聊消息已读统计 | 否 | 否 | 是，仅消息发送者可查看自己发送群消息的已读/未读统计 | 否 |
| 查看群聊已读成员明细 | 否 | 否 | 是，本期默认仅消息发送者可查看自己发送群消息的成员明细 | 否 |

---

## 9. 全局状态流转

| 状态域 | 状态 | 触发条件 | 后续状态 |
|---|---|---|---|
| 登录态 | 未登录 | 首次访问或退出登录 | 登录中 / 已登录 |
| 登录态 | 已登录 | 登录或注册成功 | 登录过期 / 已退出 |
| 登录态 | 登录过期 | token 无效或过期 | 未登录 |
| 主页面 | 初始化中 | 用户登录成功或刷新主页面 | 已加载 / 加载失败 / 登录过期 |
| 主页面 | 已加载 | 当前用户与入口数据加载成功 | 会话选中 / 空状态 / 操作中 |
| 主页面 | 会话选中 | 用户从会话列表或好友入口打开单聊 | 单聊会话已打开 |
| 个人信息 | 未编辑 | 用户注册后尚未补充昵称或地址 | 编辑中 / 已保存 |
| 个人信息 | 编辑中 | 用户进入个人信息编辑页面并修改字段 | 保存中 / 未编辑 |
| 个人信息 | 保存中 | 用户提交个人信息修改 | 已保存 / 保存失败 |
| 好友申请 | 无关系 | 搜索到可添加用户 | 申请发送中 / 已申请 |
| 好友申请 | pending | 发送申请成功 | accepted / rejected / cancelled / expired |
| 好友申请 | 待我处理 | 搜索到对方已向我发送的 pending 申请 | accepted / pending |
| 好友申请处理 | 未加载 | 用户进入好友申请处理页面 | 加载中 / 登录过期 |
| 好友申请处理 | 加载中 | 系统获取收到或发出的申请列表 | 已加载 / 空状态 / 加载失败 |
| 好友申请处理 | 处理中 | 用户同意、拒绝或取消申请 | 已处理 / 处理失败 / 申请已失效 |
| 通讯录 | 未加载 | 用户进入通讯录 | 加载中 / 登录过期 |
| 通讯录 | 加载中 | 系统获取好友联系人列表 | 已加载 / 空状态 / 加载失败 |
| 通讯录 | 已加载 | 通讯录数据加载成功 | 联系人选中 / 搜索中 / 刷新中 |
| 通讯录 | 联系人选中 | 用户点击某个联系人 | 详情加载中 / 详情已加载 / 关系失效 |
| 通讯录 | 发起单聊中 | 用户在联系人详情点击发消息 | 单聊会话已打开 / 发起失败 |
| 企业组织通讯录 | 未加载 | 用户进入组织通讯录 | 加载中 / 无组织 / 登录过期 |
| 企业组织通讯录 | 加载中 | 系统获取组织结构和默认部门 | 已加载 / 加载失败 / 无权限 |
| 企业组织通讯录 | 部门选中 | 用户点击部门 | 成员加载中 / 空部门 / 成员已加载 / 加载失败 |
| 企业组织通讯录 | 搜索中 | 用户提交员工搜索关键词 | 搜索结果 / 无结果 / 搜索失败 |
| 企业组织通讯录 | 员工选中 | 用户点击员工 | 详情加载中 / 详情已加载 / 无权限 |
| 企业组织通讯录 | 发起沟通中 | 用户点击发消息或加好友 | 会话已打开 / 添加好友流程 / 操作失败 |
| 好友管理 | 未加载 | 用户进入好友管理页面 | 加载中 / 登录过期 |
| 好友管理 | 已加载 | 关系状态、备注、标签加载成功 | 备注编辑中 / 标签编辑中 / 删除确认中 / 拉黑确认中 |
| 好友管理 | 备注保存中 | 用户保存备注名 | 已保存 / 保存失败 |
| 好友管理 | 删除确认中 | 用户点击删除好友 | 已删除 / 已取消 / 删除失败 |
| 好友管理 | 拉黑确认中 | 用户点击拉黑或解除拉黑 | 已拉黑 / 已解除 / 操作失败 |
| 好友关系 | 已是好友 | 申请被接受或关系已存在 | 已是好友 |
| 好友关系 | 已删除 | 用户删除好友或关系被对端删除 | 可重新申请 / 历史消息只读 |
| 好友关系 | 已拉黑 | 当前用户拉黑目标用户 | 可解除拉黑 / 新消息被拦截 |
| 单聊会话 | 未创建 | 用户从好友关系进入单聊 | 已创建 |
| 群聊 | 创建中 | 用户选择好友并提交创建群聊 | 已创建 / 创建失败 |
| 群聊 | 已创建 | 群聊创建成功 | 群会话已打开 / 成员管理中 / 已解散 |
| 群成员 | active | 用户被加入群聊 | left / removed |
| 群成员 | left | 用户主动退出群聊 | 不可发送新消息 |
| 群成员 | removed | 用户被群主移除 | 不可发送新消息 |
| 群聊 | 已解散 | 群主解散群聊 | 历史消息只读 / 不可发送 |
| 群消息 | 编辑中 | active 群成员在群输入区输入内容 | 发送中 / 已清空 |
| 群消息 | 发送中 | active 群成员提交群消息 | 已发送 / 发送失败 |
| 群公告 | 未发布 | 群主进入公告编辑入口 | 编辑中 / 已取消 |
| 群公告 | 编辑中 | 群主填写标题和内容 | 发布中 / 已取消 |
| 群公告 | 发布中 | 群主提交公告 | 已发布 / 发布失败 |
| 群公告 | 已发布 | 公告发布成功 | 编辑中 / 删除确认中 |
| 群公告 | 已删除 | 群主删除公告 | 普通成员不可见 |
| 群文件 | 待上传 | 群成员选择文件 | 上传中 / 校验失败 |
| 群文件 | 上传中 | 文件上传并执行安全校验 | 已上传 / 上传失败 / 安全拦截 |
| 群文件 | 已上传 | 文件进入群文件列表 | 下载中 / 删除确认中 |
| 群文件 | 已删除 | 上传者或群主删除文件 | 普通成员不可见 |
| 共享文档 | 待上传 | 用户选择 XLSX | 上传中 / 校验失败 |
| 共享文档 | 扫描中 | 文件上传完成 | 可共享 / 已拦截 |
| 共享文档 | active | owner 完成授权并发送消息 | editing / viewing / deleted / blocked |
| 共享文档 | editing | owner/editor 打开内嵌页面 | saving / disconnected |
| 共享文档 | viewing | viewer 打开内嵌页面 | closed / forbidden |
| 共享文档 | saving | 在线 Office 服务组装文件并回调 | saved / save_failed |
| 共享文档 | deleted | owner 删除或撤回共享消息 | 非 owner 权限撤销 / 在线会话停止 |
| 消息 | 编辑中 | 用户在消息输入框输入文本 | 发送中 / 已清空 |
| 消息 | 发送中 | 用户提交文本消息 | 已发送 / 发送失败 |
| 消息 | 已发送 | 服务端保存成功并返回消息记录 | 已发送 |
| 消息撤回 | 撤回确认中 | 发送方在撤回窗口内点击撤回 | 撤回中 / 已取消 |
| 消息撤回 | 撤回中 | 用户确认撤回且服务端校验通过 | 已撤回 / 撤回失败 |
| 消息撤回 | 已撤回 | 撤回成功并替换为占位消息 | 已撤回 |
| 消息删除 | 删除确认中 | 用户点击删除自己视角下的消息 | 删除中 / 已取消 |
| 消息删除 | 删除中 | 用户确认删除且服务端校验通过 | 已隐藏 / 删除失败 |
| 消息删除 | 已隐藏 | 当前用户视角不再展示该消息 | 已隐藏 |
| 语音消息 | 未录制 | 用户进入可发送消息的会话输入区 | 录制中 / 不可录制 |
| 语音消息 | 录制中 | 用户开始录制语音 | 待发送 / 已取消 / 录制失败 / 超时停止 |
| 语音消息 | 待发送 | 录制完成且时长合法 | 试听中 / 发送中 / 已删除草稿 / 重新录制 |
| 语音消息 | 播放中 | 用户播放语音消息 | 已暂停 / 已播放完成 / 播放失败 |
| 消息操作菜单 | 未打开 | 用户在消息气泡或输入框区域点击鼠标右键 | 已打开 |
| 消息操作菜单 | 已打开 | 用户点击复制 / 粘贴 / 转发 / 引用 / 外部区域 | 已复制 / 已粘贴 / 转发中 / 引用编辑中 / 已关闭 |
| 引用消息 | 引用编辑中 | 用户选择引用某条消息 | 发送中 / 已取消 |
| 附件 | 待上传 | 用户选择图片、视频、文件或压缩文件 | 上传中 / 校验失败 |
| 附件 | 上传中 | 用户确认发送附件消息 | 上传成功 / 上传失败 |
| 附件 | 上传成功 | 服务端返回 attachmentId | 消息发送中 |
| 会话列表 | 未加载 | 用户进入主页面或刷新会话区域 | 加载中 / 登录过期 |
| 会话列表 | 加载中 | 系统获取最近会话列表 | 已加载 / 空状态 / 加载失败 |
| 会话列表 | 已加载 | 会话列表获取成功 | 会话选中 / 置顶变更中 / 已读变更中 / 删除确认中 / 刷新中 |
| 会话分组 | 未加载 | 用户进入主页面或打开分组管理 | 加载中 / 登录过期 |
| 会话分组 | 已加载 | 分组列表获取成功 | 分组筛选中 / 新建中 / 重命名中 / 删除确认中 / 移动会话中 |
| 会话分组 | 新建中 | 用户提交新分组名称 | 已创建 / 创建失败 / 名称冲突 |
| 会话分组 | 删除确认中 | 用户删除自定义分组 | 已删除 / 已取消 / 删除失败 |
| 会话归属 | 移动中 | 用户将会话移动到目标分组 | 已移动 / 移动失败 / 无权限 |
| 会话未读 | 有未读 | 收到当前用户有权查看的新消息 | 已读 / 免打扰未提示 |
| 会话未读 | 已读 | 用户打开会话或手动标记已读 | 有未读 |
| 消息通知 | 待触达 | 收到非自己发送的新消息且未被免打扰拦截 | 已触达 / 已抑制 / 触达失败 |
| 消息通知 | 已抑制 | 会话免打扰、全局静默时段或浏览器/系统权限禁用 | 待触达 / 已关闭 |
| 全局消息搜索 | 未搜索 | 用户打开搜索入口 | 输入中 / 已关闭 |
| 全局消息搜索 | 输入中 | 用户输入关键词 | 搜索中 / 未搜索 |
| 全局消息搜索 | 搜索中 | 用户提交关键词或筛选条件 | 已加载 / 无结果 / 搜索失败 / 登录过期 |
| 全局消息搜索 | 已加载 | 搜索成功且存在结果 | 筛选中 / 跳转中 / 搜索中 |
| 全局消息搜索 | 跳转中 | 用户点击搜索结果 | 会话已打开 / 跳转失败 / 无权限 |
| 搜索历史 | 未加载 | 用户打开搜索入口或搜索页历史区域 | 加载中 / 登录过期 |
| 搜索历史 | 加载中 | 系统获取当前用户最近搜索历史 | 已加载 / 空状态 / 加载失败 |
| 搜索历史 | 已加载 | 搜索历史获取成功 | 复用搜索中 / 删除确认中 / 清空确认中 / 刷新中 |
| 搜索历史 | 删除确认中 | 用户删除单条搜索历史 | 已删除 / 已取消 / 删除失败 |
| 搜索历史 | 清空确认中 | 用户清空全部搜索历史 | 已清空 / 已取消 / 清空失败 |
| 搜索结果导出 | 未配置 | 用户在搜索结果页点击导出 | 配置中 / 不可导出 |
| 搜索结果导出 | 配置中 | 用户选择格式和字段 | 导出中 / 已取消 |
| 搜索结果导出 | 导出中 | 用户确认导出 | 导出成功 / 导出失败 / 登录过期 / 结果过多 |
| 搜索结果导出 | 导出成功 | 文件生成成功 | 已下载 / 已关闭 |
| 消息回执 | 未读 | 消息发送成功但接收方未阅读 | 上报中 / 已读 |
| 消息回执 | 上报中 | 客户端检测到用户已阅读消息 | 已读 / 上报失败 |
| 消息回执 | 已读 | 服务端保存回执 | 已读 |
| 群聊已读统计 | 加载中 | 发送方查看群消息回执 | 已加载 / 加载失败 / 无权限 |

---

## 10. 全局非功能需求

### 10.1 安全

1. 密码不得明文存储，必须使用安全哈希。
2. 登录、注册、当前用户、好友搜索接口不得返回 `passwordHash`。
3. token 或 session 信息不得写入日志或显示在页面中。
4. 好友搜索只能返回建立好友申请所需的最小公开个人信息，包括账号、昵称、地址/所在地、头像，不得返回邮箱、手机号、`passwordHash`、token 或内部权限字段。
5. 访问受保护 API 必须做服务端鉴权，不能只依赖前端路由守卫。
6. 通讯录接口只能返回当前用户的好友联系人，不得通过联系人详情接口枚举非好友用户资料。
7. 组织通讯录接口只能返回当前用户所属组织内且有权查看的部门和员工资料；默认不得返回手机号、内部权限字段或不可见组织成员。
8. 好友管理接口只能修改当前用户自己的关系设置；备注、标签、黑名单状态不得影响其他用户的私有设置。
9. 消息接口必须校验当前用户是会话参与者，且一对一会话双方仍互为好友或满足组织内沟通权限、未被任一方拉黑；不得允许用户通过猜测会话 ID 查看或发送非本人会话消息。
10. 群聊接口必须校验当前用户是 active 群成员；邀请、移除、解散等群管理操作必须校验群主权限。
11. 群公告接口必须校验 active 群成员查看权限和群主发布、编辑、删除权限；群解散后不得新增或修改公告。
12. 群文件接口必须校验 active 群成员查看、上传、下载权限，并校验上传者或群主删除权限；被安全扫描拦截的文件不得进入可下载状态。
13. 会话分组接口只能读取和修改当前用户自己的分组与会话归属；移动会话前必须校验当前用户对目标会话有查看权限。
14. 附件上传接口必须校验文件类型、大小、扩展名和安全扫描状态；不得允许可执行文件伪装为压缩文件或普通文件发送。
15. 复制、转发、引用必须校验当前用户对原消息有查看权限；转发目标必须是当前用户可发送消息的好友会话、组织单聊或群会话。
16. 回执接口必须校验会话参与者、群成员状态和消息发送者权限；不得允许用户查看非本人发送消息的群聊已读明细。
17. 撤回和删除接口必须校验当前用户、会话参与关系、群成员状态、消息发送者、撤回时间窗口和消息状态；撤回后不得继续返回原内容，个人视角删除不得影响其他用户可见性。
18. 语音消息录制必须获得麦克风权限；语音附件上传、播放和下载必须校验当前用户对消息的可见权限，不得暴露可绕过鉴权的音频直链。
19. 搜索历史接口只能返回、保存、删除和清空当前用户自己的历史；搜索关键词和筛选条件不得写入公开日志、通知内容或其他用户可见数据。
20. 搜索结果导出必须复用全局消息搜索权限过滤；导出文件不得包含无权消息、已撤回原文、当前用户已隐藏消息、内部附件地址、token、密码或服务端内部字段。
21. WebSocket 连接和每次通讯事件都必须绑定已校验的当前用户身份；不得信任客户端传入的发送者 ID，不得向非会话参与者或非 active 群成员广播消息。

### 10.2 性能

| 指标 | 目标值 |
|---|---|
| 登录页 / 注册页首屏加载 | <= 2 秒 |
| 登录 API 响应 | <= 500ms |
| 注册 API 响应 | <= 800ms |
| 获取 / 保存个人信息 API 响应 | <= 800ms |
| 好友账号搜索 API 响应 | <= 500ms |
| 发送好友申请 API 响应 | <= 800ms |
| 组织部门树加载 | 1000 个部门内 <= 1 秒 |
| 组织员工搜索响应 | 默认返回前 20 条结果 <= 800ms |
| 获取最近 20 条好友消息 API 响应 | <= 800ms |
| 发送文本或表情消息 API 响应 | <= 800ms |
| 撤回消息 API 响应 | <= 800ms |
| 删除自己视角消息 API 响应 | <= 500ms |
| 语音消息发送 API 响应 | <= 1 秒，音频上传可展示进度 |
| 语音消息播放首帧 | 点击播放后 <= 1 秒开始播放或给出失败反馈 |
| 附件上传 API 响应 | 图片 <= 3 秒；视频、文件、压缩文件可异步展示上传进度 |
| 群公告列表加载 | 默认 20 条公告 <= 800ms |
| 群公告发布 / 编辑 API 响应 | <= 800ms |
| 群文件列表加载 | 默认 20 个文件 <= 1 秒 |
| 群文件上传 | 沿用附件上传目标，必须展示上传进度和失败重试入口 |
| 会话列表加载 | 最近 50 个会话 <= 800ms |
| 会话分组列表加载 | 50 个分组内 <= 800ms |
| 会话移动到分组 API 响应 | <= 500ms |
| 未读数刷新 | 新消息到达后 <= 1 秒内刷新本地展示 |
| 消息通知触达 | 新消息保存成功后 <= 2 秒内触达在线用户 |
| WebSocket 连接建立 | 正常网络下登录后 <= 2 秒建立已鉴权连接 |
| 实时消息触达 | 消息持久化成功后 <= 1 秒触达同地域在线接收方 |
| 自动重连 | 网络恢复后首次重连尝试 <= 2 秒，连续失败采用有上限退避 |
| 消息搜索响应 | 默认条件下 20 条结果 <= 1 秒 |
| 搜索结果跳转 | 从点击结果到会话上下文可见 <= 1 秒 |
| 搜索历史加载 | 最近 20 条搜索历史 <= 500ms |
| 搜索结果导出 | 默认 1000 条内 <= 5 秒生成或给出失败反馈 |
| 已读回执上报 | 批量 100 条 <= 500ms |
| 群聊已读统计加载 | 100 人群 <= 800ms |

### 10.3 可用性

1. 表单错误提示必须明确且靠近对应字段。
2. loading 状态必须阻止重复提交。
3. 登录态过期必须提示并引导用户重新登录。
4. 添加好友的空状态、加载状态、错误状态、不可添加状态必须有明确文案。
5. 组织通讯录的无组织、空部门、搜索无结果、加载失败和无权限状态必须有明确文案和返回/重试路径。
6. 好友管理的删除、拉黑等危险操作必须二次确认，并明确说明对通讯录和消息发送的影响。
7. 消息发送中、上传中、发送失败、上传失败、无历史消息、无权访问会话等状态必须有明确反馈，并保留用户未发送成功的输入内容或待发送附件。
8. 消息撤回和删除必须有二次确认、处理中反馈和失败提示；撤回占位必须与普通消息样式区分，并禁止继续展示原内容。
9. 语音录制、试听、发送和播放必须有明确状态反馈；麦克风权限被拒绝、录制过短、上传失败和播放失败必须可恢复。
10. 群公告的无公告、加载失败、无权限、发布失败、编辑失败和删除失败状态必须有明确反馈。
11. 群文件的空列表、上传中、上传失败、安全拦截、下载失败、无权限和删除失败状态必须有明确反馈，并保留可重试路径。
12. 会话分组的空分组、空会话、创建失败、重名、删除确认、移动失败和无权限状态必须有明确反馈。
13. 搜索历史的空列表、加载失败、删除失败、清空失败和无权限状态必须有明确反馈；清空全部必须二次确认。
14. 搜索结果导出的无结果、结果过多、生成中、生成失败、登录过期和权限不足状态必须有明确反馈，并保留当前搜索条件和导出设置。
15. 实时连接必须提供连接中、已连接、重连中和失败状态；重连后必须补拉遗漏消息并按服务端消息 ID 去重，发送失败时不得清空用户输入。

---

## 11. 设计约束与组件建议

| 功能 | 推荐组件 |
|---|---|
| 表单布局 | Ant Design `Form` |
| 账号输入 | Ant Design `Input` |
| 密码输入 | Ant Design `Input.Password` |
| 提交按钮 | Ant Design `Button` |
| 错误提示 | Ant Design `Alert`、`Form.Item` 校验提示 |
| 成功提示 | Ant Design `message.success` |
| 登录态失效提示 | Ant Design `message.warning` 或全局通知 |
| 主页面整体布局 | 参考企业微信桌面端信息架构，使用 Ant Design `Layout` / `Menu` / `List` / `Avatar` |
| 主页面侧边导航 | Ant Design `Menu` / `Tooltip`，优先图标+短标签 |
| 最近会话列表 | Ant Design `List` / `Badge` / `Avatar` / `Empty` / `Spin` |
| 会话置顶与免打扰 | Ant Design `Dropdown` / `Switch` / `Badge` / `Tag` |
| 会话删除确认 | Ant Design `Modal.confirm` / `Popconfirm` |
| 会话分组筛选 | Ant Design `Segmented` / `Tabs` / `Dropdown` / `Badge` |
| 会话分组管理 | Ant Design `Drawer` / `List` / `Input` / `Button` / `Modal.confirm` |
| 会话移动到分组 | Ant Design `Dropdown` / `Menu` / `Select` |
| 消息通知提示 | Ant Design `notification` / `Badge`，桌面端可结合系统通知能力 |
| 全局搜索入口 | Ant Design `Input.Search` / `Button` / `Tooltip` |
| 搜索筛选 | Ant Design `Select` / `DatePicker.RangePicker` / `Segmented` |
| 搜索结果列表 | Ant Design `List` / `Avatar` / `Tag` / `Empty` / `Spin` |
| 搜索历史列表 | Ant Design `List` / `Tag` / `Button` / `Popconfirm` / `Empty` |
| 搜索结果导出 | Ant Design `Button` / `Modal` / `Checkbox.Group` / `Radio.Group` / `Progress` / `Alert` |
| 单聊已读状态 | Ant Design `Typography.Text` / `Tag` |
| 群聊已读统计 | Ant Design `Button` / `Popover` / `Drawer` |
| 已读成员明细 | Ant Design `Drawer` / `List` / `Avatar` / `Tabs` |
| 主页面工作区 | Ant Design `Layout.Content` / `Tabs` / 空状态插画或占位 |
| 个人信息表单 | Ant Design `Form` / `Input` / `Button` |
| 地址输入 | Ant Design `Input.TextArea` 或 `Input`，本期优先使用 `Input` |
| 添加好友入口 | Ant Design `Button` / `Tooltip` / `Dropdown` |
| 添加好友弹窗 | Ant Design `Modal`，桌面端优先 |
| 账号搜索输入 | Ant Design `Input.Search` |
| 搜索结果展示 | Ant Design `List` / `Avatar` / `Tag` / `Empty` |
| 好友申请处理入口 | Ant Design `Badge` / `Button` / `Menu`，展示未处理申请数量 |
| 好友申请处理页 | Ant Design `Tabs` / `List` / `Avatar` / `Tag` / `Button` / `Empty` / `Spin` |
| 好友申请操作反馈 | Ant Design `message` / `Modal.confirm` / 行内 loading |
| 通讯录整体布局 | Ant Design `Layout` / `List` / `Avatar`，参考企业微信通讯录列表 + 详情区 |
| 通讯录搜索 | Ant Design `Input.Search` / `Empty` / `Spin` |
| 联系人详情 | Ant Design `Descriptions` / `Avatar` / `Button` / `Tag` |
| 组织通讯录页签 | Ant Design `Tabs` |
| 部门树 | Ant Design `Tree` / `DirectoryTree` |
| 组织员工列表 | Ant Design `List` / `Avatar` / `Tag` |
| 组织员工详情 | Ant Design `Drawer` / `Descriptions` / `Button` |
| 好友管理入口 | Ant Design `Dropdown` / `Button` / `Tooltip` |
| 好友管理页/抽屉 | Ant Design `Drawer` / `Descriptions` / `Form` / `Select` / `Tag` |
| 删除好友与拉黑确认 | Ant Design `Modal.confirm` / `Popconfirm`，危险操作使用 danger 样式 |
| 创建群聊 | Ant Design `Modal` / `Select` / `Transfer` / `Avatar` |
| 群成员列表 | Ant Design `Drawer` / `List` / `Avatar` / `Tag` / `Popconfirm` |
| 群会话布局 | Ant Design `Layout` / `List` / `Avatar` / `Badge` |
| 退群与解散确认 | Ant Design `Modal.confirm` / `Popconfirm`，危险操作使用 danger 样式 |
| 群公告入口 | Ant Design `Button` / `Badge` / `Tooltip` |
| 群公告列表与详情 | Ant Design `Drawer` / `List` / `Typography` / `Empty` / `Spin` |
| 群公告发布与编辑 | Ant Design `Form` / `Input` / `Input.TextArea` / `Modal` |
| 群文件入口 | Ant Design `Button` / `Badge` / `Tooltip` |
| 群文件列表 | Ant Design `Table` / `List` / `Tag` / `Progress` / `Empty` |
| 群文件上传与删除 | Ant Design `Upload` / `Progress` / `Modal.confirm` / `Popconfirm` |
| 单聊会话布局 | Ant Design `Layout` / `List` / `Avatar` |
| 消息输入 | Ant Design `Input.TextArea` / `Button` / `Upload` / `Popover` |
| 消息发送状态 | Ant Design `Spin` / `message` / 行内状态标识 |
| 消息右键操作菜单 | Ant Design `Dropdown` / `Menu`，交互参考微信右键菜单心智 |
| 图片消息 | Ant Design `Image` / `Upload` |
| 表情消息 | Ant Design `Popover` / emoji 面板 |
| 语音消息入口 | Ant Design `Button` / `Tooltip`，使用麦克风图标 |
| 语音录制状态 | Ant Design `Progress` / `Typography.Text` / `Button` |
| 语音播放气泡 | Ant Design `Button` / `Progress` / `Tag`，展示时长和播放进度 |
| 视频消息 | HTML5 `video` 预览 / `Upload` |
| 文件与压缩文件消息 | Ant Design `Upload` / `Progress` / `Tag` |
| 撤回 / 删除确认 | Ant Design `Modal.confirm` / `Popconfirm`，危险操作使用明确提示文案 |
| 已撤回消息占位 | Ant Design `Typography.Text` / `Tag`，使用弱化样式并禁用消息操作 |

---

## 12. 全局需求索引

| 需求 ID | 模块 | 用户目标 | 功能描述 | 验收覆盖 | 测试覆盖 |
|---|---|---|---|---|---|
| REQ-AUTH-001 | 登录与注册 | 已有账号用户进入系统 | 用户使用账号 + 密码登录 | AC-AUTH-001 至 AC-AUTH-006、AC-AUTH-018 至 AC-AUTH-021 | TS-AUTH-001 至 TS-AUTH-003 |
| REQ-AUTH-002 | 登录与注册 | 新用户创建账号 | 用户填写基础信息和密码注册 | AC-AUTH-007 至 AC-AUTH-012、AC-AUTH-019 至 AC-AUTH-021 | TS-AUTH-004 至 TS-AUTH-006 |
| REQ-AUTH-003 | 登录与注册 | 减少注册后操作步骤 | 注册成功后自动登录并进入主应用 | AC-AUTH-007、AC-AUTH-013 | TS-AUTH-007 |
| REQ-AUTH-004 | 登录与注册 | 保护系统资源 | 未登录用户不能访问主应用 | AC-AUTH-014 | TS-AUTH-008 |
| REQ-AUTH-005 | 登录与注册 | 登录过期可恢复 | token 无效或过期时提示重新登录 | AC-AUTH-015 | TS-AUTH-009 |
| REQ-AUTH-006 | 登录与注册 | 主动结束会话 | 用户点击退出登录后清除登录态 | AC-AUTH-016、AC-AUTH-017 | TS-AUTH-010 |
| REQ-MAIN-001 | 主页面 | 登录后进入核心工作区 | 已登录用户登录或刷新后进入主页面，未登录用户被引导到登录页 | AC-MAIN-001、AC-MAIN-009 | TS-MAIN-001、TS-MAIN-009 |
| REQ-MAIN-002 | 主页面 | 快速识别主要功能入口 | 主页面提供侧边导航、最近会话、好友入口、添加好友入口和个人信息入口 | AC-MAIN-002、AC-MAIN-003 | TS-MAIN-002、TS-MAIN-003 |
| REQ-MAIN-003 | 主页面 | 查看最近会话并进入聊天 | 主页面展示最近会话列表，点击会话进入单聊工作区 | AC-MAIN-004、AC-MAIN-005 | TS-MAIN-004、TS-MAIN-005 |
| REQ-MAIN-004 | 主页面 | 从主页面进入好友能力 | 用户可从主页面进入添加好友、好友详情或好友消息 | AC-MAIN-006 | TS-MAIN-006 |
| REQ-MAIN-005 | 主页面 | 管理当前账号信息 | 用户可从主页面头像或用户菜单进入个人信息与退出登录 | AC-MAIN-007 | TS-MAIN-007 |
| REQ-MAIN-006 | 主页面 | 处理主页面状态反馈 | 主页面覆盖初始化 loading、空状态、加载失败、登录态过期和无权限反馈 | AC-MAIN-008、AC-MAIN-009 | TS-MAIN-008、TS-MAIN-009 |
| REQ-PROFILE-001 | 个人信息 | 查看自己的基础资料 | 已登录用户可以查看账号、昵称、地址等个人信息 | AC-PROFILE-001 | TS-PROFILE-001 |
| REQ-PROFILE-002 | 个人信息 | 修改对外展示名称 | 已登录用户可以修改昵称 | AC-PROFILE-002 至 AC-PROFILE-005 | TS-PROFILE-002、TS-PROFILE-003 |
| REQ-PROFILE-003 | 个人信息 | 修改地址 / 所在地 | 已登录用户可以修改地址，供个人资料页和添加好友搜索结果展示 | AC-PROFILE-006 至 AC-PROFILE-008 | TS-PROFILE-004、TS-PROFILE-005 |
| REQ-PROFILE-004 | 个人信息 | 保护个人资料操作 | 未登录或登录态过期用户不能查看或修改个人信息 | AC-PROFILE-009 | TS-PROFILE-006 |
| REQ-PROFILE-005 | 个人信息 | 为添加好友提供公开资料 | 好友搜索结果可展示目标用户昵称、地址、头像等公开个人信息 | AC-PROFILE-010 | TS-PROFILE-007 |
| REQ-FRIEND-001 | 添加好友 | 找到添加好友入口 | 已登录用户可从主应用进入添加好友弹窗或页面 | AC-FRIEND-001 | TS-FRIEND-001 |
| REQ-FRIEND-002 | 添加好友 | 根据账号找到目标用户 | 用户输入账号后精确搜索用户并展示公开个人信息 | AC-FRIEND-002 至 AC-FRIEND-004、AC-FRIEND-012、AC-FRIEND-013 | TS-FRIEND-002 至 TS-FRIEND-004、TS-FRIEND-009、TS-FRIEND-010 |
| REQ-FRIEND-003 | 添加好友 | 向目标用户发起好友关系 | 用户可向可添加的目标用户发送好友申请 | AC-FRIEND-005、AC-FRIEND-006、AC-FRIEND-012 | TS-FRIEND-005、TS-FRIEND-006、TS-FRIEND-009 |
| REQ-FRIEND-004 | 添加好友 | 避免重复或非法好友关系 | 系统识别自己、已是好友、已申请、待我处理等状态 | AC-FRIEND-007 至 AC-FRIEND-010 | TS-FRIEND-006、TS-FRIEND-007 |
| REQ-FRIEND-005 | 添加好友 | 保护好友关系操作 | 未登录或登录态过期用户不能搜索或发送申请 | AC-FRIEND-011 | TS-FRIEND-008 |
| REQ-FRIEND-006 | 添加好友 | 确认添加对象身份 | 添加好友搜索结果展示目标用户昵称、地址、头像等公开个人信息 | AC-FRIEND-013 | TS-FRIEND-010 |
| REQ-FRIEND-007 | 添加好友 | 说明添加意图 | 发送好友申请时支持填写验证消息 | AC-FRIEND-014 至 AC-FRIEND-016 | TS-FRIEND-011、TS-FRIEND-012 |
| REQ-FRIEND-008 | 添加好友 | 快速建立双向好友关系 | 当对方已向当前用户发送申请时，当前用户可在搜索结果中直接同意申请 | AC-FRIEND-017 至 AC-FRIEND-019 | TS-FRIEND-013、TS-FRIEND-014 |
| REQ-REQUEST-001 | 好友申请处理 | 找到好友申请处理入口 | 用户可从主页面、添加好友结果页或后续通讯录入口进入好友申请处理页面 | AC-REQUEST-001、AC-REQUEST-012 | TS-REQUEST-001 |
| REQ-REQUEST-002 | 好友申请处理 | 查看收到的申请 | 用户可查看自己收到的好友申请列表和状态 | AC-REQUEST-002、AC-REQUEST-007 | TS-REQUEST-001、TS-REQUEST-008 |
| REQ-REQUEST-003 | 好友申请处理 | 同意好友申请 | 用户同意待处理申请后，双方建立好友关系 | AC-REQUEST-004、AC-REQUEST-011 | TS-REQUEST-003 |
| REQ-REQUEST-004 | 好友申请处理 | 拒绝好友申请 | 用户可拒绝自己收到的待处理好友申请 | AC-REQUEST-005 | TS-REQUEST-004 |
| REQ-REQUEST-005 | 好友申请处理 | 查看发出的申请 | 用户可查看自己发出的申请列表和处理结果 | AC-REQUEST-003 | TS-REQUEST-002 |
| REQ-REQUEST-006 | 好友申请处理 | 取消待处理申请 | 用户可取消自己发出的待处理申请 | AC-REQUEST-006 | TS-REQUEST-005 |
| REQ-REQUEST-007 | 好友申请处理 | 保护申请处理权限 | 系统限制用户只能查看和处理与自己相关的申请 | AC-REQUEST-007、AC-REQUEST-008 | TS-REQUEST-006、TS-REQUEST-007 |
| REQ-REQUEST-008 | 好友申请处理 | 处理反馈和异常 | 列表加载、同意、拒绝、取消均提供成功、失败、登录失效和重试反馈 | AC-REQUEST-009、AC-REQUEST-010 | TS-REQUEST-009、TS-REQUEST-010 |
| REQ-CONTACT-001 | 通讯录 | 进入通讯录 | 用户可从主页面侧边导航进入通讯录 | AC-CONTACT-001、AC-CONTACT-010 | TS-CONTACT-001、TS-CONTACT-009 |
| REQ-CONTACT-002 | 通讯录 | 查看好友联系人 | 用户可查看与自己已建立好友关系的联系人列表 | AC-CONTACT-002、AC-CONTACT-003 | TS-CONTACT-002 |
| REQ-CONTACT-003 | 通讯录 | 搜索联系人 | 用户可按账号、昵称或地区搜索联系人 | AC-CONTACT-004、AC-CONTACT-005 | TS-CONTACT-004、TS-CONTACT-005、TS-CONTACT-006 |
| REQ-CONTACT-004 | 通讯录 | 查看联系人详情 | 用户可查看好友联系人的公开资料和好友关系信息 | AC-CONTACT-006、AC-CONTACT-007 | TS-CONTACT-007 |
| REQ-CONTACT-005 | 通讯录 | 从联系人发起单聊 | 用户可从联系人详情进入一对一会话 | AC-CONTACT-008 | TS-CONTACT-008、TS-CONTACT-010 |
| REQ-CONTACT-006 | 通讯录 | 处理通讯录空状态 | 当前用户暂无好友时展示空状态和添加好友入口 | AC-CONTACT-009 | TS-CONTACT-003 |
| REQ-CONTACT-007 | 通讯录 | 保护通讯录权限 | 用户只能查看自己的通讯录和好友联系人详情 | AC-CONTACT-003、AC-CONTACT-010 | TS-CONTACT-009 |
| REQ-CONTACT-008 | 通讯录 | 处理刷新和异常反馈 | 通讯录加载、搜索、详情和发起单聊均提供加载、失败和重试反馈 | AC-CONTACT-005、AC-CONTACT-010 | TS-CONTACT-006、TS-CONTACT-010 |
| REQ-ORG-001 | 企业组织通讯录 | 找到组织通讯录入口 | 用户可从主页面或通讯录进入组织通讯录 | AC-ORG-001 | TS-ORG-001 |
| REQ-ORG-002 | 企业组织通讯录 | 查看部门树 | 用户可按企业组织架构浏览部门层级 | AC-ORG-002 | TS-ORG-002 |
| REQ-ORG-003 | 企业组织通讯录 | 查看部门成员 | 用户选中部门后可查看该部门员工列表 | AC-ORG-003 | TS-ORG-003 |
| REQ-ORG-004 | 企业组织通讯录 | 搜索组织员工 | 用户可按姓名、账号、部门、职位关键词搜索同组织员工 | AC-ORG-004 | TS-ORG-004 |
| REQ-ORG-005 | 企业组织通讯录 | 查看员工详情 | 用户可查看组织成员的公开工作资料 | AC-ORG-005 | TS-ORG-005 |
| REQ-ORG-006 | 企业组织通讯录 | 从组织联系人发起沟通 | 用户可从员工详情发起单聊或进入添加好友流程 | AC-ORG-006 | TS-ORG-006 |
| REQ-ORG-007 | 企业组织通讯录 | 保护组织通讯录权限 | 系统限制用户只能查看自己有权访问的组织、部门和员工资料 | AC-ORG-007 | TS-ORG-007 |
| REQ-ORG-008 | 企业组织通讯录 | 处理组织通讯录异常与空状态 | 组织通讯录覆盖暂无组织、空部门、搜索无结果、加载失败和登录态过期 | AC-ORG-008 | TS-ORG-008 |
| REQ-RELATION-001 | 好友管理 | 进入好友管理 | 用户可从通讯录详情或好友消息会话信息进入好友管理 | AC-RELATION-001 | TS-RELATION-001、TS-RELATION-002 |
| REQ-RELATION-002 | 好友管理 | 查看好友关系状态 | 用户可查看好友、已删除、已拉黑、被对方拉黑、账号禁用等关系状态 | AC-RELATION-002 | TS-RELATION-003 |
| REQ-RELATION-003 | 好友管理 | 设置好友备注 | 用户可为好友设置或清空仅自己可见的备注名 | AC-RELATION-003、AC-RELATION-004 | TS-RELATION-004 |
| REQ-RELATION-004 | 好友管理 | 管理好友标签 | 用户可创建、重命名、删除好友标签，并为好友设置标签 | AC-RELATION-005 | TS-RELATION-005 |
| REQ-RELATION-005 | 好友管理 | 删除好友 | 用户可二次确认后删除好友关系，删除后不能继续发送新消息 | AC-RELATION-006、AC-RELATION-007 | TS-RELATION-006、TS-RELATION-007 |
| REQ-RELATION-006 | 好友管理 | 拉黑好友 | 用户可二次确认后拉黑好友，并拦截双方新消息发送 | AC-RELATION-008 | TS-RELATION-008 |
| REQ-RELATION-007 | 好友管理 | 解除拉黑 | 用户可解除自己对目标用户的拉黑状态，并按好友关系恢复或保持不可发送 | AC-RELATION-009、AC-RELATION-010 | TS-RELATION-009 |
| REQ-RELATION-008 | 好友管理 | 同步关系变更和异常反馈 | 备注、标签、删除、拉黑、解除拉黑均提供反馈并同步通讯录和消息权限 | AC-RELATION-011、AC-RELATION-012 | TS-RELATION-010、TS-RELATION-011 |
| REQ-MESSAGE-001 | 好友消息 | 从好友关系进入沟通 | 已登录用户可从好友信息或好友列表入口进入一对一会话 | AC-MESSAGE-001 | TS-MESSAGE-001 |
| REQ-MESSAGE-002 | 好友消息 | 与好友建立唯一单聊会话 | 系统根据当前用户和目标好友获取或创建唯一 direct 会话 | AC-MESSAGE-002、AC-MESSAGE-003 | TS-MESSAGE-002、TS-MESSAGE-003 |
| REQ-MESSAGE-003 | 好友消息 | 查看历史消息 | 用户进入会话后可分页查看双方文本、图片、表情、视频、文件、压缩文件消息 | AC-MESSAGE-004、AC-MESSAGE-005 | TS-MESSAGE-004、TS-MESSAGE-005 |
| REQ-MESSAGE-004 | 好友消息 | 向好友发送消息 | 用户可在会话中发送文本、图片、表情、视频、文件、压缩文件消息 | AC-MESSAGE-006 至 AC-MESSAGE-008、AC-MESSAGE-014 至 AC-MESSAGE-016 | TS-MESSAGE-006 至 TS-MESSAGE-008、TS-MESSAGE-013 至 TS-MESSAGE-015 |
| REQ-MESSAGE-005 | 好友消息 | 保证消息内容与附件合法 | 系统拦截空文本、超长文本、非法表情、非法类型、超大附件和安全扫描不通过附件 | AC-MESSAGE-009、AC-MESSAGE-010、AC-MESSAGE-017 至 AC-MESSAGE-019 | TS-MESSAGE-009、TS-MESSAGE-016 |
| REQ-MESSAGE-006 | 好友消息 | 保护消息访问权限 | 未登录、登录态过期、非会话参与者、非好友关系、好友关系已删除或任一方已拉黑时不能发送新消息 | AC-MESSAGE-011 至 AC-MESSAGE-013 | TS-MESSAGE-010 至 TS-MESSAGE-012、TS-MESSAGE-024 |
| REQ-MESSAGE-007 | 好友消息 | 上传并引用消息附件 | 用户发送图片、视频、文件、压缩文件前，系统上传附件并返回可发送的附件引用 | AC-MESSAGE-014、AC-MESSAGE-017、AC-MESSAGE-018 | TS-MESSAGE-013、TS-MESSAGE-016 |
| REQ-MESSAGE-008 | 好友消息 | 展示不同消息类型 | 消息列表按类型展示文本、图片、表情、视频、文件和压缩文件，并提供必要预览或下载入口 | AC-MESSAGE-015、AC-MESSAGE-016 | TS-MESSAGE-014、TS-MESSAGE-015 |
| REQ-MESSAGE-009 | 好友消息 | 限制可发送文件范围 | 系统按类型限制大小、扩展名和 MIME，压缩文件仅允许安全格式 | AC-MESSAGE-017 至 AC-MESSAGE-019 | TS-MESSAGE-016、TS-MESSAGE-017 |
| REQ-MESSAGE-010 | 好友消息 | 使用聊天右键操作菜单 | 用户可在聊天框中通过鼠标右键弹出操作菜单，对消息执行复制、转发、引用，并在输入框执行粘贴 | AC-MESSAGE-020 至 AC-MESSAGE-025 | TS-MESSAGE-019 至 TS-MESSAGE-023 |
| REQ-REALTIME-001 | 实时通讯 | 登录后建立实时通道 | 客户端建立可复用的 WebSocket 长连接 | AC-REALTIME-001 | TS-REALTIME-001 |
| REQ-REALTIME-002 | 实时通讯 | 安全使用实时通讯 | 连接和事件复用登录态鉴权，失效后拒绝并断开 | AC-REALTIME-002 | TS-REALTIME-001、TS-REALTIME-008 |
| REQ-REALTIME-003 | 实时通讯 | 实时收发单聊消息 | 单聊消息持久化后在线双方无需刷新即可收到 | AC-REALTIME-003 | TS-REALTIME-002、TS-REALTIME-008 |
| REQ-REALTIME-004 | 实时通讯 | 实时收发群聊消息 | 群消息持久化后推送给全部在线有效成员 | AC-REALTIME-004、AC-REALTIME-005 | TS-REALTIME-003、TS-REALTIME-008 |
| REQ-REALTIME-005 | 实时通讯 | 获得可靠发送结果 | 以服务端消息 ID 确认并去重，避免重复展示 | AC-REALTIME-003、AC-REALTIME-004、AC-REALTIME-006 | TS-REALTIME-002 至 TS-REALTIME-004 |
| REQ-REALTIME-006 | 实时通讯 | 断线后恢复沟通 | 自动重连并补拉断线期间遗漏消息 | AC-REALTIME-007 | TS-REALTIME-005 |
| REQ-REALTIME-007 | 实时通讯 | 识别连接和发送状态 | 页面展示连接、重连和失败状态，失败内容可重试 | AC-REALTIME-008 | TS-REALTIME-006 |
| REQ-REALTIME-008 | 实时通讯 | 实时看到会话变化 | 新消息更新会话摘要、更新时间和排序 | AC-REALTIME-009 | TS-REALTIME-007 |
| REQ-GROUP-001 | 群聊 | 找到群聊入口 | 用户可从主页面或通讯录进入群聊入口 | AC-GROUP-001 | TS-GROUP-001 |
| REQ-GROUP-002 | 群聊 | 创建群聊 | 用户选择至少 2 位好友后创建群聊并成为群主 | AC-GROUP-002、AC-GROUP-003 | TS-GROUP-002、TS-GROUP-003 |
| REQ-GROUP-003 | 群聊 | 进入群会话 | 群成员可在消息列表中打开群聊会话，非成员不可进入可发送状态 | AC-GROUP-004、AC-GROUP-005 | TS-GROUP-004、TS-GROUP-005 |
| REQ-GROUP-004 | 群聊 | 查看群成员 | 群成员可查看头像、昵称或备注、账号、角色和加入时间 | AC-GROUP-006 | TS-GROUP-006 |
| REQ-GROUP-005 | 群聊 | 邀请好友入群 | 群主可邀请有效好友入群 | AC-GROUP-007、AC-GROUP-008 | TS-GROUP-007、TS-GROUP-008 |
| REQ-GROUP-006 | 群聊 | 移除群成员 | 群主可移除普通成员，被移除成员不可查看新消息或发送消息 | AC-GROUP-008、AC-GROUP-009 | TS-GROUP-008、TS-GROUP-009 |
| REQ-GROUP-007 | 群聊 | 发送群消息 | active 群成员可发送文本、图片、表情、视频、文件、压缩文件群消息 | AC-GROUP-010、AC-GROUP-011 | TS-GROUP-010、TS-GROUP-011 |
| REQ-GROUP-008 | 群聊 | 查看群消息 | 群成员可分页查看群消息，退出/移除/解散后按默认规则只读历史 | AC-GROUP-004、AC-GROUP-011 | TS-GROUP-004、TS-GROUP-011 |
| REQ-GROUP-009 | 群聊 | 退出群聊 | 普通成员二次确认后退出群聊 | AC-GROUP-012 | TS-GROUP-012 |
| REQ-GROUP-010 | 群聊 | 解散群聊 | 群主二次确认后解散群聊，所有成员不可继续发送新消息 | AC-GROUP-013 | TS-GROUP-013 |
| REQ-GROUP-011 | 群聊 | 处理群聊异常与权限反馈 | 创建、邀请、移除、发送、退出、解散均提供反馈并校验权限 | AC-GROUP-014 | TS-GROUP-014、TS-GROUP-015 |
| REQ-ANNOUNCE-001 | 群公告 | 找到群公告入口 | active 群成员可从群会话信息区或群功能入口进入群公告 | AC-ANNOUNCE-001 | TS-ANNOUNCE-001 |
| REQ-ANNOUNCE-002 | 群公告 | 查看最新公告 | 群会话展示最新公告摘要，点击后查看完整标题、内容、发布人和发布时间 | AC-ANNOUNCE-002 | TS-ANNOUNCE-002 |
| REQ-ANNOUNCE-003 | 群公告 | 查看公告历史 | 群成员可分页查看本群历史公告列表和详情 | AC-ANNOUNCE-003 | TS-ANNOUNCE-003 |
| REQ-ANNOUNCE-004 | 群公告 | 发布群公告 | 群主可填写标题和内容并发布群公告 | AC-ANNOUNCE-004 | TS-ANNOUNCE-004 |
| REQ-ANNOUNCE-005 | 群公告 | 编辑和删除公告 | 群主可编辑或删除已发布公告，操作需提供反馈 | AC-ANNOUNCE-005 | TS-ANNOUNCE-005 |
| REQ-ANNOUNCE-006 | 群公告 | 保护公告权限 | 非成员不可查看公告，普通成员不可发布、编辑或删除公告 | AC-ANNOUNCE-006 | TS-ANNOUNCE-006 |
| REQ-ANNOUNCE-007 | 群公告 | 处理异常和边界 | 覆盖空内容、超长内容、公告不存在、群已解散、登录态过期和网络失败 | AC-ANNOUNCE-007 | TS-ANNOUNCE-007 |
| REQ-GFILE-001 | 群文件 | 找到群文件入口 | active 群成员可从群会话信息区或群功能入口进入群文件 | AC-GFILE-001 | TS-GFILE-001 |
| REQ-GFILE-002 | 群文件 | 查看群文件列表 | 群成员可查看本群文件列表、空状态和分页加载 | AC-GFILE-002 | TS-GFILE-002 |
| REQ-GFILE-003 | 群文件 | 上传群文件 | active 群成员可上传符合安全规则的文件到群文件 | AC-GFILE-003 | TS-GFILE-003 |
| REQ-GFILE-004 | 群文件 | 下载群文件 | active 群成员可下载或打开群文件 | AC-GFILE-004 | TS-GFILE-004 |
| REQ-GFILE-005 | 群文件 | 删除群文件 | 上传者和群主可二次确认后删除群文件 | AC-GFILE-005 | TS-GFILE-005 |
| REQ-GFILE-006 | 群文件 | 保护群文件权限 | 非成员不可查看或下载，普通成员不可删除他人文件 | AC-GFILE-006 | TS-GFILE-006 |
| REQ-GFILE-007 | 群文件 | 处理异常和边界 | 覆盖上传失败、下载失败、文件不存在、安全扫描拦截、群已解散和登录态过期 | AC-GFILE-007 | TS-GFILE-007 |
| REQ-SDOC-001 | 共享协作文档 | 上传共享表格 | 在有发送权限的单聊或群聊上传合法 XLSX | AC-SDOC-001、002 | TS-SDOC-001 |
| REQ-SDOC-002 | 共享协作文档 | 逐人设置权限 | owner 为会话成员设置 viewer/editor | AC-SDOC-003、007 | TS-SDOC-002 |
| REQ-SDOC-003 | 共享协作文档 | 发送共享文档消息 | 单聊或群聊实时展示文档卡片 | AC-SDOC-004 | TS-SDOC-003 |
| REQ-SDOC-004 | 共享协作文档 | 浏览器内嵌打开 | 被授权用户在 IM 内嵌页面打开在线表格 | AC-SDOC-005 | TS-SDOC-004 |
| REQ-SDOC-005 | 共享协作文档 | 多人共同编辑 | owner/editor 共同选中和修改同一 XLSX，viewer 只读 | AC-SDOC-006、007 | TS-SDOC-005 |
| REQ-SDOC-006 | 共享协作文档 | 自动保存与后台版本 | 保存最新版并保留不可变后台版本 | AC-SDOC-008、009 | TS-SDOC-006 |
| REQ-SDOC-007 | 共享协作文档 | 管理文档权限 | owner 调整或撤销权限，接收者不可转授权 | AC-SDOC-010 | TS-SDOC-002、007 |
| REQ-SDOC-008 | 共享协作文档 | 成员变化联动 | 离群、被移除或群解散后立即失权 | AC-SDOC-011 | TS-SDOC-007 |
| REQ-SDOC-009 | 共享协作文档 | 删除与撤回联动 | owner 删除或撤回后停止非 owner 访问 | AC-SDOC-012 | TS-SDOC-008 |
| REQ-SDOC-010 | 共享协作文档 | 异常与边界反馈 | 上传、权限、编辑和保存异常均可观察与恢复 | AC-SDOC-002、013 | TS-SDOC-001、009 |
| REQ-SDOC-011 | 共享协作文档 | 后续 DOCX 扩展 | 文档消息、权限和版本模型可复用到 DOCX | AC-SDOC-014 | TS-SDOC-010 |
| REQ-CONVERSATION-001 | 会话列表与消息通知 | 查看最近沟通 | 主页面聚合展示当前用户的单聊和群聊最近会话 | AC-CONVERSATION-001、AC-CONVERSATION-002 | TS-CONVERSATION-001、TS-CONVERSATION-002 |
| REQ-CONVERSATION-002 | 会话列表与消息通知 | 快速识别会话内容 | 会话项展示头像、名称、最后消息摘要、时间、会话类型和发送状态 | AC-CONVERSATION-003 | TS-CONVERSATION-003 |
| REQ-CONVERSATION-003 | 会话列表与消息通知 | 关注未读消息 | 会话列表展示未读数，并按置顶、更新时间和未读状态排序 | AC-CONVERSATION-004、AC-CONVERSATION-005 | TS-CONVERSATION-004、TS-CONVERSATION-005 |
| REQ-CONVERSATION-004 | 会话列表与消息通知 | 清理未读状态 | 用户打开会话或手动标记已读后，未读数清零并记录最后已读消息 | AC-CONVERSATION-006 | TS-CONVERSATION-006 |
| REQ-CONVERSATION-005 | 会话列表与消息通知 | 管理会话列表 | 用户可删除自己视角下的会话列表项，后续新消息或主动发起会话可恢复显示 | AC-CONVERSATION-007、AC-CONVERSATION-008 | TS-CONVERSATION-007、TS-CONVERSATION-008 |
| REQ-CONVERSATION-006 | 会话列表与消息通知 | 设置会话提醒优先级 | 用户可对单个会话设置置顶和免打扰，设置仅对自己生效 | AC-CONVERSATION-009、AC-CONVERSATION-010 | TS-CONVERSATION-009、TS-CONVERSATION-010 |
| REQ-CONVERSATION-007 | 会话列表与消息通知 | 接收新消息提醒 | 新消息到达时按全局通知偏好和会话免打扰策略展示站内或桌面提醒 | AC-CONVERSATION-011、AC-CONVERSATION-012 | TS-CONVERSATION-011、TS-CONVERSATION-012 |
| REQ-CONVERSATION-008 | 会话列表与消息通知 | 保护会话和通知权限 | 未登录、登录过期、非参与者、被移除成员或关系失效用户不能查看或操作无权会话 | AC-CONVERSATION-013、AC-CONVERSATION-014 | TS-CONVERSATION-013、TS-CONVERSATION-014 |
| REQ-CONVGROUP-001 | 会话分组 | 找到会话分组入口 | 用户可从主页面会话列表进入分组管理和分组筛选入口 | AC-CONVGROUP-001 | TS-CONVGROUP-001 |
| REQ-CONVGROUP-002 | 会话分组 | 查看会话分组 | 用户可查看全部、未分组和自定义分组，并看到每组会话数量 | AC-CONVGROUP-002 | TS-CONVGROUP-002 |
| REQ-CONVGROUP-003 | 会话分组 | 创建会话分组 | 用户可创建合法名称的自定义分组 | AC-CONVGROUP-003 | TS-CONVGROUP-003 |
| REQ-CONVGROUP-004 | 会话分组 | 重命名和删除分组 | 用户可重命名或删除自定义分组，删除需二次确认 | AC-CONVGROUP-004 | TS-CONVGROUP-004 |
| REQ-CONVGROUP-005 | 会话分组 | 移动会话到分组 | 用户可将自己有权查看的单聊或群聊移动到指定分组 | AC-CONVGROUP-005 | TS-CONVGROUP-005 |
| REQ-CONVGROUP-006 | 会话分组 | 按分组筛选会话 | 用户选择分组后，会话列表只展示该分组下可见会话 | AC-CONVGROUP-006 | TS-CONVGROUP-006 |
| REQ-CONVGROUP-007 | 会话分组 | 处理权限与异常 | 覆盖无权会话、分组不存在、重名、超长、登录态过期和网络失败 | AC-CONVGROUP-007 | TS-CONVGROUP-007 |
| REQ-SEARCH-001 | 全局消息搜索 | 找到消息搜索入口 | 用户可从主页面顶部搜索框、会话列表搜索入口或快捷入口进入全局消息搜索 | AC-SEARCH-001 | TS-SEARCH-001 |
| REQ-SEARCH-002 | 全局消息搜索 | 搜索历史消息 | 用户输入关键词后，系统搜索当前用户有权访问的单聊和群聊历史消息 | AC-SEARCH-002 | TS-SEARCH-002 |
| REQ-SEARCH-003 | 全局消息搜索 | 查看搜索结果 | 搜索结果展示会话名称、发送人、消息摘要、命中高亮、发送时间和消息类型 | AC-SEARCH-003 | TS-SEARCH-003 |
| REQ-SEARCH-004 | 全局消息搜索 | 筛选搜索结果 | 用户可按会话范围、单聊/群聊、消息类型、发送人和时间范围筛选结果 | AC-SEARCH-004 | TS-SEARCH-004 |
| REQ-SEARCH-005 | 全局消息搜索 | 跳转消息位置 | 用户点击搜索结果后，系统打开对应会话并定位到该消息及上下文 | AC-SEARCH-005 | TS-SEARCH-005 |
| REQ-SEARCH-006 | 全局消息搜索 | 保护搜索权限 | 系统只返回当前用户有权查看的消息，不泄露无权会话或不可见消息 | AC-SEARCH-006 | TS-SEARCH-006 |
| REQ-SEARCH-007 | 全局消息搜索 | 处理搜索异常与空状态 | 搜索覆盖空关键词、无结果、加载中、搜索失败、登录态过期和结果过多分页 | AC-SEARCH-007、AC-SEARCH-008 | TS-SEARCH-007、TS-SEARCH-008 |
| REQ-SHISTORY-001 | 搜索历史 | 搜索历史入口 | 用户可在搜索框或搜索页看到搜索历史入口 | AC-SHISTORY-001 | TS-SHISTORY-001 |
| REQ-SHISTORY-002 | 搜索历史 | 保存搜索历史 | 用户提交全局搜索并获得响应后，系统保存或更新搜索历史 | AC-SHISTORY-002 | TS-SHISTORY-002、TS-SHISTORY-003 |
| REQ-SHISTORY-003 | 搜索历史 | 查看搜索历史 | 用户可按最近搜索时间倒序查看个人搜索历史 | AC-SHISTORY-003 | TS-SHISTORY-001 |
| REQ-SHISTORY-004 | 搜索历史 | 复用搜索历史 | 用户点击历史项后恢复关键词和筛选条件并再次搜索 | AC-SHISTORY-004 | TS-SHISTORY-004 |
| REQ-SHISTORY-005 | 搜索历史 | 删除单条历史 | 用户可删除指定搜索历史，其他历史不受影响 | AC-SHISTORY-005 | TS-SHISTORY-005 |
| REQ-SHISTORY-006 | 搜索历史 | 清空搜索历史 | 用户确认后可清空当前账号全部搜索历史 | AC-SHISTORY-006 | TS-SHISTORY-006 |
| REQ-SHISTORY-007 | 搜索历史 | 权限与异常处理 | 系统只允许用户管理自己的搜索历史，并覆盖失败、无权限和登录过期反馈 | AC-SHISTORY-007 | TS-SHISTORY-007 |
| REQ-SEXPORT-001 | 搜索结果导出 | 找到导出入口 | 用户可在全局搜索结果页看到导出入口 | AC-SEXPORT-001 | TS-SEXPORT-001 |
| REQ-SEXPORT-002 | 搜索结果导出 | 导出当前搜索条件结果 | 用户可按当前关键词、筛选条件和权限导出搜索结果摘要 | AC-SEXPORT-002 | TS-SEXPORT-002 |
| REQ-SEXPORT-003 | 搜索结果导出 | 选择导出字段 | 用户可选择导出文件包含的字段 | AC-SEXPORT-003 | TS-SEXPORT-003 |
| REQ-SEXPORT-004 | 搜索结果导出 | 选择导出格式 | 用户可选择 CSV 或 XLSX 候选格式导出 | AC-SEXPORT-004 | TS-SEXPORT-004 |
| REQ-SEXPORT-005 | 搜索结果导出 | 查看导出进度与结果反馈 | 用户确认导出后可看到处理中、成功或失败反馈 | AC-SEXPORT-005 | TS-SEXPORT-007 |
| REQ-SEXPORT-006 | 搜索结果导出 | 保护导出权限 | 系统只导出当前用户有权查看的搜索结果，不导出不可见内容 | AC-SEXPORT-006 | TS-SEXPORT-005 |
| REQ-SEXPORT-007 | 搜索结果导出 | 处理导出异常与边界 | 覆盖无结果、结果过多、网络失败、格式不可用和登录态过期 | AC-SEXPORT-007 | TS-SEXPORT-006、TS-SEXPORT-007 |
| REQ-READ-001 | 消息已读回执 | 生成消息已读回执 | 用户打开有权限访问的单聊或群聊会话后，系统为当前用户已阅读消息生成已读回执 | AC-READ-001 | TS-READ-001 |
| REQ-READ-002 | 消息已读回执 | 查看单聊已读状态 | 单聊发送方可看到自己发送消息的已读/未读状态 | AC-READ-002、AC-READ-003 | TS-READ-002 |
| REQ-READ-003 | 消息已读回执 | 查看群聊已读统计 | 群聊发送方可查看自己发送群消息的已读人数和未读人数 | AC-READ-004 | TS-READ-003 |
| REQ-READ-004 | 消息已读回执 | 查看群聊已读明细 | 群聊发送方可查看自己发送群消息的已读成员和未读成员列表 | AC-READ-005 | TS-READ-004 |
| REQ-READ-005 | 消息已读回执 | 同步会话已读 | 消息级已读回执与会话级未读数、最后已读消息保持一致 | AC-READ-006 | TS-READ-005 |
| REQ-READ-006 | 消息已读回执 | 保护回执权限 | 系统限制用户只能写入自己的回执，并只能查看自己有权查看的回执结果 | AC-READ-007 | TS-READ-006 |
| REQ-READ-007 | 消息已读回执 | 处理回执异常与边界 | 回执上报和查询覆盖重复上报、无权限、会话失效、群成员退出和登录态过期 | AC-READ-008 | TS-READ-007 |
| REQ-RECALL-001 | 消息撤回与删除 | 找到撤回和删除入口 | 用户可在有权限查看的消息上发现撤回、删除操作 | AC-RECALL-001、AC-RECALL-002 | TS-RECALL-001 |
| REQ-RECALL-002 | 消息撤回与删除 | 撤回自己发送的消息 | 用户可在默认 2 分钟内撤回自己发送的单聊或群聊消息 | AC-RECALL-003、AC-RECALL-004 | TS-RECALL-002、TS-RECALL-003 |
| REQ-RECALL-003 | 消息撤回与删除 | 展示已撤回消息占位 | 会话历史中展示撤回占位，原内容不再可见或可操作 | AC-RECALL-005 | TS-RECALL-004 |
| REQ-RECALL-004 | 消息撤回与删除 | 删除自己视角下的消息 | 用户可隐藏自己视角下的可见消息，不影响其他成员查看 | AC-RECALL-006、AC-RECALL-007 | TS-RECALL-005 |
| REQ-RECALL-005 | 消息撤回与删除 | 同步会话列表和搜索结果 | 撤回或删除后，会话摘要、搜索结果和上下文跳转保持一致 | AC-RECALL-008、AC-RECALL-009 | TS-RECALL-006 |
| REQ-RECALL-006 | 消息撤回与删除 | 保护撤回和删除权限 | 非发送方、超时、无权会话、已撤回或已删除状态不可越权操作 | AC-RECALL-002、AC-RECALL-004、AC-RECALL-010 | TS-RECALL-003、TS-RECALL-007 |
| REQ-RECALL-007 | 消息撤回与删除 | 处理异常与边界反馈 | 覆盖网络失败、登录过期、消息不存在、重复点击和并发操作反馈 | AC-RECALL-010、AC-RECALL-011 | TS-RECALL-008 |
| REQ-VOICE-001 | 语音消息 | 找到语音消息入口 | 用户可在单聊和群聊输入区切换到语音录制 | AC-VOICE-001 | TS-VOICE-001 |
| REQ-VOICE-002 | 语音消息 | 录制语音 | 用户可录制一段符合时长限制的语音 | AC-VOICE-002、AC-VOICE-003 | TS-VOICE-002 |
| REQ-VOICE-003 | 语音消息 | 试听和取消待发送语音 | 用户发送前可确认语音内容或放弃发送 | AC-VOICE-004 | TS-VOICE-003 |
| REQ-VOICE-004 | 语音消息 | 发送语音消息 | 用户可在有发送权限的单聊或群聊中发送语音消息 | AC-VOICE-005 | TS-VOICE-004 |
| REQ-VOICE-005 | 语音消息 | 播放语音消息 | 用户可播放自己有权查看的语音消息 | AC-VOICE-006、AC-VOICE-007 | TS-VOICE-005 |
| REQ-VOICE-006 | 语音消息 | 保护语音消息权限 | 系统限制未登录、无权会话、关系失效、非 active 群成员发送或播放语音 | AC-VOICE-008 | TS-VOICE-006 |
| REQ-VOICE-007 | 语音消息 | 处理语音异常与边界 | 麦克风、录制、上传、播放失败时提供明确反馈并可恢复 | AC-VOICE-009 | TS-VOICE-007 |

---

## 13. 待确认问题

待确认问题集中维护在 [协同办公_PRD_待确认问题表.md](协同办公_PRD_待确认问题表.md)。总览仅保留入口链接，避免重复维护同一批 `Q-*` 问题。

---

## 14. 回归影响说明

| 影响模块 | 影响说明 | 建议回归 |
|---|---|---|
| 登录与注册 | 添加好友依赖登录态和当前用户信息，不改变已有认证流程 | 回归登录、注册、登录态过期、退出登录 |
| 个人信息 | 添加好友搜索结果依赖昵称、地址等公开个人信息 | 回归个人信息查看、修改、保存、登录态过期 |
| 主页面 | 新增主页面模块并承载个人信息、添加好友、好友消息入口 | 回归登录后进入主页面、导航入口、空状态、登录态过期和主页面跳转 |
| 主应用布局 | 需要新增添加好友入口、发消息入口、个人信息入口和会话工作区 | 回归主应用进入、路由守卫、入口可见性 |
| 用户数据 | 好友搜索依赖账号唯一性和脱敏用户信息 | 回归用户查询、昵称和地址展示、敏感字段不返回 |
| 好友申请处理 | 新增收到和发出的申请列表、拒绝、取消和状态展示能力 | 回归申请列表加载、同意、拒绝、取消、重复处理、无权限和登录态过期 |
| 通讯录 | 新增好友联系人列表、搜索、联系人详情和发起单聊入口 | 回归通讯录加载、空状态、搜索、详情脱敏、会话入口、好友关系失效和登录态过期 |
| 企业组织通讯录 | 新增组织部门树、部门成员、员工搜索、员工详情和组织联系人沟通入口 | 回归组织入口、部门树、成员列表、员工搜索、详情脱敏、发起沟通、无权限、空状态和登录态过期 |
| 好友管理 | 新增备注、标签、删除好友、拉黑和解除拉黑能力，会影响通讯录展示和消息发送权限 | 回归好友管理入口、备注展示、标签关联、删除好友、拉黑拦截、解除拉黑、历史消息只读和登录态过期 |
| 好友关系 | 好友消息依赖 Friendship 判断双方是否可通信 | 回归添加好友、同意申请、已是好友状态和非好友拦截 |
| 消息数据 | 新增并扩展 Conversation、Message、MessageAttachment 实体和消息接口 | 回归会话唯一性、多类型消息发送、消息列表展示、附件上传、无权访问和登录态过期 |
| 聊天框交互 | 新增消息右键菜单、剪贴板操作、转发和引用编辑状态 | 回归消息列表右键、输入框右键、复制/粘贴权限、转发目标权限和引用发送 |
| 消息撤回与删除 | 新增发送方限时撤回和当前用户个人视角删除，影响消息列表、会话摘要、搜索结果和已读回执展示 | 回归撤回入口、撤回超时、非发送方拦截、删除个人可见性、撤回占位、搜索过滤、会话摘要回退和登录态过期 |
| 语音消息 | 新增单聊和群聊语音录制、试听、发送和播放能力，影响消息类型、附件上传、会话摘要、搜索筛选和撤回/删除 | 回归麦克风权限、录制时长、试听取消、发送失败重试、播放权限、会话摘要、搜索类型筛选和撤回后不可播放 |
| 群聊 | 新增群聊、群成员、群消息和群管理操作，正式扩展 Conversation 的 group 类型 | 回归创建群聊、邀请成员、成员列表、群消息发送、退群、移除成员、解散群聊、非成员访问和登录态过期 |
| 群公告 | 新增群公告入口、最新公告、公告历史、群主发布编辑删除能力，依赖 Group 和 GroupMember 权限校验 | 回归群公告入口、最新公告展示、历史列表、发布编辑删除、普通成员越权、非成员访问、群解散和登录态过期 |
| 群文件 | 新增群文件入口、文件列表、上传、下载和删除能力，复用 MessageAttachment 安全校验 | 回归群文件入口、列表分页、上传进度、文件安全拦截、下载权限、上传者/群主删除、普通成员越权、群解散和登录态过期 |
| 共享协作文档 | 新增共享文档消息类型、逐人权限、内嵌在线 Office、保存回调和后台版本，并联动群成员变化 | 回归普通附件、单聊/群聊消息、WebSocket 去重、撤回/个人删除、群成员退出/移除/解散、对象存储与登录态 |
| 会话列表与消息通知 | 新增最近会话聚合、未读数、置顶、免打扰、删除会话列表项和通知偏好，影响主页面会话入口、单聊和群聊消息到达后的反馈 | 回归主页面会话列表加载、打开会话、未读数清零、置顶排序、免打扰抑制通知、删除会话恢复、通知权限和登录态过期 |
| 会话分组 | 新增用户私有会话分组、分组筛选、创建、重命名、删除和移动会话能力，影响主页面会话列表组织方式 | 回归分组入口、创建重命名删除、分组筛选、移动单聊/群聊、置顶排序、未读数、会话删除恢复、无权会话过滤和登录态过期 |
| 全局消息搜索 | 新增跨单聊和群聊的消息检索、筛选和跳转定位能力，依赖 Message、Conversation、GroupMember、Friendship 权限校验 | 回归搜索入口、关键词搜索、类型/时间筛选、无结果、分页、结果跳转、无权会话过滤和登录态过期 |
| 搜索历史 | 新增个人搜索历史保存、查看、复用、删除和清空能力，依赖全局消息搜索与 SearchHistory | 回归搜索提交后保存、历史去重、历史列表、复用搜索、删除单条、清空全部、越权拦截和登录态过期 |
| 搜索结果导出 | 新增搜索结果导出入口、字段选择、格式选择、导出反馈和权限保护，依赖全局消息搜索结果 | 回归导出入口、当前条件一致性、字段选择、格式选择、无结果、结果过多、无权消息过滤、撤回/删除过滤和登录态过期 |
| 消息已读回执 | 新增消息级已读状态、群聊已读统计和成员明细，依赖 Message、ConversationUserState、GroupMember 和 Friendship 权限校验 | 回归单聊已读/未读展示、群聊已读统计、已读成员明细、批量上报幂等、会话未读数同步、无权访问和登录态过期 |

---

## 15. PRD 使用说明

1. 开发登录注册、主页面、个人信息、添加好友、好友申请处理、通讯录、企业组织通讯录、好友管理、好友消息、群聊、群公告、群文件、会话列表与消息通知、会话分组、全局消息搜索、搜索历史、搜索结果导出、消息已读回执、消息撤回与删除或语音消息功能时，优先阅读本总览、[协同办公_PRD_登录注册.md](modules/协同办公_PRD_登录注册.md)、[协同办公_PRD_主页面.md](modules/协同办公_PRD_主页面.md)、[协同办公_PRD_个人信息.md](modules/协同办公_PRD_个人信息.md)、[协同办公_PRD_添加好友.md](modules/协同办公_PRD_添加好友.md)、[协同办公_PRD_好友申请处理.md](modules/协同办公_PRD_好友申请处理.md)、[协同办公_PRD_通讯录.md](modules/协同办公_PRD_通讯录.md)、[协同办公_PRD_企业组织通讯录.md](modules/协同办公_PRD_企业组织通讯录.md)、[协同办公_PRD_好友管理.md](modules/协同办公_PRD_好友管理.md)、[协同办公_PRD_好友消息.md](modules/协同办公_PRD_好友消息.md)、[协同办公_PRD_群聊.md](modules/协同办公_PRD_群聊.md)、[协同办公_PRD_群公告.md](modules/协同办公_PRD_群公告.md)、[协同办公_PRD_群文件.md](modules/协同办公_PRD_群文件.md)、[协同办公_PRD_会话列表与消息通知.md](modules/协同办公_PRD_会话列表与消息通知.md)、[协同办公_PRD_会话分组.md](modules/协同办公_PRD_会话分组.md)、[协同办公_PRD_全局消息搜索.md](modules/协同办公_PRD_全局消息搜索.md)、[协同办公_PRD_搜索历史.md](modules/协同办公_PRD_搜索历史.md)、[协同办公_PRD_搜索结果导出.md](modules/协同办公_PRD_搜索结果导出.md)、[协同办公_PRD_消息已读回执.md](modules/协同办公_PRD_消息已读回执.md)、[协同办公_PRD_消息撤回与删除.md](modules/协同办公_PRD_消息撤回与删除.md) 和 [协同办公_PRD_语音消息.md](modules/协同办公_PRD_语音消息.md)。
2. 执行 `prd-sdd-e2e-playwright-skill` 时，以对应模块的 `REQ-*`、`AC-*`、`TS-*` 作为追踪主线；好友申请处理使用 `REQUEST` 前缀，通讯录使用 `CONTACT` 前缀，企业组织通讯录使用 `ORG` 前缀，好友管理使用 `RELATION` 前缀，好友消息使用 `MESSAGE` 前缀，群聊使用 `GROUP` 前缀，群公告使用 `ANNOUNCE` 前缀，群文件使用 `GFILE` 前缀，会话列表与消息通知使用 `CONVERSATION` 前缀，会话分组使用 `CONVGROUP` 前缀，全局消息搜索使用 `SEARCH` 前缀，搜索历史使用 `SHISTORY` 前缀，搜索结果导出使用 `SEXPORT` 前缀，消息已读回执使用 `READ` 前缀，消息撤回与删除使用 `RECALL` 前缀，语音消息使用 `VOICE` 前缀。
3. 后续补充附件正文搜索时，新增独立模块 PRD 或在消息/搜索模块追加子能力，并只在总览中追加索引。
