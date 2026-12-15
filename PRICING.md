# 模型价格

本文档记录网关当前可用模型的价格、上下文长度和输出上限。

## 数据来源

- 数据取自本机 OpenCode 的 `opencode models fordllm --verbose`，核对日期为 2026-12-15。
- 网关的 `GET /v1/models` 和 `GET /v1/models/:model` 会向 OpenCode server 实时读取同一份数据，缓存 60 秒，字段为 `pricing`、`context_window`、`max_output_tokens`。接口返回的数值比本文档新。
- 价格数值是 OpenCode 原样给出的，来源没有标注币种和计费单位。OpenCode 的价格字段通常按"美元 / 百万 token"，这只是惯例，没有被来源确认，使用前请自行核实。
- 所有模型的缓存读写价格（`cache_read`、`cache_write`）均为 0。
- on-prem 模型的价格为 0，只代表配置里没有填单价，不代表公司内部没有成本。

## 按价格排序

| 模型 ID | 真实名称 | 输入价 | 输出价 | 上下文 | 最大输出 | 图片输入 |
|---|---|---|---|---|---|---|
| `deepseek` | deepseekv41-flash [on-prem] | 0 | 0 | 524,288 | 256,000 | 支持 |
| `glm` | glm-5-3 [on-prem] | 0 | 0 | 524,288 | 128,000 | 不支持 |
| `glm-flash` | glm-5-3-flash [on-prem] | 0 | 0 | 524,288 | 128,000 | 支持 |
| `meta-latest` | muse-spark-open-816b [on-prem] | 0 | 0 | 524,288 | 128,000 | 支持 |
| `mistral-latest` | mistral-large-4 [on-prem] | 0 | 0 | 524,288 | 128,000 | 支持 |
| `qwen-latest` | qwen4-35b-a3b [on-prem] | 0 | 0 | 512,000 | 262,144 | 支持 |
| `gpt-luna` | gpt-6-luna | 0.1 | 0.5 | 1,050,000 | 128,000 | 支持 |
| `claude-haiku-latest` | claude-haiku-5-5 | 0.1 | 0.5 | 1,000,000 | 128,000 | 支持 |
| `gemini-flash-lite-latest` | gemini-3.5-flash-lite | 0.3 | 2.5 | 1,048,576 | 65,536 | 支持 |
| `gemini-flash-latest` | gemini-3.8-flash | 0.75 | 3.75 | 1,048,576 | 65,536 | 支持 |
| `gpt-terra` | gpt-6.1-terra | 1 | 5 | 1,050,000 | 128,000 | 支持 |
| `claude-sonnet-latest` | claude-sonnet-5-5 | 2 | 10 | 1,000,000 | 128,000 | 支持 |
| `gpt-sol` | gpt-6.2-sol | 2 | 10 | 1,050,000 | 128,000 | 支持 |
| `gemini-pro-latest` | gemini-4-neon | 3 | 15 | 1,048,576 | 1,048,576 | 支持 |
| `fordllm-claude-latest` | claude-opus-5-5 | 4 | 20 | 1,000,000 | 128,000 | 支持 |

所有模型都支持推理和工具调用，输出都只有文本。

## 不可用的模型

下面的模型已不可用，没有价格数据。它们仍保留在 `/v1/models` 中，带有 `status: "unavailable"`，调用时返回 `model_not_found`。

`gpt-5`、`gpt-5-mini`、`gpt-5-nano`、`gemma`

## 选型参考

这些建议只根据价格和参数判断，没有做过质量对比测试。

- 免费：`deepseek` 的上下文和最大输出都最大，适合长文本和 deep research。
- 付费里最便宜：`gpt-luna` 和 `claude-haiku-latest`，价格相同。
- 想接近原来的 `gpt-5-nano`：`gpt-luna`，同为 GPT 系列，也不支持 `temperature` 参数。

## 查询接口

```text
GET /v1/models
GET /v1/models/:model
```

返回示例（`gpt-luna`）：

```json
{
  "id": "gpt-luna",
  "name": "gpt-6-luna",
  "pricing": { "input": 0.1, "output": 0.5, "cache_read": 0, "cache_write": 0 },
  "context_window": 1050000,
  "max_output_tokens": 128000
}
```

## 更新方法

模型或价格变动后，运行 `opencode models fordllm --verbose` 对照本文档。网关接口会自动同步 OpenCode 的数据，本文档需要手动更新。
