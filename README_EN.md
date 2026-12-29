<div align="center">
  <img src="assets/bob-logo.webp" width="120" alt="Bob Logo" />
  <h1>Bob</h1>
  <p>
    <strong>macOS menu bar app for AI translation &amp; OCR — instant, always one shortcut away</strong>
  </p>
  <p>
    <a href="README.md">简体中文</a> / <strong>English</strong>
  </p>
  <p>
    <a href="https://bobtranslate.com">Website</a> ·
    <a href="https://bobtranslate.com/guide/">Docs</a> ·
    <a href="https://bobplugin.ripperhe.com">Plugins</a> ·
    <a href="https://bobtranslate.com/general/contact">Contact</a>
  </p>
  <p>
    <a href="https://apps.apple.com/app/id1630034110">
      <img src="assets/download-on-mac-app-store.svg" height="44" alt="Download on the Mac App Store" />
    </a>
  </p>
  <p>
    <sub>14-day free trial · One-time purchase · Maintained since 2019</sub>
  </p>
</div>

> [!NOTE]
> Bob is a closed-source commercial app for macOS 12.0+, distributed exclusively on the Mac App Store. This repository was previously used for issue tracking; for bug reports or feature requests, please visit [Contact Us](https://bobtranslate.com/general/contact). *(Official documentation is currently maintained in Chinese.)*

## Preview

### Multi-Service Translation

Trigger translation via text selection, screenshot, or manual input from any app to compare multiple translation engines side by side, with AI Markdown rendering, TTS playback, favorites, and an offline dictionary.

<p align="center">
  <img src="assets/translate-screenshot.webp" alt="Bob Multi-Service Translation" width="760" />
</p>

### In-Image Translation

Capture any region on screen and overlay translated text in place while preserving layout as closely as possible. Toggle the original image or switch OCR / translation engines from the floating toolbar.

<p align="center">
  <img src="assets/image-translate-screenshot.webp" alt="Bob In-Image Translation" width="760" />
</p>

### Offline OCR

Extract text from images completely offline with smart paragraph segmentation, continuous recognition, QR code detection, and batch Finder image OCR.

<p align="center">
  <img src="assets/ocr-screenshot.webp" alt="Bob Offline OCR with Smart Segmentation" width="760" />
</p>

## Key Features

- **Multiple Translation Triggers**: Supports selection, screenshot, manual input, and clipboard translation, with automatic language detection and camelCase / snake_case splitting
- **In-Image Translation**: Capture any region on screen and overlay translated text in place while preserving layout as closely as possible — ideal for foreign webpages, UIs, charts, or comics
- **Silent Translation**: Translate and replace text in place without popping up a window — supports both **Silent Selection** (replace only selected text) and **Silent Input Box** (replace the entire input box without selecting)
- **Multi-Service Comparison & Dictionary**: Run up to **12 translation services** simultaneously to compare results; includes an offline concise English-Chinese dictionary, translation history, and favorites
- **AI Markdown Rendering**: Render headings, lists, code blocks, and tables in AI translation output directly inside the window (macOS 13+)
- **Screenshot & Silent OCR**: Supports Screenshot OCR, Silent Screenshot OCR (copies recognized text straight to clipboard with no popup), Finder Image OCR, and Clipboard OCR, with on-device offline recognition, continuous mode, QR code detection, and smart paragraph segmentation
- **Open Plugin Ecosystem**: Extend translation, OCR, and text-to-speech capabilities with custom JavaScript `.bobplugin` plugins — browse the [Community Plugin Directory](https://bobplugin.ripperhe.com)
- **Privacy-First & Offline Ready**: No account required — translation history, favorites, and third-party API keys stay local on your Mac. After downloading the required local resources and disabling online services, combine built-in offline OCR, offline dictionary, and **Ollama / LM Studio** to translate completely offline

## Supported Services

Bob includes built-in no-key free and local services, supports bringing your own API keys (some providers offer free tiers, subject to their current policies), and can be extended further via plugins:

- **Built-in / Local (No API Key)**: Apple Translate (macOS 12.3.1+, via Shortcuts), Offline Concise English-Chinese Dictionary, Zhipu GLM (built-in free `GLM-4-Flash`), SiliconFlow (built-in free `Qwen3-8B` / `GLM-4-9B-0414`), bilibili Translate, plus **Ollama / LM Studio** local models
- **Online Translation (BYOK)**: OpenAI, Claude, Gemini, DeepL, Google Translate, Microsoft Translator, Amazon Translate, Azure OpenAI, OpenRouter, Groq, Grok, DeepSeek, Qwen, Volcengine, Doubao, Kimi, ERNIE, Hunyuan, Alibaba, Baidu, Youdao, Caiyun, Niutrans, AIHubMix, SophNet, 302.AI, Gitee AI
- **OCR**: On-device Offline OCR (built-in), Google OCR, Baidu OCR Trial (built-in), Volcengine OCR, Tencent OCR, Baidu OCR, Youdao OCR, plus custom OCR plugins
- **Text-to-Speech (TTS)**: Offline TTS (built-in), Google TTS, Microsoft TTS, Volcengine TTS, Tencent TTS, plus custom TTS plugins

For the full service list, free tier details, and API key setup guides, see the [Service Configuration Guide](https://bobtranslate.com/guide/advance/service).

## Shortcuts & Integrations

Bob lives in your macOS menu bar and can be triggered instantly from any app with global shortcuts:

<details>
<summary><strong>View all default shortcuts</strong> (Selection / Screenshot / In-Image / Silent Translate / OCR)</summary>

<br />

| Feature | Default Shortcut | Description |
| :---: | :---: | :--- |
| Selection Translate | `⌥ + D` | Select text in any app and press the shortcut to translate |
| Screenshot Translate | `⌥ + S` | Capture any region on screen to OCR and translate |
| Input Translate | `⌥ + A` | Type or paste text and press `Enter` to translate |
| In-Image Translate | Customizable | Capture an image region and overlay translated text in place while preserving layout |
| Silent Selection Translate | Customizable | Replace selected text in editable areas in place without a popup |
| Silent Input Box Translate | Customizable | Replace the entire input box without selecting, with no popup |
| Screenshot OCR | `⇧ + ⌥ + S` | Capture a region and open the OCR window for side-by-side review, continuous mode, and smart segmentation |
| Silent Screenshot OCR | `⌥ + C` | Recognize text in the background and copy straight to clipboard with no popup (works offline with built-in OCR) |
| Finder Image OCR | Customizable | Extract text from one or more selected image files in Finder |
| Clipboard OCR | Customizable | Recognize text directly from an image in your clipboard without saving it as a file |

</details>

Beyond shortcuts, Bob also integrates with [PopClip](https://bobtranslate.com/guide/integration/popclip), [AppleScript](https://bobtranslate.com/guide/integration/applescript), and [Raycast](https://bobtranslate.com/guide/integration/raycast).

For full guides and FAQs, visit [bobtranslate.com](https://bobtranslate.com).

---

<p align="center">
  <sub>
    <a href="https://bobtranslate.com">Website</a> ·
    <a href="https://bobtranslate.com/general/privacy">Privacy</a> ·
    <a href="https://bobtranslate.com/general/terms">Terms</a> ·
    <a href="https://bobtranslate.com/general/contact">Contact</a>
  </sub>
</p>
