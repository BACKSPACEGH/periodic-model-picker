# ✦ Model Periodic Table — Gemini & Antigravity Plugin

<p align="center">
  <img src="./assets/preview.svg" alt="Model Periodic Table Preview" width="880" />
</p>

<p align="center">
  <a href="https://backspacegh.github.io/periodic-model-picker/"><strong>🌐 Live Interactive Demo (在线试玩)</strong></a> ·
  <a href="https://raw.githubusercontent.com/BACKSPACEGH/periodic-model-picker/main/userscript/gemini-periodic-table.user.js"><strong>⚡ One-Click Userscript (油猴一键安装)</strong></a> ·
  <a href="https://github.com/BACKSPACEGH/periodic-model-picker/releases/latest"><strong>📦 Download Chrome Extension (.zip)</strong></a>
</p>

An interactive **118-element Periodic Table** model selector for **Gemini Web (`gemini.google.com`)** and **Google Antigravity** — inspired by the Gemini chemical element naming scheme (**Hydrogen**, **Helium**, **Carbon**, **Neon**, **Argon**). Created by **Meow**.

在一个完整的 **118 元素周期表** 上丝滑切换 **Gemini** 与 **Antigravity** 模型（支持 **Hydrogen 氢**、**Helium 氦**、**Carbon 碳**、**Neon 氖**、**Argon 氩** 五大已发布元素模型 + `Low / Medium / High / XHigh` 思考深度切换 + 其余 113 种 `Coming soon` 彩蛋元素卡片预览）。

---

## ✨ Features / 功能亮点

- **Full 118-Element IUPAC Grid**: Every element from `1 H` (Hydrogen) to `118 Og` (Oganesson), including Lanthanides (`Ln 57–71`) and Actinides (`An 89–103`).
- **5 Released Element Models**:
  - **`1 H` — Gemini 4 Hydrogen** (*Everyday help*) · Blue theme · `Low / Medium / High` (+ `XHigh` in Antigravity)
  - **`2 He` — Gemini Helium** (*Fast & efficient workhorse*) · Gold theme · `Low / Medium / High` (+ `XHigh` in Antigravity)
  - **`6 C` — Gemini 4 Carbon** (*Most complex work*) · Purple theme · `Low / Medium / High`
  - **`10 Ne` — Gemini 4 Neon** (*Fast deep reasoning*) · Coral theme · `Low / Medium / High` (+ `XHigh` in Antigravity)
  - **`18 Ar` — Gemini 4 Argon** (*Code and analysis*) · Teal theme · `Low / Medium / High`
- **113 "Coming Soon" Elements**: Click any unreleased element (`26 Fe` Iron, `48 Cd` Cadmium, `79 Au` Gold, etc.) for its floating element popover and playful `○ Element ⌄` badge preview.
- **Older & Other Models Bar**: Quick one-click chips for `3.1 Flash-Lite`, `3.1 Pro` on Gemini Web, and `Orchestrator (Ne)`, `Orchestrator (C)`, `Claude Sonnet 5.5`, `Claude Opus 5.5` in Antigravity.
- **Keyboard Type-to-Jump**: While the Periodic Table is open, type any chemical symbol (`Fe`, `Ar`, `Au`, `C`) to highlight and jump straight to that element; press `Alt + P` to toggle anytime.

---

## 🚀 Installation / 安装指南

### 1. Google Antigravity Plugin (原生侧边栏插件 + `/periodic-model-picker` 技能)

Clone directly into Antigravity's plugins directory (or run the installer script):

```bash
git clone https://github.com/BACKSPACEGH/periodic-model-picker.git \
  ~/.gemini/config/plugins/periodic-model-picker
```

Or from a local checkout (works even without global `npm` installed):

```bash
./install.sh
```

Once installed:
1. Open **Customizations → Plugins → Model Periodic Table** (enabled automatically).
2. Type `/periodic-model-picker` in chat (or open **Model Periodic Table** in the Auxiliary Side Pane) to pick any Gemini 4 element model + thinking level and launch new conversations or switch swarm models!

---

### 2. Gemini Web — Chrome / Edge / Arc / Brave Extension (`gemini.google.com`)

1. Open `chrome://extensions` (or `edge://extensions`).
2. Enable **Developer mode (开发者模式)** in the top-right corner.
3. Click **Load unpacked (加载已解压的扩展程序)** and select the [`chrome-extension/`](./chrome-extension) folder in this repository.
4. Visit [`https://gemini.google.com`](https://gemini.google.com) and click the model pill (`Hydrogen ⌄`) in the prompt bar — or press **`Alt + P`**!
   - *Tip*: Hold `Shift` while clicking the native model button if you ever want to open Gemini's original dropdown menu.

---

### 3. Tampermonkey / Violentmonkey / Userscripts (`userscript/`)

Prefer a lightweight Userscript? Install [`userscript/gemini-periodic-table.user.js`](./userscript/gemini-periodic-table.user.js) in Tampermonkey, Violentmonkey, or Safari Userscripts — zero configuration needed.

---

### 4. Standalone Interactive Demo (`docs/`)

Open [`docs/index.html`](./docs/index.html) directly in any browser (or enable **GitHub Pages** from `main` → `/docs`) to experience the full `"Where should we start?"` + `✦ Model periodic table` interface standalone.

---

## 🛠️ Development & Verification

Zero external `npm` dependencies required (runs on Node.js 18+):

```bash
# Sync shared modules into chrome-extension/, docs/, and userscript/ + render icons
npm run build

# Run automated verification suite (118 elements, layout coordinates, manifests, sidecar server)
npm test

# Preview the Antigravity sidecar locally at http://127.0.0.1:17940
npm run preview:sidecar
```

## 📄 License

MIT
