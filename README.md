# <img src="paper-guide.svg" alt="" width="34" height="34"> Paper Guide · 论文导读

Paper Guide is a standalone PDF reading guide for Zotero 10. Select a provider and model in Zotero, generate an English or Simplified Chinese guide, and jump from each glossary term or quoted passage to its cited PDF page.

论文导读是 Zotero 10 的独立插件。可在设置中选择服务商和 API 模型，为当前 PDF 生成中文或英文导读，在阅读器右栏查看。正文保留论文中理论、变量、量表的原名和缩写，可从文字与图表依据跳回引用页。

## 开始使用

1. 下载最新版 XPI。在 Zotero 的「工具 → 插件」中打开齿轮菜单，选择「从文件安装插件」。已安装 1.4.1 或更高公开版本可直接检查更新。[GitHub Releases](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest)
2. 打开「设置 → 论文导读 → 模型与密钥」。选择服务商、API 模型，以及该服务需要的地域或工作空间。为当前账户保存 API 密钥。
3. 在 Zotero 打开 PDF，点击右栏「AI 导读」或「思维导图」，选择生成语言。展开「发送预览」可核对文件名、总页数和大小。点击发送后，整份原始 PDF（含图表和扫描页）将上传给当前服务商，使用你的 API 账户计费。通过 OpenRouter 生成时，文件会转给所选模型的托管方。

导读和导图分别保存在本机。可提取的文字引文会按页核对；图表解读旁有原页链接，便于查阅坐标轴、标签和表格数值。

在 AI 导读中切换「导读」「术语」「阅读问题」。点击要点或术语旁的 PDF 页码即可跳回原文。有多个术语时，可以搜索原词或中文释义。

界面跟随系统语言。导读语言可逐篇更改，同一 PDF 的中英文版在本机分别保存。升级后仍可打开 1.5.0 在 Zotero 中生成的导读，也会沿用原先为 OpenAI 保存的密钥。本机可读取最大 100 MiB 的 PDF，实际可发送的文件大小与页数取决于服务商。

## Getting started

1. Install the XPI using **Tools → Plugins → Install Plugin From File…** or use **Check for Updates** if you have a public release from 1.4.1 onward. [Latest release](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest)
2. Under **Settings → Paper Guide → Models & keys**, select your service, region if shown, and an API model. Save the key for that account in Zotero’s credential store.
3. Open a local PDF and choose **AI Guide** or **Mind Map** in the right sidebar. Select the output language. **Request preview** shows the filename, total pages and size. Sending uploads the entire original PDF, including figures, tables and scanned pages, to the selected provider using your API account. OpenRouter forwards the PDF to the model host.

Maps and guides are saved separately. Text citations are checked against the local text layer when available. Visual evidence links back to the page so you can inspect the original figure or table.

In **AI Guide**, switch between **Guide**, **Terms** and **Questions**. Page links beside each finding and term take you to its source. For glossaries with multiple terms, search by the original spelling or its explanation.

The interface follows the operating system’s language preferences. Each PDF can have both language versions saved on this device. Native 1.5.0 guides and the existing OpenAI credential work after upgrading.

## API 模型 / Model catalog

本版的图文 PDF 可使用 OpenAI、Anthropic Claude、Google Gemini 的视觉模型，以及 OpenRouter 中接入的对应模型。其他服务商可保留账户配置，生成按钮会提示更换模型。模型权限、文件大小和上下文限制取决于你的 API 账户。

Whole-PDF generation supports compatible vision models from OpenAI, Anthropic Claude and Google Gemini, including supported native-file routes through OpenRouter. Other provider profiles can retain their settings. Model access and document limits depend on the provider. Refreshing the catalog requests model metadata only.

| 服务商 / Provider | 内置 API 模型 ID / Included model IDs | 官方目录 / Catalog |
| --- | --- | --- |
| OpenAI | `gpt-5.4-mini`, `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, `gpt-6-luna`, `gpt-5.4` | [Docs](https://developers.openai.com/api/docs/models) |
| Anthropic · Claude | `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-opus-5-5`, `claude-fable-5-2` | [Docs](https://platform.claude.com/docs/en/models/overview) |
| Google · Gemini | `gemini-4-hydrogen`, `gemini-4-neon`, `gemini-4-carbon`, `gemini-3.8-flash` | [Docs](https://ai.google.dev/gemini-api/docs/models) |
| DeepSeek | `deepseek-flash`, `deepseek-v4-pro` | [Docs](https://api-docs.deepseek.com/quick_start/pricing/) |
| 阿里云百炼 · 通义千问 | `qwen3.8-flash`, `qwen3.7-plus`, `qwen4-max` | [Docs](https://www.alibabacloud.com/help/en/model-studio/models) |
| 月之暗面 · Kimi | `kimi-k3.1-pro`, `kimi-k3.1-pro-highspeed`, `kimi-k3` | [Docs](https://platform.kimi.ai/docs/get-your-api-key) |
| 智谱 · GLM | `glm-5.3-flash`, `glm-5.4`, `glm-5.3`, `glm-5.3-flashx` | [Docs](https://docs.z.ai/guides/overview/pricing) |
| 火山方舟 · 豆包 | `doubao-seed-2-1-lite-260915`, `doubao-seed-2-1-pro-260915`, `doubao-seed-2-1-turbo-260628` | [Docs](https://console.volcengine.com/ark/region:cn-beijing/docs/model-list) |
| xAI · Grok | `grok-4.7`, `grok-4.3`, `grok-4.20-0309-non-reasoning` | [Docs](https://docs.x.ai/developers/models) |
| Mistral AI | `mistral-small-latest`, `mistral-large-4-0` | [Docs](https://docs.mistral.ai/models) |
| OpenRouter | `google/gemini-3.8-flash`, `anthropic/claude-sonnet-5.5` | [Docs](https://openrouter.ai/models) |

## Rights

See `COPYRIGHT.txt` and `THIRD_PARTY_NOTICES.txt` inside the installation package.
