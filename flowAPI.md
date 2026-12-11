# Flow2API 接口文档

本文档基于当前 `flow2api-main` 服务端代码整理，涵盖鉴权方式、OpenAI 兼容接口、Gemini 官方兼容接口、**Nano Banana 3（含 Thinking / 14 种比例 / 原生 2K / 8K 放大 / 局部编辑）**、**Flow 图层拆解 / 分层 SVG / 对象分割接口**，以及模型列表与参数解析规则。

---

## 1. 基础信息与鉴权

- **默认服务地址**：`http://<host>:8000`
- **管理后台**：`GET /manage` · **测试页面**：`GET /test` · **网页版 API 文档**：`GET /api-docs`
- **数据格式**：`application/json`（流式响应为 `text/event-stream`）

### 鉴权方式

以下三种方式任选其一，校验通过后均可访问 `/v1/*`、`/v1beta/*`、`/models*` 接口：

| 方式 | 位置 | 示例 |
| :--- | :--- | :--- |
| Bearer Token（推荐） | Request Header | `Authorization: Bearer <YOUR_API_KEY>` |
| Gemini Header | Request Header | `x-goog-api-key: <YOUR_API_KEY>` |
| Query 参数 | URL Query | `?key=<YOUR_API_KEY>` |

> 鉴权失败返回 `401 Unauthorized`（`{"detail": "Invalid API key"}`）。

---

## 2. 模型查询接口

- **OpenAI 模型列表**：`GET /v1/models`
- **简化模型别名列表**：`GET /v1/models/aliases`
- **Gemini 模型列表 / 详情**：`GET /v1beta/models`（或 `/models`）、`GET /v1beta/models/{model}`（或 `/models/{model}`）

---

## 3. OpenAI 兼容生成接口

### `POST /v1/chat/completions`

统一支持**文生图、图生图、局部编辑（`segmentEdits`）、分层 SVG、图像拆图层、对象分割、文生视频、图生视频（首尾帧/参考图）、视频续写**。

#### 请求体参数

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `model` | `string` | 是 | 模型名称或简化别名（见第 5 节） |
| `messages` | `array` | 否* | 对话消息数组，支持纯文本或 `[{type:"text"}, {type:"image_url"}]` |
| `contents` | `array` | 否* | 兼容 Gemini 原生 `contents` 格式（`messages` 与 `contents` 至少提供一项） |
| `stream` | `boolean` | 否 | 是否开启 SSE 流式输出，默认 `false` |
| `generationConfig` | `object` | 否 | Gemini 扩展参数：支持 `imageConfig.{aspectRatio, imageSize, segmentEdits}`、`thinkingConfig.thinkingLevel`、`responseMimeType` |
| `size` | `string` | 否 | OpenAI 兼容尺寸（如 `"1024x1792"`），可自动推导最接近的比例 |
| `quality` | `string` | 否 | OpenAI 兼容画质（`low`/`standard`→默认，`medium`→`2k`，`high`/`hd`/`ultra`→`4k`） |

> 注：`gemini-flow-segments`、`gemini-flow-layers` 以及带 `segmentEdits` + 输入图的局部编辑请求允许空 `prompt`。

#### 非流式响应 (`stream: false`)

- **图片 / SVG 生成**：`choices[0].message.content` 返回 `![Generated Image](https://...)`（SVG 为 `data:image/svg+xml;base64,...`）。
- **视频生成**：`choices[0].message.content` 返回 ```` ```html\n<video src='https://...' controls></video>\n``` ````。
- **拆图层 / 对象分割**：`choices[0].message.content` 返回 JSON 字符串（包含图层或分割对象信息）。

---

## 4. Gemini 官方兼容接口

- **非流式**：`POST /v1beta/models/{model}:generateContent`（或 `/models/{model}:generateContent`）
- **流式**：`POST /v1beta/models/{model}:streamGenerateContent`（或 `/models/{model}:streamGenerateContent`）

