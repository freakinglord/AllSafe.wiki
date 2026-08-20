# UI Mockup Style Reference

Dark-theme phone-shell mockup system used across AllSafe wiki mock files (R4, R5, R6…).
Copy the CSS block below into any new `Rn-mock.html` as-is; extend with feature-specific rules only.

---

## CSS Variables

```css
:root {
  --bg:       #0D1117;   /* page / phone background */
  --surface:  #161C24;   /* cards, dialogs, sheets   */
  --border:   #20293A;   /* dividers, outlines        */
  --text:     #E8EEF6;   /* primary text              */
  --muted:    #6B7A8D;   /* secondary text, icons     */
  --blue:     #4A79C4;   /* primary action / accent   */
  --orange:   #FF8800;   /* dirty / unsaved indicator */
  --error:    #FF453A;   /* destructive actions       */
  --snack-bg: #1A2233;   /* snackbar background       */
  /* page bg is slightly darker than --bg */
  /* body { background: #080C10; } */
}
```

Feature-specific additions used so far:

| Token | Value | Used in |
|---|---|---|
| `--amber` | `#FFB800` | R6 reuse warning |

---

## Base HTML Shell

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Rn — Feature · UI Mockups</title>
<style>
  /* paste full CSS here */
</style>
</head>
<body>
<h1>Rn — Feature · UI Mockups</h1>
<h2>Flow</h2>
<div class="flow"><!-- flow nodes --></div>
<h2>Screens</h2>
<div class="screens"><!-- screen-wrap blocks --></div>
</body>
</html>
```

---

## Component Snippets

### Phone shell
```html
<div class="screen-wrap">
  <div class="phone">
    <div class="notch"><div class="notch-pill"></div></div>
    <div class="appbar">
      <div class="appbar-title">🛡 <span>SAFE</span></div>
      <div class="appbar-actions"><span>💾</span><span>🔒</span><span>⋮</span></div>
    </div>
    <!-- content -->
  </div>
  <div class="screen-label">N · Label</div>
</div>
```

### Account tile
```html
<div class="account-tile">
  <div class="avatar">G</div>
  <div class="account-info">
    <div class="account-name">GitHub</div>
    <div class="account-sub">user@email.com</div>
  </div>
  <div class="chevron">›</div>
</div>
```

### Dialog (centered overlay)
```html
<div class="dialog-overlay" style="min-height:280px">
  <div class="dialog">
    <div class="dialog-title">Title</div>
    <div class="dialog-body">Body text.</div>
    <div class="dialog-actions">
      <button class="btn btn-ghost">CANCEL</button>
      <button class="btn btn-primary">OK</button>
    </div>
  </div>
</div>
```

### Bottom sheet
```css
/* add to feature CSS */
.sheet-overlay    { position: relative; flex: 1; display: flex; flex-direction: column; justify-content: flex-end; }
.bottom-sheet     { background: var(--surface); border: 1px solid var(--border);
                    border-radius: 16px 16px 0 0; padding: 16px 20px 20px; }
.sheet-handle     { width: 36px; height: 4px; background: var(--border);
                    border-radius: 2px; margin: 0 auto 14px; }
