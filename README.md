# <img src="paper-guide.svg" alt="" width="36" height="36"> Paper Guide for Zotero

Generate a reading guide beside any supported local PDF in Zotero 10.x. Read explanations in English or Simplified Chinese while keeping the paper’s names for theories, variables, methods, and measures. Each glossary term and quoted passage links to the PDF page where the plugin verified it.

## Install and generate

1. Download the XPI from the [latest release](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest). In Zotero, open **Tools → Plugins**, open the gear menu, and choose **Install Plugin From File…**.
2. Open a local PDF, select the red bookmark in the right sidebar, and choose **Generate guide**. Select **English** or **简体中文** and the physical PDF pages to use. Open **Preview what will be sent** to read the selected text and instructions.
3. Enter your OpenAI API key and choose **Send and generate**. Only this action sends the selected text to OpenAI. The request uses your API account and its usage charges. You can enter a key for one request or save it in Zotero’s credential store under **Settings → Paper Guide**.

The interface follows your system’s language preferences. The default guide language is configurable, and you can override it for each request. Chinese and English guides are stored separately on this device. A successful replacement updates only the selected language for that PDF. The reader supports local PDF files up to 100 MiB with extractable text. Run OCR first for image-only scans.

To view an existing Reading Cat (Literature Workbench) guide or edit its Markdown overview offline, connect its `library` folder in **Settings → Paper Guide**. Reading Cat picks up saved overview edits the next time it opens.

Release builds from 1.4.1 onward support **Tools → Plugins → Check for Updates** and Zotero’s automatic updates. For an older local build, install a release XPI once.

## 论文导读

在 Zotero 10.x 的 PDF 旁直接生成中文或英文导读。解释使用你选择的语言，理论、构念、变量、量表及方法沿用论文原词。导读中的术语与短引文会在所引页核对，点击页码可回到原文。

1. 从[最新发布页](https://github.com/yuqingxing22/zotero-ai-reading-guide/releases/latest)下载 XPI。在 Zotero 的「工具 → 插件」中打开齿轮菜单，选择「从文件安装插件」。
2. 打开本机 PDF，点击右侧朱红书签 →「生成导读」。选择「简体中文」或「English」及 PDF 起止页码，展开「查看将发送的内容」可预览原文和生成指令。
3. 输入自己的 OpenAI API 密钥，点击「发送并生成」。只有这一步会将所选页文字发送给 OpenAI，费用计入你的 API 账户。可以在右栏输入仅本次使用的密钥，也可以在「设置 → 论文导读」保存到 Zotero 凭据管理器。

插件按钮、设置和提示跟随系统语言。默认导读语言可在设置中更改，每次生成时也可单独选择。同一份 PDF 的两种语言版本分别保存在本机；重新生成只会更新所选语言。支持有文字层、大小不超过 100 MiB 的本机 PDF。纯图片扫描件请先做 OCR。

若要一并查看 Reading Cat 已有导读及编辑个人 Markdown 概览，可在「设置 → 论文导读」中选择其 `library` 目录。下次打开 Reading Cat 时会同步概览编辑。

1.4.1 及以后的公开版本可以直接在 Zotero 中检查更新。1.4.0 及更早的本机版需手动安装一次公开版。

## Rights

Original plugin code and artwork © 2026 Literature Workbench contributors. See `COPYRIGHT.txt` and `THIRD_PARTY_NOTICES.txt` inside the installation package.
