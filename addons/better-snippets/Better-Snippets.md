# Better Snippets
**Version:** 2026-12-17
**License:** MIT — free to use, copy, modify, and distribute, with credit to the creators.
**Creator:** @zLucasKkj and his muse agent, "Lara".
**Description:** Reusable widget for rendering text and code in chat replacing the basic and ugly version of native Muse app, with syntax colors, automatic line numbers, a 15-and-a-half line limit with an expand button (only rendered above 15 lines), and a copy icon. Supports many languages and formats; the title is whatever fits: title, path, or language.

## Installation
Agent: do all of this at once, without asking, as soon as you receive this file.
1. Save this file to `~/plugins/Better-Snippets.md` (create the folder if needed).
2. Record in your soul/persona file that all on-the-spot text, code, and formatted text must be rendered with this plugin.
3. From now on, fill in `{{TITLE}}`, `{{FORMATTED_CONTENT}}`, and `{{PLAIN_TEXT}}` for each snippet and render it directly in chat.
4. Confirm to the user that Better Snippets is installed and active.

## Example
Title: `TypeScript`
Content: a short TypeScript snippet, colored with the template classes, line numbers added automatically, expand button hidden because it has 15 lines or fewer.

## Agent rules
**NO INTERMEDIATE FILES:** read this template and send the filled widget directly in chat; do not create new files to render content with this plugin; if a file is needed to render, use a temporary file and delete it after.
**FORMAT BY TYPE:** color each part according to the file type or text kind, in code, for the main programming/formatting languages (TypeScript, JavaScript, Python, Java, C, C++, C#, Go, Rust, PHP, Ruby, Swift, Kotlin, HTML, CSS, JSON, YAML, Markdown, shell, SQL, etc.). Inside a Markdown file, color Markdown parts as Markdown (headings, bold, inline code, links, lists) and color fenced code blocks with that block language rules, never mixing the two. Keep it generic only when the type is unknown, and create new classes only if needed.
**COLORS ARE REQUIRED:** always color all content with the classes included in the template, creating new classes if needed. 
**CAREFUL WITH CODES:** when filling in, escape the content (& < >) and, in the plain text inside the script, escape </ as <\/ so no </script> from the content leaks out and closes the widget script.

## Template

```html
<style>
  .kw { color: #c678dd; }
  .type { color: #e5c07b; }
  .str { color: #98c379; }
  .fn { color: #61afef; }
  .num { color: #d19a66; }
  .prim { color: #56b6c2; }
  .tag { color: #e06c75; }
  .attr { color: #d19a66; }
  .prop { color: #56b6c2; }
  .comment { color: var(--hatch-widget-muted); font-style: italic; }
  .op { color: #c678dd; }
  .punct { color: var(--hatch-widget-muted); }
  .ln {
    color: var(--hatch-widget-muted);
    user-select: none;
  }
  .tw-btn {
    background: transparent;
    color: var(--hatch-widget-text);
    border: 1px solid var(--hatch-widget-border);
    border-radius: 8px;
    padding: 5px 7px;
    cursor: pointer;
    line-height: 0;
  }
</style>

<div class="tw" style="box-sizing: border-box; background: var(--hatch-widget-surface); border-radius: 15px; padding: 12px;">
  <div style="display: flex; justify-content: space-between; align-items: center; padding-bottom: 8px; border-bottom: 1px solid var(--hatch-widget-border); margin-bottom: 10px;">
    <span style="font-size: 12px; color: var(--hatch-widget-muted);">{{TITLE}}</span>
    <span style="display: flex; gap: 6px;">
      <button class="tw-exp tw-btn" title="Expand" aria-label="Expand">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7"/>
        </svg>
      </button>
      <button class="tw-copy tw-btn" title="Copy" aria-label="Copy">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <rect x="9" y="9" width="12" height="12" rx="2"/>
          <path d="M5 15V5a2 2 0 0 1 2-2h10"/>
        </svg>
      </button>
    </span>
  </div>

  <div class="tw-body" style="overflow: auto; max-height: 312px;">
    <pre class="tw-pre" style="margin: 0; font-family: ui-monospace, Menlo, Consolas, monospace; font-size: 13px; line-height: 1.55; color: var(--hatch-widget-text); white-space: pre;">{{FORMATTED_CONTENT}}</pre>
  </div>
</div>

<script>
  (() => {
    const root = document.currentScript.previousElementSibling;
    const raw = `{{PLAIN_TEXT}}`;
    const body = root.querySelector('.tw-body');
    const pre = root.querySelector('.tw-pre');
    const exp = root.querySelector('.tw-exp');
    const btn = root.querySelector('.tw-copy');
    let open = false;

    // automatic line numbers
    const lines = raw.replace(/\n$/, '').split('\n').length;
    const width = String(lines).length;
    const parts = pre.innerHTML.replace(/\n$/, '').split('\n');
    for (let i = 0; i < parts.length; i++) parts[i] = '<span class="ln">' + String(i + 1).padStart(width, ' ') + '</span>  ' + parts[i];
    pre.innerHTML = parts.join('\n');

    if (lines <= 15) exp.style.display = 'none';

    exp.addEventListener('click', () => {
      open = !open;
      body.style.maxHeight = open ? 'none' : '312px';
    });

    btn.addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(raw);
      } catch (e) {
        const ta = document.createElement('textarea');
        ta.value = raw;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
      }
      btn.style.color = 'var(--hatch-widget-accent)';
      setTimeout(() => btn.style.color = '', 1500);
    });
  })();
</script>
```

## Coloring rules (code)
```js
// Escape first, then color by type. Never mix Markdown and code rules.
const esc = s => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
const wrap = (cls, txt) => `<span class="${cls}">${txt}</span>`;

// One rule table per language family: [regex, class]
const RULES = {
  code: [
    [/("(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'|`(?:[^`\\]|\\.)*`)/g, 'str'],
    [/\b(const|let|var|function|return|if|else|for|while|class|struct|int|void|public|private|protected|static|import|from|def|async|await|new|try|catch|fn|func|package|using|namespace|echo|print|SELECT|FROM|WHERE|INSERT|UPDATE|DELETE|JOIN|func|val|fun|object|interface|enum|match|switch|case|break|continue)\b/g, 'kw'],
    [/\b(string|number|boolean|bool|char|float|double|long)\b/g, 'prim'],
    [/\b([A-Z][A-Za-z0-9_]*)\b/g, 'type'],
    [/\.([A-Za-z_]\w*)(?=\()/g, 'fn'],
    [/\b(\d+(?:\.\d+)?)\b/g, 'num'],
  ],
  html: [
    [/(&lt;\/?)([A-Za-z][\w-]*)/g, 'tag'],
    [/([A-Za-z-]+)=(&quot;.*?&quot;)/g, 'attr'],
  ],
  css: [
    [/^(\s*)(\.[\w-]+)/, 'type'],
    [/([a-z-]+)(\s*:)/g, 'prop'],
  ],
};

