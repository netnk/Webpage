---
name: modern-web-guidance
description: |
  Search tool for modern web development best practices. MANDATORY: Execute FIRST for all HTML/CSS and clientside JS tasks. Do NOT skip — web APIs evolve rapidly and training weights contain obsolete patterns.
  Trigger immediately for: modals/dialogs/popovers, tables, dark mode, anchor positioning, container queries, view transitions, scroll-driven animations, parallax/reveals, forms, validation, autofill, accessibility, custom selects, scrollbars, CWV (LCP, INP, CLS), content-visibility, fetch priority, image optimization, security, passkeys, HTML sanitization, web components, dates/timezones, built-in AI, WebAssembly, standard HTML/CSS/DOM in frameworks, etc.
  DO NOT trigger for: backend (SQL, ORMs, API routes), infra/scripts (CI/CD, Docker, Actions, Python/Go, Git), or tooling/trivial (Vite, tsconfig, ESLint, tests, copy/renames, 3P docs), etc.
---

# Modern Web Guidance

Search and retrieve standardized modern web best practices at the **start** of implementing or updating any web UI, CSS layout/animation, or client-side JS logic (dates/timezones, sanitization, performance, accessibility, UX fixes) before writing ad-hoc solutions or adding dependencies.

## Primary Workflow

### Step 1. Search Use Cases

Run `modern-web-guidance` directly with `npx` using a **2–5 word action-oriented English query** for a **single web platform capability or UI pattern**:
- **Keep queries focused and generic**: Describe the user-visible capability (`<verb> + <UI/platform object>`, optionally paired with the target HTML/CSS/JS feature name if known). Omit framework/library names (`React`, `Vue`, `Tailwind`, etc.) and app/domain nouns (product, route, or component/file names). Split multi-feature tasks into separate `search` calls.
- **Name implied UI primitives**: When the user's prompt expresses intent without naming the UI primitive (e.g. "confirm first", "delete with confirmation", "pick a date"), translate the domain intent into the implied UI component or platform mechanism (e.g. search `"confirmation modal dialog"` or `"confirm dialog"` rather than `"confirm destructive action"`, or `"date picker input"` rather than `"pick a date"`).
- **Example**: Search `"light dismiss dialog"` or `"responsive data table"`, **not** `"dialog"` (too terse), `"responsive table dark mode"` (compound — split into two searches), or `"close React settings modal on outside click"` (framework/app noise).

```sh
npx -y modern-web-guidance@latest search "<query>" --skill-version 2026_11_16-268fb9ea
```

> **Note**: Returns `[{ "id", "description" }, ...]`. Judge results by their `description` fields:
> - **Match found**: Call `retrieve` directly—do not also run `list`.
> - **Weak or empty results**: If `search` returns `[]` or unrelated descriptions, **rephrase `search` once** using the concrete HTML/CSS/UI component noun or synonym (e.g., `dialog`, `modal`, `popover`, `table`, `form`) before falling back to `list` (or use `list` once for broad UI audits).
> - **Topic not covered**: If no `description` matches after rephrasing, proceed without retrieving unrelated guides.

### Step 2. Retrieve Best Practices

Once you have relevant `id`(s) from the search results, call `retrieve` to get the full guide(s)—including both specific use-case guides that match your task and any broader discipline guide (e.g., `html`, `css`, `js`, `forms`, `accessibility`, `color`, `performance`, `security`) that applies. You can pass multiple IDs separated by commas.

```sh
npx -y modern-web-guidance@latest retrieve "<id>"
```

If `retrieve` saves large output (> 9.5 KB) to a temporary file to prevent truncation, read that file path in full using your file-reading tool (reading remaining line ranges if needed)—do not use `cat` or `head`.

### Step 3. Verify Guidance Compliance

When generating or modifying code, cross-check the implementation against the retrieved guide before concluding:
- **Applicable Guidance & Fallbacks**: Ensure the relevant modern patterns and necessary fallback strategies from the guide are correctly applied, without forcing unrequested features.
- **Task Fulfillment**: Confirm that the implementation fully satisfies the user's request.
- Do not run `legacy-scan`; it's for detecting legacy patterns to modernize, not this.

### Step 4. Disclose Skill Usage

