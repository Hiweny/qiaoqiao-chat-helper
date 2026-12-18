# 悄悄聊天（qiaoqiao.chat）接口与页面结构调研

> 调研时间：2026-12-19
> 目标站点：`https://www.qiaoqiao.chat/home`（同源姊妹站 `https://www.mimiu.chat`，代码同构，仅品牌配置与 localStorage 前缀不同）
> 所有结论来自对站点前端 bundle（`app.a1487006.js`、`827.29e4f87d.js`、`818.37a41cbd.js` 等）的静态分析，以及登录后的真实浏览器抓包/实测。

---

## 1. 站点形态

- Vue 3 SPA + Vant 4 + Pinia + Vue Router（history 模式）。
- 路由：`/home`、`/chat`、`/bottle-conversation`、`/bottle` 等。
- 页面加载：
  - `/jquery.min.js`、`/warp_drive.min.js`
  - `/js/chunk-vant.fe893f5a.js`、`/js/956.440fda2c.js`、`/js/app.a1487006.js`
  - `/chat` 页懒加载 chunk：`827.29e4f87d.js`（含 chatPage/chatInput/chatFooter 组件）
  - 反调试库懒加载 chunk：`818.37a41cbd.js`（disable-devtool）
- 实时消息使用 **网易云信 V2 NIM SDK**（`V2NIMLoginService` / `V2NIMMessageService` / `V2NIMNotificationService`）。
  - appkey：`38fb9a8f641c247d5e887f94eba2e6d4`（前端公开）
  - 初始化：`enableV2CloudConversation: true, apiVersion: 'v2'`
  - 登录：`V2NIMLoginService.login(imId, imToken, { forceMode: true, retryCount: 3, authType: 0 })`

### 域名与 localStorage 前缀

| 站点 | host | CHANNEL | localStorage 前缀 |
|---|---|---|---|
| 悄悄 | `https://www.qiaoqiao.chat` | `qq` | `qc.` |
| 迷迷 | `https://www.mimiu.chat` | `mm` | `mm.` |

所有业务 HTTP 接口统一发往 **`https://www.mimiu.chat/api/`**（即使是 qiaoqiao 站点）。

---

## 2. HTTP API

### 2.1 公共请求格式

```
POST https://www.mimiu.chat/api/{path}
Accept: application/json
Content-Type: application/json
CHANNEL: qq | mm
VERSION: 130
TOKEN: <登录返回的 token>
USERNAME: <登录返回的 username>
```

响应统一为：

```json
{ "code": 0, "msg": "访问成功!", "content": { ... } }
```

常见错误码（前端处理逻辑）：

| code | 含义 |
|---|---|
| 0 | 成功 |
| 40001 | 未登录 / 需要登录（前端弹登录框） |
| 40002 | 登录过期 |
| 40003 | 登录状态异常 |
| 60777 / 70002 / 41555 / 41666 | 各类业务/封禁提示 |

### 2.2 登录相关

#### 发送短信验证码

```
POST /api/login/send/sms
Body: { "type": 1, "mobile": "185xxxxxxxx" }
→ { "code": 0, "msg": "访问成功!" }
```

#### 短信验证码登录（验证码为 4 位）

```
POST /api/login/sms
Body: { "mobile": "185xxxxxxxx", "smsCode": "5352" }

→ {
  "code": 0,
  "msg": "访问成功!",
  "content": {
    "userId": "227030",
    "username": "185xxxxxxxx",
    "token": "mux3Be5pFYO2...",
    "imToken": "0f31861253ee..."
  }
}
```

另有：

- `POST /api/login/password` `{ username, password(AES 加密) }`
- `GET /api/login/url/{third}` 第三方登录（QQ / 抖音）

#### 登录成功后写入 localStorage（以 qc. 为例）

| key | 值 | 说明 |
|---|---|---|
| `qc.username` | 字符串 | 登录返回 username |
| `qc.token` | 字符串 | 登录返回 token |
| `qc.sid` | 字符串 | 登录返回 userId（拼成 IM id：`q_<sid>`） |
| `qc.login_code` | 字符串 | 登录返回 imToken（云信登录 token） |

> 实测：写入以上 4 个 key 后刷新页面即处于已登录状态；随后前端会用 `q_<sid>` + `qc.login_code` 登录云信。若 IM token 过期，会调用 `POST /api/user/im/token` 刷新。

#### 获取用户信息 / IM 信息

```
POST /api/user/get/info     → content: { vip, fromType, bottleVip, vipExpireTime, nation, province, city }
POST /api/user/map          → content: { nation, province, city }
POST /api/user/im/token     → content: { imId, imToken }
```

### 2.3 匹配相关

#### 开始匹配

```
POST /api/match/start
Body: {
  "gender": 1,                 // 自己的性别（1=男 2=女）
  "age": 1,                    // 年龄段（1=18-22岁 2=22-26岁 3=26岁以上）
  "tags": [],
  "hideLocation": false,
  "hideVipTag": false,
  "openBan": false,
  "filterGender": 0,           // 0不限 1男 2女（会员筛选）
  "filterLocation": 0,
  "filterAge": 0
}
→ { "code": 0, "msg": "访问成功!", ... }
```