支持完整 `systemInstruction`、`contents[].parts[].{text, inlineData, fileData}`、`generationConfig.imageConfig.{aspectRatio, imageSize, segmentEdits}`、`generationConfig.thinkingConfig.thinkingLevel`、`generationConfig.responseMimeType`。

---

## 5. Nano Banana 3（图片模型与高级特性）

### 5.1 基础模型与别名

| 模型名 / 别名 | 说明 | 支持比例 | 支持分辨率 |
| :--- | :--- | :--- | :--- |
| `nano-banana-3` / `nano-banana-2.1` / `gemini-3.1-flash-image` | Nano Banana 3 / 2.1（BELUGA） | 全部 14 种 | `1k`(默认), `2k`, `4k`, `8k` |
| `nano-banana-pro` / `gemini-3.0-pro-image` | Nano Banana Pro（GEM_PIX_2） | 全部 14 种 | `1k`(默认), `2k`, `4k`, `8k` |
| `nano-banana-2-lite` / `gemini-3.1-flash-lite-image` | Nano Banana 2 Lite | 全部 14 种 | `1k`(默认), `2k`, `4k`, `8k` |
| `gemini-3.1-flash-image-thinking-low` | Thinking Low（`BELUGA_THINKING_LOW`） | 全部 14 种 | `1k`, `2k`, `4k`, `8k` |
| `gemini-3.1-flash-image-thinking-medium` | Thinking Medium（`BELUGA_THINKING_MED`） | 全部 14 种 | `1k`, `2k`, `4k`, `8k` |
| `gemini-3.1-flash-image-thinking-high` | Thinking High（`BELUGA_THINKING_HIGH`） | 全部 14 种 | `1k`, `2k`, `4k`, `8k` |

- **Thinking 参数**：除了直接选 `-thinking-{low|medium|high}` 模型外，也可以传 `nano-banana-3` 并配合 `generationConfig.thinkingConfig.thinkingLevel`（`"LOW"` / `"MEDIUM"` / `"HIGH"`）。
- **2K / 4K / 8K 放大策略**：
  - `2k`：Plus+ 账号且无 `segmentEdits` 时优先走原生 2K，失败或 Free 账号自动回退放大；
  - `4k`：走 4K 放大；
  - `8k`：走 8K 异步放大（需 Ultra `PAYGATE_TIER_TIER1P5` 账号）。

### 5.2 全部 14 种画面比例 (`aspectRatio`)

| `aspectRatio` | 内部后缀 | 说明 |
| :--- | :--- | :--- |
| `16:9` | `landscape` | 横屏（默认） |
| `9:16` | `portrait` | 竖屏 |
| `1:1` | `square` | 正方形 |
| `4:3` | `four-three` | 横屏 4:3 |
| `3:4` | `three-four` | 竖屏 3:4 |
| `2:3` | `two-three` | 竖屏 2:3 |
| `3:2` | `three-two` | 横屏 3:2 |
| `4:5` | `four-five` | 竖屏 4:5 |
| `5:4` | `five-four` | 横屏 5:4 |
| `21:9` | `ultrawide` | 超宽带鱼屏 21:9 |
| `1:4` | `one-four` | 超长竖图 1:4 |
| `4:1` | `four-one` | 超宽横幅 4:1 |
| `1:8` | `one-eight` | 极长竖图 1:8 |
| `8:1` | `eight-one` | 极宽横幅 8:1 |

### 5.3 局部编辑 (`segmentEdits`)

在 `generationConfig.imageConfig.segmentEdits` 中传入编辑指令数组，并附带输入图片即可执行局部编辑。

---

## 6. Flow 图层 / SVG / 分割 / 放大专用接口

可以通过 **两种方式** 调用 Flow 图层与分割能力：
1. **统一对话接口**（`/v1/chat/completions` 或 `:generateContent`）指定模型名：`gemini-flow-svg`、`gemini-flow-layers`、`gemini-flow-segments`；
2. **专用 REST 接口**（支持传 `mediaId` 或直接传 `image` Base64/URL，推荐程序化调用）：