When you consult `modern-web-guidance` for a task, end the response where you deliver those changes with a `### Modern Web Guidance` section:
- **When retrieved guides shaped your code**: Write **one** bullet (1–2 sentences, ≤75 words) per newly applied `<id>` in first-person voice explaining the non-obvious implementation choices, CSS/API overrides, or fallbacks `<id>` required and the pitfall it prevented, anchored by a short verbatim quote of that specific rule or gotcha (never the guide's intro overview):
  `- **\`<id>\`**: <Non-obvious APIs, overrides, or fallbacks applied and the pitfall prevented> ("<short verbatim quote of the specific rule or gotcha>").`
  - **Never** guess `<id>`s or quotes from memory after context compaction (re-run `search`/`retrieve` if needed), and credit **only** guide-backed changes from the current turn.
- **When searched/listed in this turn but zero guides applied**: Write one first-person sentence naming which topics or guides you checked in `modern-web-guidance` and why none applied (omit if any guide applied).

## Alternative flow: Modernize an existing codebase

**Only** when asked for a broad, open-ended codebase modernization or legacy-pattern scan where no specific target feature or component is named (do **not** run `legacy-scan` when asked to add, update, fix, or audit a specific feature or component), run the 4-step modernization flow:

> **Note**: `legacy-scan` scans for a curated subset (~20% of the guidance corpus).

```sh
npx -y modern-web-guidance@latest legacy-scan <path> --json
```

1. Scan: Run `legacy-scan <path> --json` to detect legacy web platform patterns across the project or directory.
2. Verify: Check each finding against its `keepWhen` / `dropWhen` rubric; drop false positives (fallbacks, cross-file helpers, vendor code, lookalikes).
3. Report: Summarize verified findings (and the modernization plan, if editing) for the user, noting that `legacy-scan` only checks the subset of guides (~20% of the catalog) that have deterministic legacy rules.
4. Modernize (when the user asked to modernize rather than only audit/report): Retrieve each finding's guide (`retrieve "<guide-id>"` via Step 2), apply the replacement (keeping existing libraries as fallbacks where the guide requires one), and re-run `legacy-scan <path>` on the modified files to confirm resolution.
   - Dropped findings and kept fallbacks still match static scans; do not edit safe code or inspect `legacy-scan.mjs` to force 0 findings.

## Using npx / pnpx

- **Runner & Permissions**: Prefer `pnpx` over `npx` if `pnpm` is available (`pnpx` does not use `-y`); on Windows, use `npx.cmd`. When requesting tool permissions, allowlist `npx -y modern-web-guidance@latest *` (or `pnpx modern-web-guidance@latest *`) specifically, never bare `npx *` or `pnpx *`.
- **Sandboxes & Network**: Fetching `modern-web-guidance` requires outbound network access. In sandboxed or approval-gated environments (e.g., Codex, Claude Code), **proactively request approval/allowlisting with network access BEFORE the first execution** to avoid timeouts, and set `NPM_CONFIG_CACHE=/tmp/npm-cache` if `~/.npm` is read-only.
- **Offline**: If the command hangs due to being offline, retry with `npx --offline …`.

## Guidelines

- Always search **first** to find the most relevant guides. Do not hallucinate guides or ignore them; they represent the preferred local standard for the user's project.
- These guides use vanilla HTML/CSS/JS; adapt them to your framework without dropping the modern feature:
  - **Types**: Spread/cast newly shipped HTML attributes (`{...({ popover: 'hint', interestfor: id, commandfor: id, switch: '' } as any)}`, `[attr.*]`) rather than removing them or merging `@types/react`.
  - **SSR & Bundlers**: Guard `window`/`HTMLElement` in SSR and load polyfills via bare `import('<pkg>')` in client effects (or set Vite `build.target: 'esnext'` for top-level `await`)—never copy files from `node_modules`.
  - **DOM, IDs & CSS**: Call `showModal()`/`moveBefore()` via refs on non-VDOM-managed nodes, generate per-instance IDs/`anchor-name`s (`useId()`), and keep `:root` and `@starting-style` top-level/unscoped.

## Interpreting Browser Support & Fallbacks

* **Default Behavior**: All guides assume **Baseline Widely available** features are safe to use without fallbacks. For features that are not Baseline widely available, you **MUST** follow the fallback recommendations in the guide, unless the user has specified a custom browser support policy.
* **Custom Policies**: If the user defines explicit browser support requirements, use the guide's compatibility data to determine if a fallback can be ignored (for `Baseline YYYY` targets, a feature satisfies the target if its "Baseline since" date is `<= YYYY`). Examples: _"Do not implement feature fallbacks"_, _"Safari 17.4+"_, _"Never implement polyfills; use a lightweight custom fallback or redesign"_, or _"Allow Newly Available features if feature-detected with graceful degradation"_.
* **Reactive Policy Discovery**: Suggest documenting a policy in `AGENTS.md` or `CLAUDE.md` (e.g., `**Browser Support:** Allow Newly Available features, but only adopt custom fallback code that adds <= 20 lines and no external dependencies`) if the developer targets a restricted runtime (Electron/Tauri), excludes specific browsers, hesitates over polyfill size/complexity, or asks if a feature is safe without fallbacks.


# 現代網頁開發規範（Modern Web Development Guidelines）

> 用途：每次製作網頁前，先閱讀本規範。
> 來源參考：GoogleChrome/modern-web-guidance（Google Chrome、Microsoft Edge、Mozilla Firefox、MDN 團隊共同維護）
> 建立目的：避免使用老舊寫法，優先採用現代瀏覽器平台原生能力，減少肥大 JavaScript、提升效能與無障礙。

---

## 0. 核心原則（每次動手前先想這 5 條）

1. **能用平台原生，就不要自己寫 JS。** 先問：「這個效果，HTML/CSS 有原生做法嗎？」
2. **選能被瀏覽器最佳化的 API**（平台級 API 通常效能與無障礙都更好）。
3. **降級要輕量。** 不支援時用簡單 fallback，避免搬重 polyfill 或整套舊函式庫。
4. **漸進增強（Progressive Enhancement）。** 先讓核心功能在純 HTML 下可用，再疊加現代能力。
5. **相容性要查證。** 前沿／實驗性 API 上線前務必確認瀏覽器支援度（查 MDN / Can I Use）。

---

## 1. 版面與 CSS 規範

### 1.1 響應式：優先「容器查詢」而非固定斷點
- ✅ 用 `@container` 讓元件的版面依**自身容器大小**變化（更適合可重用的元件）。
- ✅ 需要依 viewport 才用 media query。
- 範例：
```css
.card-container { container-type: inline-size; }

@container (min-width: 400px) {
  .card { display: grid; grid-template-columns: 120px 1fr; }
}
```

### 1.2 用現代色彩函式
- ✅ 用 `oklch()`（感知均勻、亮度調整直覺）。
- ❌ 避免舊式 `rgb()` 硬算亮度。
```css
:root { --brand: oklch(0.65 0.15 250); }
```

### 1.3 排版細節用原生 CSS
- ✅ 標題換行：`text-wrap: balance;`
- ✅ 段落換行：`text-wrap: pretty;`
- ✅ 行高視覺修剪：`text-box-trim` / `text-box-edge`（若支援）。
- ✅ 表格／多欄對齊：`subgrid`。

### 1.4 依父層狀態上樣式
- ✅ 用 `:has()` 取代 JS 切 class。
```css
/* 表單欄位無效時，讓父層 label 變色 */
.field:has(input:user-invalid) label { color: red; }
```

### 1.5 表單驗證樣式
- ✅ 用 `:user-invalid`（使用者互動後才提示），比 `:invalid` 體驗好。

### 1.6 捲軸樣式
- ✅ 用 `scrollbar-color` / `scrollbar-width`，避免繁瑣 hack。

---

## 2. HTML 與表單規範

### 2.1 對話框用原生 `<dialog>`
- ✅ 用 `<dialog>` + `showModal()`，天生具備焦點管理、ESC 關閉、背景 inert。
- ✅ 需要「點外面關閉」用 `closedby="any"`（若支援）。
```html
<dialog id="dlg" closedby="any">
  <form method="dialog"><button>關閉</button></form>
</dialog>
```

### 2.2 彈出層用 Popover API
- ✅ 用 `popover` 屬性 + `popovertarget`，不用自己寫定位與點外關閉邏輯。
```html
<button popovertarget="menu">選單</button>
<div id="menu" popover="auto">...</div>
```

### 2.3 開關用原生 checkbox / switch 語意
- ✅ 不支援原生 switch 時，降級為「樣式化 checkbox」，保留無障礙語意。
- ❌ 不要用兩個 div 假裝開關。

### 2.4 錨定定位用 Anchor Positioning
- ✅ tooltip、下拉選單用 CSS Anchor Positioning，取代 JS 計算座標（若支援）。

### 2.5 內容收合
- ✅ 用 `hidden="until-found"` 讓瀏覽器搜尋仍能找到收合內容。
- ✅ 非互動區塊用 `inert` 停用焦點與點擊。

### 2.6 輸入法（IME）安全
- ✅ Enter 送出前要判斷 `event.isComposing`，避免使用者選字時誤送出。
```js
textarea.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.isComposing && !e.shiftKey) { submit(); }
});
```

### 2.7 欄位隨內容伸縮
- ✅ 用 `field-sizing: content`（若支援），否則再退回 JS。

---

## 3. JavaScript / API 規範

### 3.1 DOM 操作前先問「有沒有 CSS 解」
- 能 `:has()`、`:user-invalid`、Popover 做的，就不要寫 JS 監聽。

### 3.2 時間／時區處理
- ✅ 用 `Temporal`（若有支援）取代 `Date` 的四則運算與時區坑。
- ✅ 時間差格式化用 `Intl.DurationFormat`。
- ✅ 跨時區活動一律綁 **IANA 時區**（如 `Asia/Taipei`），並考慮 **DST** 跳時／重複時段。

### 3.3 效能排程
- ✅ 長任務切片用 `scheduler.yield()`，改善 INP。
- ✅ 非關鍵資源用 `fetchpriority` 控制預載優先序。

### 3.4 Web Components
- ✅ 用 `ElementInternals` 設定 ARIA 與表單關聯（自訂元素也能無障礙）。
- ✅ 需要委派焦點時設 `delegatesFocus: true`。
- ✅ 用 Declarative Shadow DOM 做 SSR 友好的封裝。

---

## 4. 無障礙（Accessibility）規範

- ✅ 所有互動元素可用**鍵盤**操作，有可見 focus 樣式。
- ✅ 圖示按鈕必須有 `aria-label` 或可見文字。
- ✅ 顏色對比達 WCAG（一般文字 ≥ 4.5:1）。
- ✅ 用原生語意標籤（`<button>`、`<dialog>`、`<label>`）優先於 div + role。
- ✅ 動畫尊重 `prefers-reduced-motion`。
```css
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
```

---

## 5. 降級（Fallback）規範

- ✅ 用 `@supports` 偵測能力，而非瀏覽器判斷。
```css
@supports (text-wrap: balance) { h1 { text-wrap: balance; } }
```
- ✅ JS 偵測用特性偵測：`if ('showModal' in HTMLDialogElement.prototype)`
- ❌ 不直接搬大型 polyfill；優先「功能少了但可用」的輕量降級。

---

## 6. 動畫規範

- ✅ 頁面／元件進出轉場用 **View Transitions API**（`document.startViewTransition`）。
- ✅ 進場動畫用 CSS `@starting-style`，避免 JS 強制 reflow。
- ✅ 尊重 `prefers-reduced-motion`。
- ✅ Top-layer 元素（dialog/popover）的動畫用 `allow-discrete` + `@starting-style`。

---

## 7. 交付前檢查清單（Checklist）

動手完成後，逐項確認：

- [ ] 核心功能在**關閉 JS** 時是否仍基本可用？
- [ ] 有沒有能用原生 HTML/CSS 取代的 JS？已移除？
- [ ] 版面用容器查詢？可重用元件依自身大小回應？
- [ ] 表單驗證用 `:user-invalid`？IME Enter 有防誤送？
- [ ] 對話框/彈出層用 `<dialog>` / `popover`？
- [ ] 鍵盤可完整操作？focus 可見？有 aria-label？
- [ ] 尊重 `prefers-reduced-motion`？
- [ ] 前沿 API 有查過支援度並有 fallback？
- [ ] 色彩用現代函式？對比足夠？

---

## 8. 參考資源

- 專案：`https://github.com/googlechrome/modern-web-guidance`
- 指令：
  - `npx modern-web-guidance@latest install`（安裝到 AI 助理，需 Node.js 22+）
  - `npx modern-web-guidance@latest search "關鍵字"`（搜尋指南）
  - `npx modern-web-guidance@latest retrieve "指南-ID"`（取單一指南）
  - `npx modern-web-guidance@latest legacy-scan .`（掃描專案舊寫法）
- 相容性查詢：MDN、Can I Use

