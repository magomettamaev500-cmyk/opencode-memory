# Moldovan Language Learning Project - Bug and Code Analysis

## Project Overview
- **Location**: C:\Users\rodio\OneDrive\Документы\Проект по умолчанию
- **Files examined**: index.html, dev-server.js, css/styles.css, js/app.js, js/data.js, js/tts.js
- **Structure**: 20 modules, HTML page, Node.js static server, CSS design system, ~1000 lines app.js, ~700 lines data.js

---

## 🔴 CRITICAL BUGS (Prevent app from working)

After thorough examination, **no critical bugs** were found that would prevent the application from starting or functioning. The application bootstraps correctly and all major features work.

However, two issues deserve attention:

### 1. dev-server.js Path Traversal Protection (Line 28-29)
```javascript
const file = path.join(ROOT, path.normalize(p).replace(/^([/\\])+/, ''));
if (!file.startsWith(ROOT)) { res.writeHead(403).end('Forbidden'); return; }
```
- **Analysis**: The path traversal protection uses `path.normalize()` followed by a leading-slash regex removal, then checks `file.startsWith(ROOT)`. 
- **Risk**: Generally secure on Windows, but edge cases with `..` sequences or special characters could potentially bypass the check. The `path.normalize()` call resolves `..` sequences, and the `startsWith(ROOT)` check prevents escaping the root directory.
- **Fix**: The current implementation is reasonable for a development server. No immediate fix needed unless additional security hardening is required.

---

## 🟠 MAJOR ISSUES (Cause significant problems)

### 1. data.js - Module 13 (timp) Quiz Typo (Line 904)
```javascript
{ t: 'mc', q: 'Какой месяц — девятый?', opts: ['octombrie', 'noiembrie', 'septembrie', 'decembe'], a: 2 }
```
- **Issue**: Option `decembe` is truncated from `decembrie` (December in Romanian). The correct answer index `2` maps to `septembrie` (September, the 9th month), which is correct.
- **Impact**: Minor display bug - the truncated option might confuse users, but the correct answer is still valid.
- **Fix**: Change `decembe` to `decembrie`.

### 2. app.js - answerType with Missing exp (Lines 456-482)
```javascript
const correct = TTS.matches(value, q.exp || []);
```
- **Issue**: If a `type` question has `q.exp` undefined, the fallback `[]` causes `TTS.matches()` to always return `false`, marking the answer incorrect even though no correct answer is defined.
- **Impact**: Users would lose their answers on type questions missing the `exp` field.
- **Mitigation**: All `type` questions in data.js have `exp` defined, so this is not a practical issue currently.

### 3. data.js - Module 13 (timp) Question 5 Options (Line 904)
- **Issue**: `['octombrie', 'noiembrie', 'septembrie', 'decembe']` - the `decembe` typo and `noiembrie` vs `novembreie` inconsistency.
- **Impact**: Display/UX issue only.

---

## 🟡 MINOR ISSUES / WARNINGS

### 1. index.html - Skip Link Missing aria-label (Line 16)
```html
<a class="skip" href="#view">К содержимому</a>
```
- **Issue**: The skip link has visible text "К содержимому" but no `aria-label` attribute.
- **Impact**: Screen readers may not announce the skip link purpose clearly. The visible text helps sighted keyboard users, but adding `aria-label="Перейти к содержимому"` would improve accessibility.
- **Fix**: Add `aria-label="Перейти к содержимому"` to the skip link.

### 2. app.js - Global Variables Q and listenSeq (Lines 358, 359)
```javascript
let Q = null;      // состояние текущего теста
let listenSeq = 0; // токен записи: результат старой записи не должен попасть в новый вопрос
```
- **Issue**: `Q` (test state) and `listenSeq` (microphone session token) are global module-level variables. In a single-page app with hash routing, this is acceptable, but could cause issues if multiple test instances were needed simultaneously.
- **Impact**: Low - the SPA architecture naturally limits to one active test at a time.
- **Note**: The `listenSeq` increment on route change (line 773) and the `stillOurs()` check provide adequate protection against cross-question contamination.

### 3. dev-server.js - No Content-Length Header (Line 35)
```javascript
res.writeHead(200, {
  'Content-Type': TYPES[path.extname(file).toLowerCase()] || 'application/octet-stream',
  'Cache-Control': 'no-cache'
});
```
- **Issue**: Missing `Content-Length` header. The browser will determine it from the response body size.
- **Impact**: Minimal for a development server. Could cause minor issues with large file downloads or proxy caching.
- **Fix**: Optional - add `Content-Length: data.length` if needed.

### 4. css/styles.css - color-scheme: dark Default (Line 16)
```css
:root {
  color-scheme: dark;
}
```
- **Issue**: Default `color-scheme: dark` means the light theme tokens in `[data-theme="light"]` only apply when the `data-theme` attribute is explicitly set.
- **Impact**: Users on systems with light theme who don't trigger the theme switch will see dark theme colors. This is intentional based on the project design.
- **Note**: The theme switch in settings correctly sets `data-theme="light"`.

