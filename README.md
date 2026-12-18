# 悄悄聊天助手（qiaoqiao-chat-helper）

针对 **悄悄聊天** `https://www.qiaoqiao.chat/home`（兼容姊妹站 `mimiu.chat`）的油猴脚本（Tampermonkey）。

## 功能

### ① 自动匹配女生
- 开启后自动点击「开始聊天 / 重新匹配」。
- 每次匹配成功后读取对方性别（`contactInfo.gender`，1=男生，2=女生）：
  - 男生 → 自动断开当前对话（`match/disconnect`）并继续匹配；
  - 女生 → 立即停止自动匹配，控制面板提示「已匹配到女生 ✓」。
- 随时可在悬浮控制面板里启停；内置「开始/重匹配」「断开当前」手动按钮。
- 自动处理「匹配超时」「匹配不到合适的TA（会员推广）」等弹窗、等待云信 IM 重新连接等异常情况。

### ② AI 接管聊天
- 默认使用公益免费接口 `https://free-api.cnmwx.com/v1/completions`（无需 Key，自动屏蔽响应开头的公益站广告）。
- 支持添加多个 **OpenAI 兼容接口**（Base URL / API Key / 模型，自动补 `/chat/completions`；无 CORS 时自动回退 `GM_xmlhttpRequest`）。
- 自定义 **AI 人设**（System Prompt）。
- 对方来消息 → 触发一次 AI 请求 → 自动回复：
  - 回复按真人节奏拆成多条短消息（`|||` 分隔 + 句子兜底拆分），逐字写入站点 `contenteditable` 输入框并点击发送按钮真实发送；
  - 打字前调用站点自带的「正在输入」状态，条与条之间有随机停顿；
  - 每条不超过站点 100 字限制。
- **打断机制**：AI 生成中 / 分段发送中，若对方发来新消息，立即 `AbortController` 中断请求并停止剩余分段，把还没说完的内容作为「刚才被打断」提示，重新根据最新消息生成回复。
- **上下文管理**：
  - 按会话 ID 维护聊天记录，超长时自动调用 AI 压缩为「记忆摘要」并持久化；
  - 对方断开 / 换人匹配后，会话 ID 变化 → **自动清空旧上下文**，全新开始；
  - 面板可显示当前上下文条数/摘要状态，支持一键清空。

## 安装

1. 浏览器安装 [Tampermonkey](https://www.tampermonkey.net/)。
2. 打开下面的 Raw 链接，Tampermonkey 会自动弹出安装页：

```
https://raw.githubusercontent.com/Hiweny/qiaoqiao-chat-helper/main/qiaoqiao-helper.user.js
```

3. 登录 `https://www.qiaoqiao.chat/home`，页面右下角出现绿色「悄」悬浮球，点击展开控制面板。

> 更新脚本：Tampermonkey 会自动检查更新，也可以重新打开 Raw 链接覆盖安装。

## 使用说明

1. **自动匹配**：在面板打开「① 自动匹配女生」开关即可。匹配到女生后开关会自动关闭。
2. **AI 接管**：配置好接口/人设（默认公益接口可用），在聊天页面打开「② AI 接管聊天」开关。此后对方每发来消息都会自动回复。
3. 面板里的「用最新消息生成一条」可以手动触发一次回复方便测试；「清空上下文」清空当前会话记忆。
4. 支持切换多个 OpenAI 兼容接口：「+ 新增接口」→ 填写名称 / Base URL / 模型 / API Key →「测试连接」验证。

### 注意

- 站点带有反调试：**打开浏览器 DevTools 时会被站点跳转到 `https://httpstatus.io/403`**，正常使用时请关闭开发者工具。
- 站点限制单条消息最多 100 字，脚本已自动按 100 字硬切分。
- 本脚本仅用于个人学习与技术交流；自动化操作可能违反站点用户协议，请自行评估并遵守平台规则，理性使用。

## 更新日志

- **v1.0.1**：强化公益接口报错拦截——除“繁忙 503”外，覆盖【系统通知】/【系统提示】/系统通知：/限流/次数上限/额度不足/内容拦截/网关错误等全部报错文案；采用「清理前检测 → 清理后复检 → 分段过滤 → 发送前复检」四道防线，临时性错误自动重试 3 次，仍报错则放弃本次回复、绝不写入输入框发送；同时忽略历史消息里旧版本漏发的报错文本，避免污染上下文。
- **v1.0.0**：首个版本（自动匹配女生、AI 接管聊天、多消息分段节奏、打断重生成、上下文摘要、多 OpenAI 兼容接口）。

## 仓库结构

```
qiaoqiao-helper.user.js     # 油猴脚本（安装这个）
docs/api-research.md        # 站点接口 / DOM / 存储 / 匹配流程调研报告
README.md
LICENSE
```

## 技术要点

- 站点：Vue 3 + Pinia + Vant 4 + 网易云信 V2 NIM SDK；业务 API 统一为 `https://www.mimiu.chat/api/*`，请求头带 `TOKEN / USERNAME / CHANNEL: qq / VERSION: 130`。
- 消息发送链路：`.custom_rich_input` 设置 `innerText` 并派发 `input` 事件 → 点击 `button.send-button`（必要时回退 Pinia `send.sendTextMessage`）。
- 接收消息：配对 Pinia `chat.messageList` 与 DOM `.receiveMessageText` / `.sendMessageText` 节点，自动去重。
- 控制面板挂在独立 Shadow DOM 中，不受站点样式影响；设置保存在 `localStorage['qqh_settings_v1']`。

详细调研见 [`docs/api-research.md`](docs/api-research.md)。