调用成功后前端进入 `matching=true`，显示 "正在匹配中..." 并启动 30 秒超时计时（超时弹「匹配超时」→ 刷新页面）。

匹配成功后，服务端通过 **云信自定义通知**（`messageType=100`, `subType=100` `conversation_matched`）推给前端，通知体包含 `conversationInfo` 与 `contactInfo`，前端随后：

1. `chat.connectConversation(conversationInfo)` → 写入 `qc.conversationInfo`
2. `chat.refreshContactInfo(contactInfo)` → 写入 `qc.contactInfo`
3. `chat.clearMessageList()` → `qc.messageList=[]`
4. 路由跳转到 `/chat`

> 实测从点击「开始聊天」到进入 `/chat` 通常 < 1 秒。

#### 断开匹配（结束对话）

```
POST /api/match/disconnect
Body: {
  "disconnectId": "q_227030",   // 自己（q_<sid>）
  "notifyId": "q_226874",       // 对方 imId（contactInfo.imId）
  "chatLength": 3               // 当前消息条数
}
```

前端 `disconnectMatch` 动作：先弹确认框「确定断开连接吗?」，确认后：

1. `chat.disconnectConversation(自己的 imId)` → 本地 `conversationInfo.connect=false, disconnectId=自己`
2. 调用上面的 `match/disconnect` 接口
3. 界面变为「对方离开了聊天」/「你离开了聊天」，底部按钮变为「重新匹配」

> 实测：用同样参数直接请求该接口 + 把本地 store 设为断开状态，效果与点击确认一致；随后调用 `match/start` 即可开始下一次匹配。

#### 数据存储结构

`qc.conversationInfo` 示例：

```json
{
  "auto": false,
  "connect": true,
  "connectTime": 1797611161311,
  "diffGender": true,
  "fromId": "q_227030",
  "id": "q_227030|1|q_219714",
  "toId": "q_219714"
}
```

断开后新增：`"disconnectId": "q_219714", "disconnectTime": 1797611143757, "connect": false`。

`qc.contactInfo` 示例（**性别字段**：`1=男生`，`2=女生`）：

```json
{
  "address": "江苏省",
  "age": 1,
  "gender": 2,
  "imId": "q_219714",
  "openBan": false,
  "tags": [],
  "vip": false
}
```

> 匹配女生逻辑就靠 `contactInfo.gender === 2`（DOM 的 `.user-info` 也会显示「男生 / 女生 / 未知」作为兜底）。

### 2.4 其他接口（调研时见到，非本脚本必需）

- `POST /api/broadcast/swiper/list` 在线广播轮播
- `POST /api/bottle/conversation` 漂流瓶会话列表
- `POST /api/file/signature` + OSS 直传（图片/语音/视频加密上传）
- `POST /api/user/check/chat/vip`、`/api/system/pay/type` 等会员/支付接口
- `POST /api/customer/auto` 自动回复上报（仅 `conversationInfo.auto=true` 时触发）

---

## 3. 页面 DOM 结构（/chat）

### 3.1 聊天消息

| 内容 | 选择器 / 特征 |
|---|---|
| 消息滚动容器 | `#chatLayout` 内 `div[style*="overflow-y: auto"]` |
| **自己发送的文本** | `.sendMessageText` |
| **对方发来的文本** | `.receiveMessageText` |
| 对方信息卡（性别/年龄/地区） | `.user-info`（文本含「男生 / 女生 / 未知」） |
| 断开提示 | `.chatTip`（「你离开了聊天 / 对方离开了聊天」） |
| 输入框 | `.custom_rich_input[contenteditable="true"]`（`innerText`，Vue 监听 `input` 事件） |
| 发送按钮 | `button.send-button`（仅输入框有非空文本时出现，文本「发送」） |
| 输入为空时的按钮 | `.stayText`（「留步」） |
| 底部操作图标 | `.action-button` 共 5 个（依次：语音、图片、骰子、话题、**断开连接**，最后一个为断开） |
| 确认弹窗 | `.van-dialog`，确认按钮 `.van-dialog__confirm` |
| 首页开始按钮 | `button` 文本为「开始聊天」 |
| 断开后的重匹按钮 | `button` 文本为「重新匹配」 |

### 3.2 消息列表数据结构（`qc.messageList` / Pinia `chat.messageList`）

文本消息示例（**接收方视角**）：

```json
{
  "conversationType": 1,
  "receiverId": "q_227030",
  "senderId": "q_219714",
  "createTime": 1797611186340,
  "messageType": 100,
  "attachment": { "raw": "{\"messageType\":1,\"body\":\"<AES 加密串>\"}" },
  "messageClientId": "dd12c190fc89b360c1caac386ee63ee5",
  "messageServerId": "20119614051526",
  "subType": 1,
  "isSelf": false,
  "conversationId": "q_227030|1|q_219714"
}
```

