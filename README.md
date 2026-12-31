# bloodmarkdown

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

A small Markdown → HTML converter in pure Blood. Line-based block parsing plus a
recursive inline pass that also **escapes HTML** — so raw `<script>` in the source
becomes text, not markup.

Zero dependencies, no FFI.

## Supported

| Blocks | Inline |
|---|---|
| `#` … `######` ATX headings | `` `code` `` |
| paragraphs (consecutive lines join with a space) | `**strong**` |
| `- ` / `* ` bullet lists | `*em*` |
| `>` blockquotes (lines join) | `[text](url)` (href escaped) |
| ```` ``` ```` fenced code blocks (content escaped) | `& < > " '` → entities |
| `---` horizontal rules | |

## API

```blood
bloodmarkdown.to_html("# Hi\n\nHello **world** `1 < 2`")
// "<h1>Hi</h1>\n<p>Hello <strong>world</strong> <code>1 &lt; 2</code></p>\n"

bloodmarkdown.inline("a *b*")
bloodmarkdown.escape_html("5 < 6 & 7")
```

- `to_html(src) -> str`
- `inline(s) -> str`
- `escape_html(s) -> str`

## Example

Input:
~~~
# T

para

- a
- b

```
x = 1
```

> q
```
~~~

Output:
```html
<h1>T</h1>
<p>para</p>
<ul>
<li>a</li>
<li>b</li>
</ul>
<pre><code>x = 1
</code></pre>
<blockquote>
<p>q</p>
</blockquote>
```

## Commands

```sh
blood check
blood test --engine vm
```

10 tests, all byte-exact: heading + inline em inside a heading, paragraph with strong
and em, code span escaping, link href escaping, bullet lists with both markers, fenced
code escaping, blockquote single + multi-line, hr + paragraph joining, plain-text
escaping, and one mixed document.

## Layout

- `markdown.blood` — escaping, inline pass, block pass
- `tests.blood`, `main.blood`

## Not yet

- Numbered lists, nested blocks, tables, images, setext headings, link titles,
  indented code blocks, raw-HTML passthrough, reference links.

## License

MIT