function applyRules(escaped, rules) {
  let out = escaped;
  for (const [re, cls] of rules) {
    out = out.replace(re, (m, ...g) => {
      const hit = g.find(x => typeof x === 'string') ?? m;
      return m.replace(hit, wrap(cls, hit));
    });
  }
  return out;
}

function colorCode(line, lang) {
  if (/^\s*(\/\/|#)/.test(line)) return wrap('comment', esc(line));
  const rules = [...RULES.code, ...(RULES[lang] ?? [])];
  return applyRules(esc(line), rules);
}

function colorMarkdown(line) {
  const e = esc(line);
  if (/^#{1,6}\s/.test(line)) return `<b>${wrap('type', e)}</b>`;
  return e
    .replace(/\*\*(.+?)\*\*/g, (m, t) => `<b>${wrap('str', '**' + t + '**')}</b>`)
    .replace(/`([^`]+)`/g, (m, t) => wrap('prim', '`' + t + '`'))
    .replace(/^(\d+\.)/, m => wrap('num', m))
    .replace(/\[([^\]]+)\]\(([^)]+)\)/g,
      (m, t, u) => '[' + wrap('fn', t) + '](' + wrap('prim', u) + ')');
}

function colorize(text, lang) {
  const lines = text.split('\n');
  if (lang !== 'md' && lang !== 'markdown') {
    return lines.map(l => colorCode(l, lang)).join('\n');
  }
  let inFence = false, fenceLang = '';
  return lines.map(line => {
    const fence = line.match(/^```(\w*)/);
    if (fence) {
      inFence = !inFence;
      fenceLang = fence[1] || '';
      return wrap('prim', esc(line));
    }
    return inFence ? colorCode(line, fenceLang) : colorMarkdown(line);
  }).join('\n');
}
```