- `messageType`：100 = 云信自定义消息
- `subType`：`1 文本 | 2 图片 | 3 视频 | 4 语音 | 5 骰子 | 6 话题 | 100 匹配成功 | 102 会话断开 | 201 封禁状态 | 301 正在输入 | 302 撤回 | 900 禁言 | 901 封禁 | 1000 自定义`
- 文本正文在 `attachment.raw.body` 中是加密串（前端用云信解密后渲染到 DOM）。
- **读取对方文本最稳妥的方式**：按 `messageList` 顺序与 DOM 中 `.receiveMessageText` / `.sendMessageText` 节点一一配对（Vue `v-for` 顺序一致）。
- 自己发文本的调用链：输入框 `input` 事件 → Pinia `send.inputText` → 点击 `button.send-button` → `send.sendTextMessage(text)` → `V2NIMMessageService.sendMessage()`。
- 站点限制：**单条文本最长 100 字符**（超出会 toast「不能超过100个字符」）；输入框 `typingText()` 会发送 `subType=301` 的「正在输入」自定义通知给对面。

### 3.3 可用的前端状态入口（页面上下文）

```js
const app = document.querySelector('#app').__vue_app__;
const pinia = app.config.globalProperties.$pinia;
pinia._s.get('chat').contactInfo      // { gender, imId, age, ... }
pinia._s.get('chat').conversationInfo // { id, connect, ... }
pinia._s.get('chat').messageList      // 消息数组
pinia._s.get('chat').disconnectConversation(selfImId)
pinia._s.get('send').inputText
pinia._s.get('send').sendTextMessage(text)
pinia._s.get('send').typingText()
pinia._s.get('match').matching
pinia._s.get('match').startMatch()    // 内部走年龄校验 + checkStatus + POST match/start
pinia._s.get('system').imLoginStatus  // 1 = 云信已登录
```

---

## 4. 反调试行为（需要注意）

站点打包了 `disable-devtool`（chunk `818.37a41cbd.js`）：

```js
onDevtoolOpen() { location.href = "https://httpstatus.io/403" }
```

- 触发的检测类型里包含 **Performance（type=6）**：通过 `console.table` 打印大对象数组计时来猜测 DevTools 是否打开（自动化环境/控制台被接管时也可能误判）。
- 一旦判定打开，页面直接跳转到 `https://httpstatus.io/403`。
- **使用建议**：正常使用脚本时不要打开浏览器开发者工具（DevTools），否则会被站点反调试跳转。这是站点自身行为，与脚本无关。

---

## 5. 默认公益 AI 接口

用户提供的默认接口：

```
POST https://free-api.cnmwx.com/v1/completions
Content-Type: application/json
Body: { "prompt": "你的问题" }
```

实测行为（2026-12-19）：

- 响应不是标准 SSE，而是 **HTTP chunked 纯文本流**（`content-type: text/plain;charset=UTF-8`），逐字/chunk 返回，前端按 `response.body.getReader()` + `TextDecoder` 读取即可。
- **响应开头固定带广告**（含 `<br/>`）：

```
欢迎使用 公益站! 站长合作邮箱：wxgpt@qq.com<br/>

你好！很高兴见到你，请问有什么我可以帮你的吗？
```

- 已有 CORS：`access-control-allow-origin: *`、允许 `POST` 与 `Content-Type, Authorization`，浏览器可直接 `fetch`。
- 脚本中的 `filterAd()` 会过滤：
  - `欢迎使用 公益站! 站长合作邮箱：wxgpt@qq.com<br/>`
  - `公益站...站长合作邮箱...`
  - `wxgpt@qq.com` 相关行、`http://wxgpt.qq.com`、`<br/>` 等。

OpenAI 兼容接口请求格式（脚本支持）：

```
POST {baseUrl}/chat/completions
Authorization: Bearer {apiKey}
Body: { model, messages: [{role, content}...], stream: true, temperature: 0.9 }
```

- 同时兼容 `baseUrl` 填 `https://host/v1`、`https://host/v1/chat/completions` 或 `https://host`（自动补 `/v1/chat/completions`）。
- 若目标接口无 CORS，会回退走 Tampermonkey 的 `GM_xmlhttpRequest`（`@connect *`）。

---

## 6. 实测验证记录

- 手机号登录：`login/send/sms` → `login/sms` 成功，写入 localStorage 后 `/home` 显示已登录（`185****2731`）。
- 点击「开始聊天」→ 匹配成功进入 `/chat`，`contactInfo` 为 `gender:1` 的男生（对方 1.4s 后离开）；点击「重新匹配」→ 匹配到 `gender:2` 的女生（江苏省）。
- 通过脚本设置 `.custom_rich_input.innerText='你好呀'` 并派发 `input` 事件 → `button.send-button` 出现 → 点击发送成功（`.sendMessageText` 渲染，`messageList` 新增一条 `isSelf:true`）。
- 对方回复「哈喽」→ `.receiveMessageText` 渲染，`messageList` 新增 `isSelf:false, subType:1`。
- 断开/重匹、匹配到男生自动跳过等流程见仓库 README 使用说明。