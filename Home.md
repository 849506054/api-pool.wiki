# API Pool

轻量、零依赖的多模型 / 多协议 API 聚合网关。对外提供稳定的 OpenAI-compatible 入口（Chat Completions 与 Responses），对内按 Endpoint 配置做分组路由、协议转换、健康管理、故障转移和统计。

仓库：<https://github.com/849506054/api-pool>

## 核心概念

- **Endpoint** — 一个上游 API 账户/入口 + 路由策略配置。
- **分组** — 一组 Endpoint 的路由域，对外暴露一个**选择器**（客户端填写的模型名）。main 组固定为 `api-pool`，不特别分组的端点默认归入 main。
- **路由** — 组内按优先级选健康端点：可恢复错误重试 → 明确故障冷却 → 轮转下一个 → 全部失效时返回 500；子组端点全失效可回落 main 组。
- **协议** — 入站 `chat/completions` 与 `responses`；上游 Endpoint 可选 `openai` / `anthropic` / `responses`。

## 页面索引

| 页面 | 内容 |
|------|------|
| [快速开始](快速开始) | 部署、添加第一个端点、发起第一次调用 |
| [端点配置详解](端点配置详解) | 全部 Endpoint 字段、协议说明、状态徽章 |
| [分组与路由](分组与路由) | 分组类型、选择器、组内路由与回落 |
| [管理面板](管理面板) | 界面各区域与操作按钮 |
| [健康检测与故障转移](健康检测与故障转移) | 探针、冷却恢复、延迟回迁、手动切换 |
| [调用 API](调用API) | 接口清单、认证、工具调用、图片、错误码 |
| [部署与安全](部署与安全) | systemd、环境变量、数据文件、安全加固 |
| [服务端运行特性](服务端运行特性) | HTTP 层行为（协议版本、连接关闭）、并发模型（线程、backlog）、部署形态 |
| [FAQ 常见问题](FAQ常见问题) | 常见报错与排查 |

## 快速上手

```bash
git clone https://github.com/849506054/api-pool.git
cd api-pool
python api_pool_server.py
```

管理面板 <http://localhost:5100>（默认端口，可用 `API_POOL_PORT` 覆盖）。详见[快速开始](快速开始)。