```

### Snackbar
```html
<div class="snackbar"><span class="snackbar-dot">✓</span> Message text</div>
```

### Flow node variants
```html
<div class="flow-node start">Start node</div>   <!-- blue border -->
<div class="flow-node warn">Warning step</div>  <!-- orange border -->
<div class="flow-node decision">Branch?</div>   <!-- muted, small -->
<div class="flow-node end">Terminal</div>        <!-- muted, small -->
<div class="arrow-h">→</div>                    <!-- horizontal connector -->
<div class="arrow-v">↓</div>                    <!-- vertical connector -->
```

### Buttons
```html
<button class="btn btn-ghost">CANCEL</button>
<button class="btn btn-primary">CONFIRM</button>
<button class="btn btn-danger">DESTROY</button>
```

---

## Full Base CSS

Paste this verbatim into new mock files. Only add rules; never modify these.

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: #080C10;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: var(--text);
  padding: 40px 24px;
}

h1 { font-size: 13px; letter-spacing: 3px; color: var(--muted);
     text-transform: uppercase; margin-bottom: 40px; }
h2 { font-size: 11px; letter-spacing: 2px; color: var(--muted);
     text-transform: uppercase; margin: 48px 0 20px; }

.flow { display: flex; gap: 0; align-items: flex-start; overflow-x: auto; padding-bottom: 8px; }
.flow-col { display: flex; flex-direction: column; align-items: center; gap: 8px; }
.flow-node { background: var(--surface); border: 1px solid var(--border); border-radius: 8px;
             padding: 10px 14px; font-size: 12px; text-align: center; white-space: nowrap; min-width: 130px; }
.flow-node.start    { border-color: var(--blue); color: var(--blue); }
.flow-node.warn     { border-color: var(--orange); }
.flow-node.end      { border-color: var(--muted); color: var(--muted); font-size: 11px; }
.flow-node.decision { border-radius: 4px; border-color: var(--muted); color: var(--muted); font-size: 11px; }
.arrow-h { display: flex; align-items: center; padding: 0 4px; color: var(--muted);
           font-size: 18px; align-self: center; padding-bottom: 24px; }
.arrow-v { color: var(--muted); font-size: 16px; line-height: 1; }

.screens { display: flex; flex-wrap: wrap; gap: 32px; align-items: flex-start; }
.screen-wrap { display: flex; flex-direction: column; align-items: center; gap: 10px; }
.screen-label { font-size: 10px; letter-spacing: 1.5px; color: var(--muted); text-transform: uppercase; }

.phone { width: 300px; background: var(--bg); border: 1.5px solid var(--border);
         border-radius: 28px; overflow: hidden; box-shadow: 0 8px 32px rgba(0,0,0,0.6); }
.notch { height: 28px; background: var(--bg); display: flex; justify-content: center;
         align-items: flex-end; padding-bottom: 4px; border-bottom: 1px solid var(--border); }
.notch-pill { width: 80px; height: 8px; background: var(--border); border-radius: 4px; }

.appbar { background: var(--bg); border-bottom: 1px solid var(--border);
          padding: 10px 14px; display: flex; align-items: center; gap: 6px; }
.appbar-title { font-size: 13px; font-weight: 600; letter-spacing: 0.5px;
                flex: 1; display: flex; align-items: center; gap: 6px; }
.dirty-dot { width: 6px; height: 6px; background: var(--orange); border-radius: 50%; display: inline-block; }
.appbar-actions { display: flex; gap: 14px; align-items: center; color: var(--muted); font-size: 15px; }

.search-bar { margin: 8px 12px 4px; background: var(--surface); border: 1px solid var(--border);
              border-radius: 8px; padding: 8px 12px; font-size: 11px; color: var(--muted);
              display: flex; align-items: center; gap: 8px; }

.account-list { padding: 4px 0; }
.account-tile { display: flex; align-items: center; padding: 10px 14px;
                gap: 12px; border-bottom: 1px solid var(--border); }
.avatar { width: 36px; height: 36px; background: #1A1A1A; border-radius: 50%;
          display: flex; align-items: center; justify-content: center;
          font-size: 13px; font-weight: bold; color: var(--blue); flex-shrink: 0; }
.account-info { flex: 1; }
.account-name { font-size: 13px; font-weight: 500; }
.account-sub  { font-size: 11px; color: var(--muted); margin-top: 2px; }
.chevron { color: var(--muted); font-size: 14px; }

.overflow-menu { position: relative; }
.menu-popup { position: absolute; right: 0; top: 20px; background: var(--surface);
              border: 1px solid var(--border); border-radius: 8px; overflow: hidden;
              min-width: 120px; box-shadow: 0 4px 16px rgba(0,0,0,0.5); z-index: 10; }
.menu-item { padding: 10px 16px; font-size: 13px; border-bottom: 1px solid var(--border); }
.menu-item:last-child { border-bottom: none; }
.menu-item.active { color: var(--blue); }

.fab-wrap { display: flex; justify-content: flex-end; padding: 8px 14px; }
.fab { width: 40px; height: 40px; background: var(--blue); border-radius: 50%;
       display: flex; align-items: center; justify-content: center;
       font-size: 20px; color: white; font-weight: 300; }

.dialog-overlay { background: rgba(0,0,0,0.6); padding: 20px 16px;
                  display: flex; align-items: center; justify-content: center; }
.dialog { background: var(--surface); border: 1px solid var(--border);
          border-radius: 12px; padding: 20px; width: 100%; }
.dialog-title { font-size: 14px; font-weight: 600; margin-bottom: 10px; }
.dialog-body  { font-size: 12px; color: var(--muted); line-height: 1.6; margin-bottom: 18px; }
.dialog-actions { display: flex; justify-content: flex-end; gap: 8px; }

.btn         { padding: 8px 14px; border-radius: 8px; font-size: 12px; font-weight: 600;
               letter-spacing: 0.5px; cursor: pointer; border: none; }
.btn-ghost   { background: transparent; color: var(--muted); }
.btn-primary { background: var(--blue); color: white; }
.btn-danger  { background: var(--error); color: white; }

.radio-option { display: flex; align-items: flex-start; gap: 10px; padding: 10px 0;
                border-bottom: 1px solid var(--border); cursor: pointer; }
.radio-option:last-of-type { border-bottom: none; margin-bottom: 8px; }
.radio-dot { width: 16px; height: 16px; border-radius: 50%; border: 1.5px solid var(--muted);
             margin-top: 1px; flex-shrink: 0; }
.radio-dot.selected { border-color: var(--blue); background: var(--blue);
                      box-shadow: inset 0 0 0 3px var(--surface); }
.radio-label { font-size: 12px; font-weight: 500; }
.radio-sub   { font-size: 11px; color: var(--muted); margin-top: 2px; }

.warn-icon { font-size: 24px; margin-bottom: 10px; }

.conflict-list { list-style: none; margin: 8px 0 16px; font-size: 12px; color: var(--muted); }
.conflict-list li { padding: 2px 0; }
.conflict-list li::before { content: "· "; color: var(--blue); }

.snackbar { margin: 0 12px 12px; background: var(--snack-bg); border-radius: 8px;
            padding: 10px 14px; font-size: 12px; color: var(--text);
            display: flex; align-items: center; gap: 8px; }
.snackbar-dot { color: var(--blue); }
```