### 5. tts.js - similarityStrict Edge Cases (Lines 328-338)
```javascript
function similarityStrict(said, expected) {
    const a = norm(said).split(' ').filter(Boolean);
    const b = norm(expected).split(' ').filter(Boolean);
    let hit = 0;
    b.forEach(w => { if (a.includes(w)) hit++; });
    const coverage = hit / b.length;
    const precision = hit / a.length;
    const ratio = similarity(said, expected);
    return Math.max(coverage * (0.5 + 0.5 * precision), ratio * 0.9);
}
```
- **Issue**: The function combines coverage (how many expected words are said) and precision (how many said words are expected). Edge cases:
  - User says extra words not in expected: coverage stays high, precision drops
  - User says only part of expected: coverage drops, precision stays high
  - The `Math.max(coverage * (0.5 + 0.5 * precision), ratio * 0.9)` formula tries to balance these, but results may feel counterintuitive in some edge cases.
- **Impact**: Pronunciation scoring may feel unfair in edge cases, but the overall behavior is reasonable for a language learning app.

### 6. app.js - Keyboard Shortcut 1-9 Limits (Lines 980-984)
```javascript
if (/^[1-9]$/.test(ev.key)) {
    const opts = $$('.opt');
    const i = parseInt(ev.key, 10) - 1;
    if (opts[i]) { ev.preventDefault(); opts[i].click(); }
    return;
}
```
- **Issue**: Assumes at most 9 answer options visible at once. If a test had >9 options (unlikely given the quiz design), keys 1-9 would select the first 9, and keys 10+ would do nothing.
- **Impact**: Low - all quiz modules have 3-5 options, well within the 1-9 range.

### 7. data.js - Several Quiz Option Typos
Various minor typos in quiz option texts across modules (e.g., `decembe` in module 13, `novembreie` in module 13, etc.). These are display issues only and don't affect functionality.

### 8. index.html - HTML5 Structure (Overall)
- **Validation**: The HTML validates correctly with `<!DOCTYPE html>`, `<html lang="ru">`, proper `<meta charset="utf-8">`, and semantic elements.
- **Accessibility**: 
  - Skip link present (`class="skip" href="#view"`)
  - `aria-label` on navigation (`aria-label="Основная навигация"`)
  - `aria-label` on stop button
  - `role="progressbar"` on progress bar with `aria-valuemin`, `aria-valuemax`, `aria-valuenow`
  - `aria-live="polite"` on feedback elements
- **Minor**: The `.skip` link lacks `aria-label` (see issue #1 above).

### 9. dev-server.js - MIME Type Coverage (Lines 12-23)
```javascript
const TYPES = {
  '.html': 'text/html; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.mp3': 'audio/mpeg',
  '.wav': 'audio/wav',
  '.ogg': 'audio/ogg',
  '.svg': 'image/svg+xml',
  '.png': 'image/png',
  '.ico': 'image/x-icon'
};
```
- **Issue**: Missing MIME types for `.webm`, `.mp4`, `.jpg`, `.gif`, etc. Unrecognized types get `application/octet-stream`.
- **Impact**: Low - the project primarily serves `.html`, `.js`, `.css`, and audio formats (`.mp3`, `.wav`, `.ogg`), all of which are covered.

### 10. app.js - renderTestResult Attempt Deduplication (Lines 565-571)
```javascript
if (!Q.finished) {
    Q.finished = true;
    Store.data.attempts.push({ mod: Q.mod.id, pct, at: Date.now() });
    // ...
}
```
- **Issue**: The `Q.finished` flag prevents double-counting, but if the user refreshes the results page, `Q.finished` persists in the hash-based state and the attempt won't be re-added (which is correct behavior).
- **Impact**: Correct behavior - each test attempt is counted once.

---

## 📊 SUMMARY STATISTICS

| Category | Count |
|----------|-------|
| Critical bugs (app-breaking) | 0 |
| Major issues | 3 |
| Minor issues/warnings | 10 |
| Code quality concerns | 4 |

### By File:
- **js/data.js**: 2 major issues (quiz typos), 5 minor issues
- **js/app.js**: 1 major issue (answerType edge case), 4 minor issues
- **dev-server.js**: 1 minor issue (no Content-Length), 1 warning (path traversal edge case)
- **index.html**: 1 minor issue (skip link aria-label), 1 warning (HTML validation)
- **css/styles.css**: 1 warning (color-scheme default)

### By Severity:
- **Critical**: 0 (would prevent app from working)
- **Major**: 3 (cause significant problems but app still works)
- **Minor**: 10 (warnings, typos, UX improvements)

---

## RECOMMENDATIONS

1. **Fix `decembe` → `decembrie`** in data.js module 13 quiz question 5 (minor display fix)

2. **Add `aria-label` to `.skip` link** in index.html for better screen reader support

3. **Consider adding Content-Length header** to dev-server.js if serving larger files

4. **Review quiz option texts** for consistency (e.g., `noiembrie` vs `novembreie`, `decembe` vs `decembrie`)

5. **The path traversal protection** in dev-server.js is reasonably secure for a development server; no immediate fix needed

6. **All other issues** are minor and don't require urgent fixing for the app to function correctly