<div align="center">
  <img src="assets/bob-logo.webp" width="120" alt="Bob Logo" />
  <h1>Bob</h1>
  <p>
    <strong>macOS 菜单栏 AI 翻译与 OCR 软件，随手就翻，即用即走</strong>
  </p>
  <p>
    <strong>简体中文</strong> / <a href="README_EN.md">English</a>
  </p>
  <p>
    <a href="https://bobtranslate.com">官方网站</a> ·
    <a href="https://bobtranslate.com/guide/">使用教程</a> ·
    <a href="https://bobplugin.ripperhe.com">第三方插件</a> ·
    <a href="https://bobtranslate.com/general/contact">联系我们</a>
  </p>
  <p>
    <a href="https://apps.apple.com/app/id1630034110">
      <img src="assets/download-on-mac-app-store.svg" height="44" alt="Download on the Mac App Store" />
    </a>
  </p>
  <p>
    <sub>14 天免费试用 · 一次买断终身使用 · 自 2019 年持续维护至今</sub>
  </p>
</div>

> [!NOTE]
> Bob 不是开源软件，支持 macOS 12.0+，通过 Mac App Store 统一分发。本仓库曾作为反馈渠道，现在如需提交问题或建议，请前往 [联系我们](https://bobtranslate.com/general/contact)。

## 功能预览

### 多服务翻译

支持划词、截图与输入多种翻译方式，按下快捷键即可呼出翻译窗口同时对比多家译文，支持 AI 译文 Markdown 渲染、朗读、收藏与离线词典查词。

<p align="center">
  <img src="assets/translate-screenshot.webp" alt="Bob 多服务翻译" width="760" />
</p>

### 原图翻译

截图后译文贴合原位、尽量保留原有排版，底部悬浮工具栏可随时一键切换「显示原图」与识别、翻译服务。

<p align="center">
  <img src="assets/image-translate-screenshot.webp" alt="Bob 原图翻译" width="760" />
</p>

### 离线 OCR

无需联网即可准确识别图片文字，支持智能分段还原排版、连续识别、二维码识别与访达批量识图。

<p align="center">
  <img src="assets/ocr-screenshot.webp" alt="Bob 离线 OCR 与智能分段" width="760" />
</p>

## 核心特性

- **多种翻译入口**：支持划词翻译、截图翻译、输入翻译与剪贴板翻译，内置自动识别语种、驼峰 / 蛇形拆分
- **原图翻译**：截图后将译文贴合原位覆盖显示、尽量保留排版，阅读外文网页、软件界面、图表或漫画更直观
- **静默翻译**：不弹窗直接用译文原地替换，支持**静默划词**（选中局部文本替换）与**静默输入框**（无需选中，直接替换整个输入框内容）两种方式
- **多服务对比与查单词**：最多同时开启 **12 个**翻译服务对比结果；内置简明英汉词典支持离线查词，并提供历史记录与收藏夹
- **AI 译文 Markdown 渲染**：标题、列表、代码块、表格等内容可直接渲染展示（macOS 13+）
- **截图 & 静默 OCR**：支持截图 OCR、静默截图 OCR（不弹窗直写剪贴板）、访达选图 OCR 与剪贴板 OCR，提供本地离线识别、连续识别、二维码识别与智能分段
- **开放插件生态**：支持通过 JavaScript 编写或安装 `.bobplugin` 第三方插件，自由扩展翻译、OCR 与语音合成服务，详见 [第三方插件列表](https://bobplugin.ripperhe.com)
- **隐私友好与本地离线**：无需注册登录，翻译历史、收藏夹与第三方 API 密钥均保存在本地；提前下载本地词库与模型并关闭在线服务后，配合离线 OCR 与 **Ollama / LM Studio**，在无网或企业内网环境下同样可用

## 支持的服务

Bob 内置了无需申请密钥的免费与本地服务，也支持接入自己的 API 密钥（部分服务商提供免费额度，具体以官方政策为准），并可通过插件持续扩展：

- **内置免费 / 本地服务（免密钥）**：智谱 GLM（内置免费 `GLM-4-Flash`）、硅基流动（内置免费 `Qwen3-8B` / `GLM-4-9B-0414`）、Apple 系统翻译（macOS 12.3.1+，需配合快捷指令）、简明英汉词典（离线）、bilibili 翻译，以及 **Ollama / LM Studio** 本地大模型
- **在线文本翻译（自带密钥）**：OpenAI、Claude、Gemini、DeepSeek、Grok、火山翻译、DeepL、Google 翻译、Microsoft 翻译、Amazon 翻译、通义千问、豆包、Kimi、文心一言、混元、阿里翻译、百度翻译、有道翻译、彩云小译、小牛翻译、Azure OpenAI、OpenRouter、Groq、AIHubMix、SophNet、302.AI、模力方舟
- **文本识别（OCR）**：离线文本识别（内置）、百度 OCR 试用版（内置）、火山 OCR、腾讯 OCR、百度 OCR、有道 OCR、Google OCR，支持自定义 OCR 插件
- **语音合成（TTS）**：离线语音合成（内置）、火山语音合成、腾讯语音合成、Google 语音合成、Microsoft 语音合成，支持自定义 TTS 插件

完整服务列表、免费额度说明与密钥申请教程请查看 [服务配置文档](https://bobtranslate.com/guide/advance/service)。

## 快捷操作与集成

Bob 常驻于 macOS 菜单栏，可在任意应用内通过全局快捷键即呼即用：

<details>
<summary><strong>展开查看全部默认快捷键</strong>（划词 / 截图 / 原图 / 静默翻译 / OCR）</summary>

<br />

| 功能 | 默认快捷键 | 说明 |
| :---: | :---: | :--- |
| 划词翻译 | `⌥ + D` | 选中任意文本后按下快捷键即可翻译 |
| 截图翻译 | `⌥ + S` | 截取屏幕任意区域，识别并翻译其中文字 |
| 输入翻译 | `⌥ + A` | 手动输入或粘贴文本，`Enter` 即可翻译 |
| 原图翻译 | 可自定义 | 截图后将译文贴合原位覆盖显示，尽量保留排版 |
| 静默划词翻译 | 可自定义 | 在可编辑区域选中文本后按下，不弹窗直接原地替换选中内容 |
| 静默输入框翻译 | 可自定义 | 无需选中，光标在输入框内直接按下，不弹窗替换整个输入框内容 |
| 截图 OCR | `⇧ + ⌥ + S` | 截图识别图片文字并打开结果窗口，支持对照编辑、连续识别与智能分段 |
| 静默截图 OCR | `⌥ + C` | 后台识别文字并直接拷贝至剪贴板，不弹窗（支持离线识别） |
| 访达选图 OCR | 可自定义 | 选中一张或多张本地图片直接提取文字 |
| 剪贴板 OCR | 可自定义 | 直接识别剪贴板中的图片文字，无需先保存为文件 |

</details>

除快捷键外，也支持通过 [PopClip](https://bobtranslate.com/guide/integration/popclip)、[AppleScript](https://bobtranslate.com/guide/integration/applescript) 与 [Raycast](https://bobtranslate.com/guide/integration/raycast) 调用 Bob。

更多使用教程与常见问题，请访问 [bobtranslate.com](https://bobtranslate.com)。

## 感谢

- 感谢 [硅基流动](https://cloud.siliconflow.cn/i/OAwHW5q0) 为 Bob 用户免费提供 Qwen3-8B 等大模型推理服务
- 感谢 [智谱](https://bigmodel.cn/) 为 Bob 用户免费提供 GLM-4-Flash 大模型推理服务
- 感谢 [@isee15](https://github.com/isee15/Capture-Screen-For-Multi-Screens-On-Mac) 提供最初版本截图功能的思路
- 感谢 [@可口可乐](https://github.com/wakewon) 长期帮忙解决用户反馈
- 感谢 [@ix4n33](https://github.com/IsaacXen) 不定期提供技术支持
- 感谢朋友们的赞赏 [赞赏列表](https://bobtranslate.com/general/reward)
- 感谢作者们发文支持 Bob（时间倒序）
  - @火山翻译：[双厨狂喜：Bob x 火山翻译梦幻联动！](https://mp.weixin.qq.com/s/c5zwcDsCgL10m_WdBiksEQ)
  - @奇客派：[macOS 翻译工具 Bob 大更新：支持更多翻译服务，增强 OCR 功能](https://sspai.com/post/62721)
  - @鹿額：[截图/划词/输入都能查，快捷高效的 macOS 翻译工具: Bob](https://sspai.com/post/58249)
  - @Newlearnerの自留地：[Bob：一款 macOS 全局翻译软件，支持划词翻译和截图翻译](https://t.me/NewlearnerChannel/3329)

## 优秀软件推荐

- [uPic：一个强大的图床工具](https://github.com/gee1k/uPic)
- [MWeb Pro：专业的 Markdown 写作、记笔记、静态博客生成软件](https://zh.mweb.im/)
- [Picsee：专业的图片采集收藏、照片整理标记、查找查看、分享协同软件](https://picsee.chitaner.com)
- [赤友 NTFS 助手：Mac 用户最喜欢的 NTFS for Mac 读写软件](https://aibotech.cn/ntfs-for-mac/)
- [赤友右键超人：Mac 右键快捷操作工具，集合右键新建文件、卸载软件、压缩文件、剪切、截图录屏超多功能，一键快速搞定！](https://aibotech.cn/right-click-menu/)

---

<p align="center">
  <sub>
    <a href="https://bobtranslate.com">官方网站</a> ·
    <a href="https://bobtranslate.com/general/privacy">隐私政策</a> ·
    <a href="https://bobtranslate.com/general/terms">使用条款</a> ·
    <a href="https://bobtranslate.com/general/contact">联系我们</a>
  </sub>
</p>
