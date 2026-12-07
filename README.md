# <img src="paper-guide.svg" alt="" width="34" height="34"> Paper Guide · 论文导读

Paper Guide is a standalone PDF reading guide for Zotero 10. Select a provider and model in Zotero, generate an English or Simplified Chinese guide, and jump from each glossary term or quoted passage to its verified PDF page.

论文导读是 Zotero 10 的独立插件。可在设置中选择服务商和 API 模型，为当前 PDF 生成中文或英文导读，在阅读器右栏查看。正文保留论文中理论、变量、量表的原名和缩写，术语和短引文会按引用页核对。

## 开始使用

1. 下载最新版 XPI。在 Zotero 的「工具 → 插件」中打开齿轮菜单，选择「从文件安装插件」。已安装 1.4.1 或更高公开版本可直接检查更新。[GitHub Releases](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest)
2. 打开「设置 → 论文导读 → 模型与密钥」。选择服务商、API 模型，以及该服务需要的地域或工作空间。为当前账户保存 API 密钥。
3. 在 Zotero 标签页中打开有文字层的 PDF，点击右侧朱红书签，直接为这篇论文选择导读语言和页码范围。可选择整篇、阅读器当前页或自定义页码。「发送预览」可以逐页核对原文，模型指令可单独展开。准备好后点「发送并生成」。该操作会把所选文字发给你选择的服务商，费用计入你的 API 账户。OpenRouter 按所选模型将请求路由到模型托管方。

右栏另有树状图标「思维导图」。可独立选择页码和语言并生成导图，展开分支查看概念关系，点击页码核对原文。导图与 AI 导读分别保存在本机。

在 AI 导读中切换「导读」「术语」「阅读问题」。点击要点或术语旁的 PDF 页码即可跳回原文。有多个术语时，可以搜索原词或中文释义。

界面跟随系统语言。导读语言可逐篇更改，同一 PDF 的中英文版在本机分别保存。升级后仍可打开 1.5.0 在 Zotero 中生成的导读，也会沿用原先为 OpenAI 保存的密钥。支持最大 100 MiB 的本机 PDF；图片扫描件需先做 OCR。

## Getting started

1. Install the XPI using **Tools → Plugins → Install Plugin From File…** or use **Check for Updates** if you have a public release from 1.4.1 onward. [Latest release](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest)
2. Under **Settings → Paper Guide → Models & keys**, select your service, region if shown, and an API model. Save the key for that account in Zotero’s credential store.
3. Open a local, text-based PDF in a Zotero tab. Click the red bookmark in the right sidebar, choose English or Simplified Chinese, and select the entire PDF, current reader page or a custom range. Under **Request preview**, browse the selected text page by page and expand the model instructions if needed. Choose **Send and generate** to use your API account. The finished guide appears in the PDF sidebar. OpenRouter routes requests to a host for your selected model.

The separate **Mind Map** tree icon opens a map for the current PDF. Choose its pages and language, then generate. Expand branches and follow each concept back to its cited page. Maps and guides are saved separately.

In **AI Guide**, switch between **Guide**, **Terms** and **Questions**. Page links beside each finding and term take you to its source. For glossaries with multiple terms, search by the original spelling or its explanation.

The interface follows the operating system’s language preferences. Each PDF can have both language versions saved on this device. Native 1.5.0 guides and the existing OpenAI credential work after upgrading.

## API 模型 / Model catalog

以下是当前版本内置的文本模型。实际可用范围由服务商、API 账户和地域决定。模型菜单支持自定义 ID。对提供目录接口的服务商，点击「刷新 API 模型列表」可读取最新列表，此操作只请求模型元数据。阿里云百炼需要所选地域的工作空间 ID。豆包也可以填写方舟控制台提供的推理接入点 ID。

Included text models are listed below. Access depends on your API account and region. Choose **Enter a model ID…** for an additional model. Where supported, **Refresh API model list** retrieves the provider’s catalog without sending PDF text. Alibaba Cloud requires your regional workspace ID. Volcengine also accepts an inference endpoint ID.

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
| OpenRouter | `meta-llama/llama-3.3-70b-instruct`, `openai/gpt-oss-120b` | [Docs](https://openrouter.ai/models) |

## Rights

See `COPYRIGHT.txt` and `THIRD_PARTY_NOTICES.txt` inside the installation package.