### 6.1 对象分割（Object Segmentation）

- **接口**：`POST /v1/flow/images/segments`（对应模型 `gemini-flow-segments`）
- **请求体**：
```json
{
  "image": "data:image/png;base64,...",
  "mediaId": "可选：已有Flow mediaId（与image二选一）",
  "aspectRatio": "16:9"
}
```
- **返回**：`{ "mediaId": "...", ... }`（包含识别到的对象分割结果）。

### 6.2 图像拆图层（Decompose Image Layers）

- **接口**：`POST /v1/flow/images/decompose-layers`（对应模型 `gemini-flow-layers`）
- **请求体**：
```json
{
  "image": "data:image/png;base64,...",
  "mediaId": "可选：已有Flow mediaId（与image二选一）",
  "prompt": "可选：拆解引导提示词",
  "aspectRatio": "16:9"
}
```
- **返回**：`{ "mediaId": "...", ... }`（包含拆解后的各图层数据）。

### 6.3 分层 SVG 生成与查询（Layered SVG）

- **生成接口**：`POST /v1/flow/images/svg`（对应模型 `gemini-flow-svg`）
- **请求体**：
```json
{
  "prompt": "扁平矢量风格的科技感火箭图标，分层清晰",
  "aspectRatio": "1:1",
  "image": "可选：参考底图 Base64/URL",
  "mediaId": "可选：源图 mediaId",
  "referenceMediaIds": ["可选：参考 mediaId 列表"]
}
```
- **查询接口**：`GET /v1/flow/images/svg/{media_id}`（根据 `media_id` 拉取分层 SVG 结果）。

### 6.4 图片超分放大（2K / 4K / 8K）

- **接口**：`POST /v1/flow/images/upsample`
- **请求体**：
```json
{
  "mediaId": "已有 mediaId（与 image 二选一）",
  "image": "data:image/png;base64,...",
  "resolution": "4k",
  "aspectRatio": "16:9"
}
```
> `resolution` 支持 `"2k"`、`"4k"`、`"8k"`（其中 `8k` 需 Ultra 账号）。

---

## 7. 视频模型（Veo 3.1 / Omni 1.2 Flash）

- **Veo 3.1**：`veo-3.1-{lite|fast|quality}-{4,6,8}s-{landscape,portrait}`、I2V 首尾帧 `veo-3.1-{lite|fast|quality}-i2v-{4,6}s-{landscape,portrait}`、R2V 多图 `veo-3.1-{lite|fast}-r2v-8s-{landscape,portrait}`、Extend 续写 `veo-3.1-{lite|fast|quality}-extend-8s-{landscape,portrait}`。
- **Omni 1.2 Flash（`macaron_cookie`，支持 0–3 张参考图）**：
  - `omni-1.2-flash`（默认 8s 横屏）
  - 完整名：`omni-1.2-flash-{3..15}s-{landscape,portrait}`（3–10s 免费可用，11–15s 需 Plus+）
  - 原生续写：`omni-1.2-flash-extend-{3..10}s-{landscape,portrait}`（使用 `extend://<MEDIA_ID>`，自动绑定源账号与 `project_id`）

---

## 8. 调用示例

### Nano Banana 3（Thinking + 21:9 + 2K）

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer han1234" \
  -d '{
    "model": "nano-banana-3",
    "messages": [
      { "role": "user", "content": "赛博朋克雨夜高架桥，电影感光影" }
    ],
    "generationConfig": {
      "thinkingConfig": { "thinkingLevel": "MEDIUM" },
      "imageConfig": {
        "aspectRatio": "21:9",
        "imageSize": "2k"
      }
    },
    "stream": false
  }'
```

### 图像拆图层（专用接口）

```bash
curl -X POST http://127.0.0.1:8000/v1/flow/images/decompose-layers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer han1234" \
  -d '{
    "image": "data:image/png;base64,<BASE64>",
    "prompt": "拆分前景人物与背景建筑"
  }'
```
