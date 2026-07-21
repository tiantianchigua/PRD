# 协同办公移动端 PRD - Claw 助手

## 1. 模块信息与范围

| 项目 | 内容 |
|---|---|
| 模块前缀 | MOB-CLAW |
| 目标平台 | iOS、Android |
| 所属总览 | [协同办公_PRD_总览.md](../协同办公_PRD_总览.md) |
| 当前版本 | Mobile V1.1 |

首版采用 BYOK，默认支持 OpenAI、Anthropic、Google Gemini 和自定义 OpenAI-compatible 服务，完成模型配置、连接测试、文本提问与流式回答。不包含知识库、附件、联网搜索、工具调用、语音、图片、多助手和多端配置同步。

## 2. 用户流程

```text
Claw 空状态 -> 模型配置
-> 选择供应商，填写 API Key/模型；自定义服务填写 Base URL
-> 测试连接
-> 成功：安全保存并设为当前模型 -> 输入文本 -> 流式回答
-> 失败：保留输入并展示可诊断错误 -> 修改或重试
```

## 3. 功能需求

| 需求 ID | 状态 | 功能与结果 | 优先级及依据 |
|---|---|---|---|
| REQ-MOB-CLAW-001 | 已确认 | 用户可进入 Claw 并看到当前模型配置状态 | P0：入口 |
| REQ-MOB-CLAW-002 | 已确认 | 用户可新增、替换和删除供应商配置 | P0：配置闭环 |
| REQ-MOB-CLAW-003 | 已确认 | API Key 保存前必须测试连接，失败可修改重试 | P0：可用性 |
| REQ-MOB-CLAW-004 | 已确认 | API Key 使用平台安全存储，界面与日志不展示完整密钥 | P0：安全 |
| REQ-MOB-CLAW-005 | 已确认 | 用户可向当前模型发送纯文本并看到流式回答 | P0：核心价值 |
| REQ-MOB-CLAW-006 | 已确认 | 生成中可停止；失败可重试且不丢失用户问题 | P0：异常恢复 |
| REQ-MOB-CLAW-007 | 已确认 | 用户可新建并清空当前对话；历史仅本机保存 | P1：基础管理 |
| REQ-MOB-CLAW-008 | 已确认 | 切换模型后新消息使用新模型，既有消息不被改写 | P1：多模型使用 |

## 4. 页面与交互

- Claw 对话页：配置状态、模型标识、消息列表、输入框、发送/停止、新建对话入口。
- 模型配置页：供应商、API Key、模型、可选 Base URL、测试连接、保存和删除。
- 状态覆盖：未配置、测试中、连接成功、认证失败、限流、配额不足、模型不存在、网络失败、生成中、完成、停止、重试。
- 键盘/IME 弹出时输入框保持可见，长回答可滚动、选择和复制。

## 5. 配置、安全与生命周期规则

- API Key 必填，显示时仅保留末 4 位；不进入日志、埋点、剪贴板或普通偏好存储。
- iOS 使用 Keychain；Android 使用 Keystore 支持的加密存储。
- 自定义 Base URL 必须为 HTTPS；模型名称必填，可选择或手工输入。
- Key 默认只存当前设备，不上传业务服务端、不跨设备同步。
- 删除配置必须清除密钥；配置失效时阻止发送并引导重新配置。
- 切换模型只影响后续消息；清空对话需二次确认；大模型回答需展示供应商/模型标识。

## 6. 异常与边界

| 场景 | 期望结果 | 覆盖需求 |
|---|---|---|
| Key/模型/Base URL 为空或非法 | 阻止测试和保存，定位提示 | REQ-MOB-CLAW-002、003 |
| 认证失败、限流、配额不足、模型不存在 | 显示可诊断错误并允许修改重试 | REQ-MOB-CLAW-003 |
| 对话断网或供应商失败 | 保留问题和已有回答，允许重试 | REQ-MOB-CLAW-006 |
| 重复发送或重复重试 | 请求期间阻止重复提交 | REQ-MOB-CLAW-005、006 |
| 删除当前配置 | 确认后清除密钥并回到未配置状态 | REQ-MOB-CLAW-002、004 |
| App 重启/Android 进程重建 | 不暴露完整 Key，不重复发送请求 | REQ-MOB-CLAW-004～006 |

## 7. 验收标准

| AC ID | 关联需求 | 验收标准 |
|---|---|---|
| AC-MOB-CLAW-001 | REQ-MOB-CLAW-001 | Given 已登录 When 进入 Claw Then 展示空状态或当前配置状态 |
| AC-MOB-CLAW-002 | REQ-MOB-CLAW-002、003 | Given 合法配置 When 测试成功并保存 Then 成为当前模型 |
| AC-MOB-CLAW-003 | REQ-MOB-CLAW-003 | Given Key 错误、模型不存在或网络失败 When 测试 Then 保留输入并展示错误和重试 |
| AC-MOB-CLAW-004 | REQ-MOB-CLAW-004 | Given 已保存配置 When 重开 App Then 可使用且界面、普通存储和日志无完整 Key |
| AC-MOB-CLAW-005 | REQ-MOB-CLAW-005 | Given 配置有效 When 发送非空文本 Then 展示用户消息和流式回答 |
| AC-MOB-CLAW-006 | REQ-MOB-CLAW-006 | Given 正在生成 When 停止 Then 终止请求且保留已生成内容 |
| AC-MOB-CLAW-007 | REQ-MOB-CLAW-006 | Given 请求失败 When 重试 Then 使用原问题重新请求且不重复插入用户消息 |
| AC-MOB-CLAW-008 | REQ-MOB-CLAW-007、008 | Given 已有对话 When 新建对话或切换模型 Then 新状态生效且既有消息不改写 |

## 8. 测试关注点

| TS ID | 覆盖需求 | 场景 | 层级 |
|---|---|---|---|
| TS-MOB-CLAW-001 | REQ-MOB-CLAW-002～004 | 供应商配置、错误 Key、HTTPS、安全存储和删除 | 单元/集成/UI |
| TS-MOB-CLAW-002 | REQ-MOB-CLAW-005～008 | 流式回答、停止、重试、新建对话和切换模型 | 集成/UI/E2E |
| TS-MOB-CLAW-IOS-001 | 全部 | Keychain、Safe Area、键盘、VoiceOver、动态字体 | UI/安全/人工 |
| TS-MOB-CLAW-ANDROID-001 | 全部 | Keystore、备份排除、IME、TalkBack、进程重建 | UI/安全/人工 |
