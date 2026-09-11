# 调用 API

API Pool 对外提供 **OpenAI 兼容** 接口，同时也支持 **OpenAI Responses** 协议入口。

## 连接信息

| 项 | 值 |
|----|-----|
| Base URL | `http://<主机>:<端口>/v1` |
| API Key | 任意非空值（`sk-any`）；当前版本服务端不校验网关 Key |
| 模型（选择器） | 默认 `api-pool`；其他分组见 [分组与路由](分组与路由) |

## 接口清单

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/v1/chat/completions` | Chat Completions（OpenAI 兼容），支持流式与工具调用 |
| POST | `/v1/responses` | OpenAI Responses 协议入口（支持流式、工具、图片、json_schema、store） |
| GET | `/v1/models` | 列出全部组选择器 |
| GET | `/v1/responses/{id}` | 读取已存储的 Response |
| DELETE | `/v1/responses/{id}` | 删除已存储的 Response |

> 兼容别名：`/chat/completions`、`/responses`、`/models`（不带 `/v1` 前缀同样可用）。

### Responses 入口细节

- 入站协议与上游 `protocol` 解耦：目标端点可以是 `responses`、`openai` 或 `anthropic`，跨协议时由网关转换（含流式与工具调用）。
- `store: true` 时响应写入 `responses_store.db`，仅保留最近 **200** 条；默认不存储。
- `previous_response_id` 从存储中读取历史续写；ID 不存在时返回 `invalid_request_error`。

## 发起请求

```bash
curl http://<主机>:<端口>/v1/chat/completions \
  -H "Authorization: Bearer sk-any" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "api-pool",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": false
  }'
```

关键点：

- 客户端请求体里的 `model` 是**入口选择器**，由 API Pool 决定实际端点；转发给上游时使用该端点自己配置的 `model`；
- 响应中 `model` 字段是**实际命中的上游模型名**，可用于确认路由结果；
- 支持 `stream: true` 的 SSE 流式响应。

## 认证说明

**网关本身不做鉴权**：任何能访问端口的人都可以调用，管理面板同样无登录保护。

- 生产部署必须自行加一层认证或 IP 白名单（反向代理 / 防火墙），**不要直接暴露公网**；
- 管理面板中配置的 API Key 是**上游端点**的密钥，与客户端调用无关。

## 工具调用

- 支持 tools / tool_calls 声明与多轮工具结果回传；
- 跨协议切换（如 OpenAI → Anthropic）时自动转换工具历史；
- 若切换上游后工具调用报 400，可在目标端点配置 `tool_call_id_prefix` 修正 ID 格式。

## 图片输入

- 目标端点原生支持视觉（`is_vision=true`）时，图片直接透传；
- 目标端点不支持视觉时，图片由 `role: vision` 的**图片解析池**（全池唯一）转译为文本后再转发给目标端点；该池无可用成员时图片原样转发，不阻断请求。详见[分组与路由](分组与路由)。

## 请求体限制与上游差异

- 不要给混合池里的所有端点无条件注入某厂商专属参数（如 DeepSeek 的 `thinking`），非该厂商端点会返回 400；
- 厂商专属参数应配置在对应端点的 `extra_payload` 中，由 API Pool 只在转发到该端点时注入。

## 错误码

| 状态码 | 含义 |
|--------|------|
| `400` | 请求体非法，或上游返回 400（检查端点的 protocol / model / extra_payload 设置） |
| `401` / `403` | 上游 Key 无效、上游网关/WAF 拦截或上游校验客户端指纹（UA 不符）；后者在该端点配置 `client_profile` 伪装（若走了你自己的反代鉴权，也可能是网关层 Key 不匹配） |
| `404` | 路径不存在（Base URL 少了或重复了 `/v1`）或 Response 不存在 |
| `429` | 上游限流，进入冷却 |
| `500` | 池内所有端点均失败，`error.message` 中列出各端点错误 |

## 接入 Hermes（示例）

以 Hermes 为例，在 `config.yaml` 配置自定义 Provider 连接 API Pool：

```yaml
model:
  default: api-pool
  provider: custom:api-pool2
  base_url: http://192.168.5.6:5200/v1
  context_length: 1048576

custom_providers:
  - name: api-pool2
    base_url: http://192.168.5.6:5200/v1
    api_key: ${API_POOL2_API_KEY}
    model: api-pool
```

说明：

- `model.provider` 必须写成 `custom:<名称>` 形式并与 `custom_providers[].name` 对应；
- 走 Responses 入口（`POST /v1/responses`）时必须使用命名 provider 并显式声明协议，写在 `model` 段的 `api_mode` 会被静默忽略并回退到 `chat_completions`：

```yaml
model:
  provider: custom:api-pool2-responses

providers:
  api-pool2-responses:
    base_url: http://192.168.5.6:5200/v1
    api_key: ${API_POOL2_API_KEY}
    model: api-pool
    api_mode: codex_responses
```

- `model.context_length` 按池内可能命中的模型**最小上下文上限**填写（单位为 token，不是 `max_context_k` 的千 token）；
- 上游 Endpoint 的真实 Key 只在 API Pool 管理面板中配置，不写在 Hermes 侧。

## 相关

- 端点的字段与路由策略：[端点配置详解](端点配置详解)
- 健康状态如何影响路由：[健康检测与故障转移](健康检测与故障转移)
