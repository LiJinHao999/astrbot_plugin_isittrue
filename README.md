# astrbot_plugin_isittrue（是真的吗）

![logo](logo.png)

群聊事实核查小工具。@机器人说出你想核实的事情，或**引用一条消息**（支持文本 / 图片 / 合并转发），AI 自动判断真假，返回 `✅ 真的喵` / `❌ 假的喵` / `⚠️ 布吉岛` + 中文解释。

移植自 [@渔火](https://github.com/yhArcadia) 的 `is-it-true.js`。默认复用 AstrBot 已配置模型，无需额外 API Key；也可切换为自定义 OpenAI-compatible API。

本仓库基于上游 [konley/astrbot_plugin_isittrue](https://github.com/konley/astrbot_plugin_isittrue) v1.6.1 维护，在其之上集成了自定义 LLM 接入与本 README「更新日志」中列出的改动。

## 相对上游原仓库的改进

本仓库以 [konley/astrbot_plugin_isittrue](https://github.com/konley/astrbot_plugin_isittrue) **v1.6.1** 为基线，以下为相对上游新增或调整的能力；逐版本细节见文末「更新日志」。

**模型接入**

- 新增 `llm_source`：在 AstrBot 已配置模型（`astrbot_provider`）与自定义 OpenAI 兼容 API（`custom_api`）之间切换。
- 自定义 API 支持 `custom_base_url` / `custom_api_key` / `custom_model` / `custom_api_timeout`，文本与 `image_url` 多模态；本地路径、`file://`、`base64://` 图片统一转成 `data:image/...;base64,...`，修复自定义端点下的 `invalid_image`。
- `provider_id` 改为 AstrBot 原生模型选择器；`provider_fallbacks` 仅在 AstrBot 模式生效，自定义模式不会把请求转给其它服务。
- 可选 `test_llm_on_startup`：加载/重载时真实发一次最小请求检查连通性，失败只写日志、不阻止加载。
- 系统提示词额外注入本次核查的本地时间戳，约束时效事实判断。

**联网搜索**

- 新增 `grok_search` 渠道（移植 GrokSearch-rs 思路）：请求携带 `web_search` / `x_search` 工具，一次调用同时返回答案正文与来源。
- 支持 `responses`（xAI 原生）与 `chat_completions`（OpenAI 兼容网关）两种传输；来源解析兼容 `output_text`、annotations、citations 等多种字段，并以正文 `[[n]](url)` 兜底，按 URL 去重；独立 `grok_search_timeout`；未配置 Key 自动跳过，`auto` 模式排在最后兜底。

**判定结果呈现**

- 分块输出：`true` / `false` 返回「📌 核查结果 + 😏 锐评调侃」，`unknown` 返回「📝 未判定原因 + 😏 锐评调侃」——先说清为什么判不了（信息不足、涉及私人信息、说法主观、资料矛盾），再调侃；`enable_roast` 关闭（默认）或 `unknown_roast_prompt` 留空即回到「判定 + 核查解释」样式，模型未按格式输出时也自动回退旧样式。
- 新增 `reply_quote_mode`（`quote` / `at` / `none`）：默认引用触发消息，拿不到消息 ID 时退回 @ 提问者；回复不再附加「来源：<模型名>」，模型名仅写日志。
- 新增贴表情提示（移植 astrbot_plugin_iamthinking）：开始核查贴「处理中」表情，结束按 true / false / unknown / 失败换贴对应表情；仅 aiocqhttp 生效，其它平台自动跳过。
- 判定解析增强：无首行判定词时，从回复前几行和核查块中识别信号，多个信号按出现位置取最早，避免解释文字把判定带偏。

**工程**

- 新增 `tests/test_custom_llm.py`、`tests/test_grok_search.py`。
- `metadata.yaml` 更新为本仓库地址与版本号。

## 触发方式

插件按以下优先级判断是否触发（命中即停）。触发词由 `trigger_phrases` 配置，默认是 `真的吗`：

| # | 触发路径 | 条件 | 受开关控制 | 核查对象 |
|---|---------|------|-----------|---------|
| 1 | **@机器人 + 触发词** | 消息 @ 了机器人 **且** 文本命中触发词 | 否（始终生效） | 引用消息（若有），否则去掉 @ 和触发词后的本句 |
| 2 | **引用 + 触发词** | 引用了一条消息，且本句文本命中触发词 | 否（始终生效） | 被引用的原消息；本句剩余文字作为「用户补充」 |
| 3 | **结尾监听** | 本句以任一触发词结尾，兼容 `？` / `?` | `listen_suffix`（默认关） | 本句去掉结尾触发词后的内容 |
| 4 | **开头监听** | 本句以任一触发词开头 | `listen_prefix`（默认关） | 本句去掉开头触发词后的内容 |

说明：
- **仅 @机器人但不带触发词不会触发**（如 `@机器人 实时金价` 会被忽略），避免拦截无关消息。
- 提取内容时**优先取引用 / 合并转发**；即使用路径 1/3/4，只要附带了引用，核查的就是引用内容，本句可写补充说明（例如「重点看第三条」）。
- 英文触发词按边界匹配，避免 `true` 误伤 `trust` 这类子串。
- 支持文本与图片（图片需 Provider 支持多模态，且 `enable_vision` 开启）。
- 命中后统一流程：冷却检测 → 提取内容 →（可选）联网搜索 → 调用 Provider → 返回判定 + 中文解释。

### 判定结果

模型首行返回 `true` / `false` / `unknown`（也兼容部分中文写法），插件展示判定和解释，并按 `reply_quote_mode` 指代被核查的消息：默认引用触发它的那条消息（拿不到消息 ID 时自动退回 @ 提问者），群里不会分不清在核哪条。

| 模型输出 | 默认展示 | 含义 |
|---------|---------|------|
| `true` | `✅ 真的喵` | 内容属实 |
| `false` | `❌ 假的喵` | 内容不实 |
| `unknown` | `⚠️ 布吉岛` | 无法核实（纯口味 / 私人生活 / 缺关键要素 / 图看不清） |

展示文案可通过 `true_label` / `false_label` / `unknown_label` 自定义。

输出按判定分块，`true` / `false` 出「核查结果 + 锐评调侃」两块，`unknown` 只出调侃一块（不再显示核查解释）。`enable_roast` 关闭（默认）或把 `unknown_roast_prompt` 留空则回到「判定 + 核查解释」的老样式。

```
✅ 真的喵

📌 核查结果
官方公告已确认这条消息属实，原文里的时间和价格都对得上。

😏 锐评调侃
这波居然是真的，可惜截图里的时间戳已经过期三天。
```

```
⚠️ 布吉岛

😏 锐评调侃
这问题问得像在给数学定理投票，可惜连题干都没写完。
```

### 示例

- `@机器人 太阳从西边升起真的吗`
- 引用一条消息，回复：`真的吗` / `这真的吗？` / `真的吗 重点看第三条`
- （开启结尾监听）`地球是平的真的吗？`
- （开启开头监听）`真的吗 地球是平的`
- （自定义 `trigger_phrases=["求证"]` 并开启结尾监听）`今天停课求证？`

## 配置项

| 字段 | 说明 | 默认 |
|------|------|------|
| `cooldown` | 用户冷却时间（秒），按 user_id 分别计时 | 10 |
| `max_concurrent` | 同时进行的核查数上限（1-10），超出的请求排队 | 2 |
| `total_timeout` | 单次核查总超时（秒，只算核查本身、不含排队），到点中止并提示；搜索渠道回退是串行的，Grok 用尽后还会依次试 Tavily（多 Key）/博查/百度/Brave/Firecrawl/AnySearch，2 条 query 现实上界可达 1300 秒以上，可按需调大 | 900 |
| `check_cache_ttl` | 重复请求缓存时长（秒）：同一引用消息 / 同一内容在该时间内重复触发直接复用上次结论；0=关闭 | 300 |
| `trigger_phrases` | 检测触发词列表，可在 WebUI 每行添加一个 | `["真的吗"]` |
| `listen_suffix` | 监听触发词结尾的消息（无需 @） | false |
| `listen_prefix` | 监听触发词开头的消息（无需 @） | false |
| `group_blacklist` | 群黑名单（填群号） | `[]` |
| `llm_source` | LLM 来源：AstrBot 已配置模型 / 自定义 OpenAI 兼容 API | `astrbot_provider` |
| `provider_id` | 从 WebUI 选择事实核查模型；**留空=当前默认 Provider** | `""` |
| `provider_fallbacks` | AstrBot 模式的模型回退链；主模型失败后按顺序尝试 | `[]` |
| `custom_base_url` | 自定义 API Base URL，通常以 `/v1` 结尾 | `https://api.openai.com/v1` |
| `custom_api_key` | 自定义 API Key；无鉴权的本地服务可留空 | `""` |
| `custom_model` | 自定义接口实际接受的模型名称 | `""` |
| `custom_api_timeout` | 自定义 API 请求超时（秒） | 60 |
| `test_llm_on_startup` | 加载/重载插件时发送一次最小请求测试连通性 | false |
| `enable_vision` | 是否启用图片分析（需多模态） | true |
| `enable_web_search` | 启用联网搜索增强（见下） | **false** |
| `search_timeout` | 联网搜索超时（秒） | 30 |
| `grok_search_base_url` | Grok 搜索端点根地址（可带 `/responses` 或 `/chat/completions`） | `https://api.x.ai/v1` |
| `grok_search_api_key` | Grok 搜索 Key（Bearer）；留空则该渠道跳过 | `""` |
| `grok_search_model` | 网关上的带搜索模型名 | `grok-4-fast` |
| `grok_search_transport` | Grok 搜索协议：`responses` / `chat_completions` | `responses` |
| `grok_search_web_search` / `grok_search_x_search` | 请求里是否带 `web_search` / `x_search` 工具 | true / false |
| `grok_search_timeout` | Grok 单次请求超时（秒，下限 10，上限 120） | 120 |
| `grok_search_retries` | Grok 首次之外的重试次数（0-5）；仅对超时/网络异常/5xx 与 408/429/432 重试，其它 4xx（含 401/403、404）直接放弃 | 2 |
| `grok_search_fallback` | Grok 重试用尽仍无结果时回退其它搜索渠道（如 tavily）；`auto` 模式无需开启 | true |
| `grok_search_system_prompt` | Grok 搜索系统提示词 | 见默认值 |
| `max_content_chars` | 待核文本最大字符数（超长截断） | 2500 |
| `max_search_chars` | 搜索资料写入 prompt 的上限 | 2000 |
| `show_sources` | 在判定结果末尾附「📚 参考来源」，从本次搜索信源里按可信度排序（官方/学术 → 权威媒体 → 主流门户 → 社交）选取；关闭则只保留模型正文 | true |
| `max_sources` | 末尾最多展示几条参考来源（1-10） | 5 |
| `max_forward_depth` | 合并转发最大嵌套层数（硬上限 8） | 4 |
| `max_forward_nodes` | 合并转发最大节点数（硬上限 100） | 40 |
| `max_forward_fetch` | 远程 get_forward_msg 次数（硬上限 20，含嵌套；重复 id 跳过） | 8 |
| `max_forward_images` | 合并转发最多提取图片数（硬上限 20） | 8 |
| `true_label` / `false_label` / `unknown_label` | 三态展示文案 | 真的喵 / 假的喵 / 布吉岛 |
| `enable_roast` | 锐评总开关：开启后在核查结论后追加「😏 锐评调侃」；关闭则只显示核查结果 / 未判定原因，锐评提示词不生效 | false |
| `unknown_roast_prompt` | 核查后追加调侃/锐评的提示词：并进终判系统提示词，由同一次模型回复分块输出，`true`/`false` 出「📌 核查结果 + 😏 锐评调侃」两块，`unknown` 只出调侃一块；留空则关闭调侃、只显示核查解释 | 见默认值 |
| `reply_quote_mode` | 判定结果如何指代被核查的消息：`quote` 引用触发消息 / `at` 只 @ 提问者 / `none` 纯文字 | `quote` |
| `enable_emoji_reaction` | 贴表情提示：开始核查时给触发消息贴「处理中」表情，结束时换成判定结果对应的表情（仅 aiocqhttp 生效，其它平台自动跳过） | true |
| `emoji_pick_random` | 表情列表有多个时随机取一个；关闭则依次贴整个列表（一条消息通常只有一个表情位，实际只有最后一个生效） | true |
| `start_emoji_ids` | 开始核查时贴的表情 ID 列表（OneBot/QQ 表情 ID，66=思考中）；留空则不贴 | `[66]` |
| `true_emoji_ids` / `false_emoji_ids` / `unknown_emoji_ids` | 判定 true / false / unknown 时分别贴的表情 ID 列表 | `[74]` / `[264]` / `[270]` |
| `error_emoji_ids` | 核查失败（模型报错或未返回内容）时贴的表情 ID 列表；留空则失败时不贴结果表情 | `[]` |
| `remove_start_emoji_on_end` | 结束时先撤掉开始表情，再贴结果表情 | true |
| `system_prompt` | 事实核查系统提示词 | 见默认值 |

## 模型配置

### AstrBot 已配置模型

保持 `llm_source=astrbot_provider`，在 `provider_id` 的模型选择器中选择一个已配置的对话模型；留空会使用 AstrBot 当前默认模型。`provider_fallbacks` 仍按原有 Provider ID 顺序提供故障回退。

### 自定义 OpenAI 兼容 API

将 `llm_source` 切换为 `custom_api`，然后填写：

- `custom_base_url`：例如 `https://api.openai.com/v1`。插件会追加 `/chat/completions`；如果填写的地址已经以 `/chat/completions` 结尾，则直接使用。
- `custom_api_key`：通过 `Authorization: Bearer <key>` 发送；留空时不发送 Authorization 请求头。
- `custom_model`：接口接受的模型 ID，例如 `gpt-4o-mini`、`deepseek-chat` 或本地模型名。

自定义模式支持 OpenAI-compatible 的文本与 `image_url` 消息格式。AstrBot 产生的本地路径、`file://` 和 `base64://` 图片会在请求前转换为标准 `data:image/...;base64,...`，公网图片 URL 原样发送；无法解析图片时复用原有视觉降级逻辑。该模式不会自动回退到 AstrBot Provider，以免请求意外流向另一模型服务。

开启 `test_llm_on_startup` 后，插件每次加载或重载都会向当前模型发送一次最小对话请求，并在 AstrBot 日志中记录耗时及成功/失败。此测试是实际 API 调用，可能产生少量 token 费用；测试失败不会阻止插件加载。

## 联网搜索增强（可选）

默认走 `provider.text_chat` 裸调用，**不经过 Agent / function-calling**，因此模型**不会自动触发 MCP 工具**，只能凭自身知识判断；时效内容容易答错或返回「布吉岛」。

开启 `enable_web_search` 后，插件会在调模型前：

1. 从待核文本 / 用户补充 / 图片中提炼可搜索的核心主张（长文会先抽取）
2. 按 `search_provider` 选渠道检索（见下表），把结果写入结构化 prompt 的「参考资料」段

### 搜索渠道（`search_provider`，默认 `auto`）

| 渠道 | 行为 |
|------|------|
| `auto` | 按框架配置的 `websearch_provider` 优先，失败自动降级：Tavily 多 Key 轮换 + failover（401/403/429/432 自动换 Key）→ 其他框架内置工具（bocha / baidu_ai_search / brave / firecrawl）→ Anysearch → Grok 搜索兜底 |
| `tavily` | 直连 Tavily `/search`，自动读取框架 `provider_settings.websearch_tavily_key`（多 Key round-robin），无需手动填 Key |
| `anysearch` | 优先已注册的 `anysearch_search` 工具；工具不可用时用内置 HTTP 客户端直连 Anysearch 并尝试读取 anysearch 插件配置中的 `api_key` |
| `bocha` / `baidu_ai_search` / `brave` / `firecrawl` | 调用框架内置对应搜索工具 |
| `grok_search` | 直连 Grok 联网搜索：向 `grok_search_base_url` 发带 `tools:[{"type":"web_search"}]` 的请求，按 `grok_search_transport` 走 `/responses`（xAI 原生）或 `/chat/completions`（OpenAI 兼容网关），从 `output_text` / `output[].content[].annotations` / `citations` / 正文 `[[n]](url)` 收集答案与来源；未配置 Key 时该渠道自动跳过。该渠道是 agent 型检索，会把整条 CLAIM + 规划器关键词合并成 **一条完整检索请求**（说法 + 检索重点 + 当前时间）发给 Grok，而不是逐个发短关键词 |
| `none` | 关闭联网搜索 |

- **不是硬依赖**：未安装 `astrbot_plugin_anysearch` 时本插件仍可正常加载与使用
- **默认关闭**：需要时效增强时再手动打开（`enable_web_search`）
- **纯图片场景**：会先让多模态模型从图中提取一句可搜索关键词，再检索
- **视觉降级**：模型不支持图片（image_url 400）时，自动剥图重试纯文本判定并在备注中提示
- **兜底**：全部渠道失败 / 超时 / 无结果时自动回退「仅凭模型知识」，并在备注中提示

## 模型回退（可选）

AstrBot Provider 模式默认只用一个模型（`provider_id` 或默认 Provider）。配置 `provider_fallbacks` 后可实现多模型容灾：

- 主模型调用失败（网络 / 400 / 限流等）→ 自动按列表顺序切换下一个 Provider ID
- 每个模型依次尝试「带图」→「剥图纯文本」两级降级（模型不支持图片时）
- 全部模型都失败才提示"判断失败"
- Provider ID 示例：`go/deepseek-v4-flash`、`st/sensenova-6.7-flash-lite` 等（以 AstrBot 设置页为准）

## 引用 / 图文 / 合并转发

| 场景 | 行为 |
|------|------|
| 引用文本 | 核查引用内容；本句剩余文字作为「用户补充」 |
| 引用图文 | 文本 + 图片一并送模型（需 `enable_vision`） |
| 当前消息带图带字 | 一并提取；触发词会从文本中剥离 |
| 合并转发（Nodes / Forward） | 尽量展开节点文本与图片；失败会在备注中说明 |
| 未引用、只发触发词 | 自动取群里触发消息的前一条消息作为待核内容（OneBot `get_group_msg_history`，取不到时仍提示 @我 说明内容） |
| 嵌套转发 | 框架 `extract_quoted_message_*` 会对引用里的转发做有限跳数展开；当前消息里的裸 Forward 走 OneBot `get_forward_msg` 尽力展开 |
| 恶意深层嵌套 | 插件侧有硬预算：深度 / 节点数 / 远程拉取次数 / 图片数 / 字符数，并做 forward id 去重防环；超限截断并在备注提示，不拖死 bot |

## 错误处理

| 错误类型 | 用户提示 |
|---------|---------|
| 图片内容审核拦截（sensitive / 1026） | 图片内容被AI服务商安全审核拦截，无法判断，请更换图片后重试 |
| 频率限制（429 / rate_limit / quota） | AI服务当前繁忙，请稍后重试 |
| 超时（timeout） | 判断超时，请稍后重试 |
| 内容过长（context_length） | 内容过长，超出AI处理限制，请精简后重试 |
| 自定义 Base URL / model 缺失 | 提示检查插件中的自定义大模型配置 |
| 其他异常 | 判断失败，请稍后重试 |

## 安装

将整个 `astrbot_plugin_isittrue` 目录放到 AstrBot 的 `data/plugins/`（或 `data/addons/plugins/`）下，在 WebUI 插件管理中重载即可。

要求 AstrBot **>= 4.0.0**（引用消息解析能力）。

## 文件结构

```
astrbot_plugin_isittrue/
├── metadata.yaml        # 插件元信息
├── _conf_schema.json    # 可视化配置 schema
├── main.py              # 插件主逻辑
├── logo.png             # 插件图标
├── README.md
└── tests/               # 自定义 LLM 与配置单元测试
```

## 更新日志

### v1.9.0

- **feat**: 没有引用消息、正文里只有触发词时，默认核查群里**触发消息的前一条消息**：通过 OneBot `get_group_msg_history` 定位相邻消息（排除当前消息，按时间/顺序判断正向反向返回），拉不到时保持原来的「请 @我 并说明要核实的内容」提示；不改变显式引用与合并转发的优先级
- **feat**: 判定结果末尾附 `📚 参考来源`：从本次联网搜索实际取回的信源里去重，按域名可信度排序（官方/学术 → 权威媒体与工具文档 → 主流门户 → 社交/UGC），默认展示 5 条；Tavily / Grok 用结构化来源，内置工具与 Anysearch 从正文兜底提取 URL
- **feat**: 新增配置 `show_sources`（默认 `true`）与 `max_sources`（默认 5，范围 1-10）；缓存会连同末尾来源一起复用，`unknown` 仍不缓存

### v1.8.7

- **feat**: 新增配置 `enable_roast`（默认 `false`）：锐评调侃的独立总开关。关闭时不再拼接分块输出要求、不再调用调侃流程，回复只保留「核查结果」或「未判定原因」；需要锐评时把它打开并保留 `unknown_roast_prompt` 的提示词即可。升级后默认关闭锐评，原本靠提示词默认值自动锐评的行为需要手动开启
### v1.8.6

- **fix**: 请求缓存 `_cache_key()` 缩进修复：`quoted_id` 只在 `if isinstance(comp, Reply)` 分支里赋值，`if quoted_id:` 却落在循环体层级，只要消息里没有引用（纯文本触发，如「XX 风评不太好 真的假的」）第一次迭代就读未赋值的局部变量，抛 `UnboundLocalError`，整条核查在规划之前中止并回落成「判断失败，请稍后重试。」；因为 `check_cache_ttl` 默认非 0，所有非引用触发都会中招。现在「取引用消息 ID」的分支连同判空一起包进 `isinstance(comp, Reply)` 内

### v1.8.5

- **fix**: 判定词表合并成一份，行首解析 / 去判定词 / 正文兜底三处共用：修复「✅ 真的喵」「❌ 假的喵」被判成 `unknown`、残留的「喵」漏进正文、以及「真实的说法」被单字「真」误吞的问题；判定词后只允许跟语气词（喵/呢/啊/吧/的…），跟实词即按正文处理；疑问语气词（吗/么/嘛）不算判定，正文兜底词也排除疑问尾，避免「真的吗」被当成「是真的」；正文兜底信号加否定守卫——「并不属实」判假、「并非谣言」判真、「这不是真的」「这是假消息」判假，正反依据同现时判 `unknown` 而不是硬挑一个
- **fix**: 行首「Verdict:」「ANSWER:」这类前缀大小写不敏感地剥掉；`unknown（资料不足）` 剥词后不再残留落单的右括号
- **fix**: 判定词没认出来时记 warning 日志（附前 200 字原文），不再静默降级成 `布吉岛`
- **fix**: 正文兜底不再把「据说…」「声称…」「没有证据表明…」「目前无法证明…」「…但官方否认」这类分句里的判定词当结论，避免把「据说这是真的」渲染成 ✅ 真的喵
- **fix**: `grok_search_timeout` 填 0 / 负数 / 非数字时退回默认或夹到 10-120 秒，不再在插件加载时抛 `ValueError`
- **feat**: `max_concurrent`（默认 2）限制同时进行的核查数，超出的排队；`total_timeout`（默认 900 秒，只算核查本身不计排队；搜索渠道串行回退，2 条 query 现实上界可达 1300 秒以上）兜底整体超时，超时会撤掉「处理中」表情并给出提示
- **feat**: 请求级缓存 `check_cache_ttl`（默认 300 秒）：只合并「同一引用消息 ID」或「同一待核内容」的短时间重复请求；引用同一条但追问不同（如「这条后来澄清了吗」）算不同请求，缓存键会带上补充问题与图片；`unknown` 结论不缓存，结论随时间可能变化时一律重新核查
- **fix**: 冷却改为入队时占位（排队期间的连击会被挡住），空内容 / 未配置模型 / 超时中止 / 出错都会把冷却退回，用户可立刻重试；任务被上游取消时也会撤掉「处理中」表情；「@我 真的吗」这种没说清要核实什么的消息不再石沉大海，会回一句用法提示
- **feat**: `grok_search_timeout` 上限收紧至 120 秒；新增 `grok_search_retries`（默认 2 次重试，仅重试超时/网络异常/5xx 与 408/429/432，其它 4xx 含 401/403、404 直接放弃）与 `grok_search_fallback`（重试用尽仍无结果时按顺序回退其它搜索渠道，如 tavily）

### v1.8.4

- **feat**: `unknown` 判定现在会说明「为什么判不了」：分块输出里新增 `📝 未判定原因` 一块，一句话点明原因（信息不足 / 涉及私人信息无法公开核实 / 说法主观没法用事实证伪 / 资料互相矛盾），再跟调侃块；不再只剩一句调侃或一个光秃秃的「布吉岛」
- **fix**: 原因块与核查结果共用同一套分块解析（标题容忍 emoji、加粗、冒号与「原因」等别名），模型没给原因时退回只出调侃、没给调侃时保留原因；原因超长静默截到 120 字

### v1.8.3

- **feat**: `grok_search` 渠道改为发送完整核查请求而不是短关键词：Grok 是 agent 型检索（自己规划检索词），只给几个词它只搜那几个词，给出整句主张 + 核查要求它会自己拆成多个精准角度；因此该渠道下把 `CLAIM` + 规划器关键词合并成一条请求（说法句 + 检索重点 + 当前时间），只发 1 次
- **feat**: `grok_search` 系统提示词重写为纯检索助手：只列出检索到的要点、涉及事实的句子后附来源链接，检索不到直说不得编造；不要求它「必须先调 web_search」，也不要求它判定说法成不成立（真假由本插件终判模型负责）
- **fix**: 其他搜索渠道行为不变（仍按关键词逐条查询）

### v1.8.2

- **feat**: 贴表情提示（移植自 astrbot_plugin_iamthinking）：开始核查时给触发消息贴「处理中」表情，结束核查时按判定 true / false / unknown 换贴对应表情；核查失败时可另配 `error_emoji_ids`
- **feat**: 新增配置 `enable_emoji_reaction` / `emoji_pick_random` / `start_emoji_ids` / `true_emoji_ids` / `false_emoji_ids` / `unknown_emoji_ids` / `error_emoji_ids` / `remove_start_emoji_on_end`；`set_msg_emoji_like` 仅 aiocqhttp 支持，其它平台与私聊无法贴时自动跳过（只写日志）
- **feat**: 新增配置 `unknown_roast_prompt`：这段调侃/锐评提示词并进终判系统提示词，由同一次模型回复按判定分块输出——`true`/`false` 出「📌 核查结果 + 😏 锐评调侃」两块，`unknown` 只出调侃一块、不再显示核查解释；内置默认毒舌提示词，留空则关闭调侃、只显示核查解释；模型没给调侃分块时自动退回「判定 + 核查解释」的老样式

### v1.8.1

- **fix**: 判定结果不再追加 `来源：<模型名>`；模型名继续写入日志（`判定完成 | 模型=…`）
- **feat**: 新增 `reply_quote_mode`（默认 `quote`）：判定结果引用触发它的那条消息，拿不到消息 ID 时自动退回 @ 提问者；可改为 `at` 或 `none`

### v1.8.0

- **feat**: 新增 `grok_search` 搜索渠道，移植 grok-search-mcp（GrokSearch-rs）的原理：向 OpenAI/xAI 兼容端点发带 `tools:[{"type":"web_search"}]` 的请求，一条消息既拿回答案正文又拿回来源
- **feat**: 支持两种传输协议 `grok_search_transport`：`responses`（POST `{base}/responses`，xAI 原生）与 `chat_completions`（POST `{base}/chat/completions`，OpenAI 兼容网关）
- **feat**: 来源解析覆盖 `output_text`、`web_search_call.action.sources`、`content[].annotations`、`content[].citations`、`message.annotations[].url_citation`、`citations`、`search_sources`，并以正文 `[[n]](url)` 兜底，按 URL 去重保序
- **feat**: 引用序号（"1"、"2"）这类伪标题会丢弃，避免来源列表里出现纯数字标题
- **feat**: 独立 `grok_search_timeout`（默认 120 秒，下限 10），不占用 `search_timeout`；未配置 `grok_search_api_key` 时该渠道自动跳过，`auto` 模式下排在最后兜底
### v1.7.0

- **feat**: 新增 `llm_source` 开关，可选择 AstrBot 已配置模型或自定义 OpenAI 兼容 API（`custom_base_url` / `custom_api_key` / `custom_model` / `custom_api_timeout`）
- **feat**: 自定义模式支持文本与 `image_url` 多模态消息；本地路径、`file://`、`base64://` 图片统一转成 `data:image/...;base64,...`，避免上游返回 `invalid_image`
- **feat**: `provider_id` 改为 AstrBot 原生模型选择器，`provider_fallbacks` 只在 AstrBot 模式生效
- **feat**: 可开启 `test_llm_on_startup`，加载/重载时发一次最小请求测试连通性并写日志，失败不阻止加载
- **feat**: 判定结果末尾追加 `来源：<模型名>`，回退时显示最终成功模型
- **fix**: 无首行标记时改为按「假 → 无法核实 → 真」的顺序回退解析，避免解释里的「是真的」「无法核实」把判定带偏
- **fix**: 系统提示词注入本次核查的本地时间戳，与【当前时间】一起约束时效判断

### v1.6.1

- **fix**: 取消短文本直通。绰号/段子（如「梁文峰还是梁文谷」）一律走规划器展开成可检索实体，避免把玩笑原句当搜索词
- **fix**: 规划/终判注入【当前时间】；时效事实以联网资料为准，禁止把已发生的调价/发版说成「伪造的未来日期」

### v1.6.0

- **feat**: 段子/梗图也抽出里面的可核主张；稳定技术常识允许判 `false`，不再因为「这是玩笑」就 `unknown`
- **feat**: 规划器把玩笑当包装而不是终点；规划误把梗图判成不搜时自动救援
- **feat**: 终判解释放宽到 200 字，要求写清判定对象和机制原因

### v1.2.1

- **fix/security**: 合并转发展开增加硬兜底——最大嵌套层、节点数、远程拉取次数、图片数、字符数，重复 forward id 跳过，超限截断并写备注

### v1.2.0

- **feat**: 重写 system / user prompt，明确能力边界（不假装联网、缺资料时倾向 unknown）
- **feat**: 引用消息 + 本句补充（如「重点看第三条」）一并送审
- **feat**: 合并转发（Nodes / Forward）尽力展开图文
- **feat**: 长文主张抽取 + 搜索词生成；`max_content_chars` / `max_search_chars` 截断
- **feat**: 更稳健的 true/false/unknown 解析（兼容中文与常见包装）
- **feat**: 恢复 `group_blacklist`；`provider_id` 默认留空走当前默认模型
- **feat**: 可自定义三态展示文案
- **feat**: 联网搜索与 anysearch 彻底解耦——优先工具，其次内置 HTTP 客户端，无硬依赖
- **fix**: 触发词边界匹配更精准（英文词避免子串误伤）
- **chore**: `astrbot_version` 提升为 `>=4.0.0`

### v1.1.1

- **fix**: 安装/加载不再硬依赖 `astrbot_plugin_anysearch`。未安装时插件可正常启用；仅在开启联网搜索时再懒加载 Anysearch，失败则自动回退到模型判断

### v1.1.0

- **feat**: 联网搜索增强 — 支持通过 `astrbot_plugin_anysearch` 联网检索后再核查
- **feat**: 纯图片场景自动提取搜索关键词
- **feat**: 友好错误提示 — 按 LLM 错误类型给出针对性提示
- **fix**: 修正判定结果文案
- **docs**: 重写 README

### v1.0.0

- 初始版本 — 群聊事实核查插件，支持 @触发 / 引用触发 / 前后缀监听 / 图片分析
