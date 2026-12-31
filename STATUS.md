# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 10/10 passed.

## Verified
- `# Hello` → `<h1>Hello</h1>`; `### Big *deal*` → `<h3>Big <em>deal</em></h3>`.
- Paragraph: `a **b** c *d*` → `<p>a <strong>b</strong> c <em>d</em></p>`.
- Code span escapes: `` `x < y` `` → `<code>x &lt; y</code>`.
- Link href escaped: `[site](https://a.b/?x=1&y=2)` → `<a href="https://a.b/?x=1&amp;y=2">site</a>`.
- `- one\n- two` and `* a\n* b` → `<ul>` with `<li>` items.
- Fenced block: content escaped, trailing newline kept, `<pre><code>…</code></pre>`.
- Blockquote one line and two lines (joined with a space).
- `---` → `<hr>`; `a\nb` → `<p>a b</p>`.
- Plain text: `5 < 6 & 7` → `5 &lt; 6 &amp; 7`.
- Mixed document (heading, paragraph, list, code, quote) is byte-exact.

## Not done yet
- Ordered lists, nesting, tables, images, setext headings, link titles, reference
  links, raw HTML passthrough.

## Pitfalls found (Blood 0.0.28)
- A `loop { … }` with an index local and plain assignments works; `break` with a value
  needs a `loop (state)` form.
- `let ln = lines[i]` gives a view into the local Vec; calling pure functions on it is
  fine, but never move it into a stored field without `.clone()`.
- Detecting `**` before `*` matters: check the two-byte token first or `*em*` swallows
  the first star of a `**strong**`.
