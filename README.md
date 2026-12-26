# yallashoot-template

Source of truth for the **يلاشوت** Blogger theme (Arabic sports template).

The XML in this repo is the working source. Blogger is a deployment target, not the source: the file committed here is the exact file uploaded to the Blogger theme manager.

## Layout

```
themeNNN.xml     one file per build, numbered and never overwritten
README.md        this file
```

Every build gets its own number and its own commit. Nothing is edited in place, so any version can be rolled back by uploading the older file.

## How a build flows

1. The new build is written as `themeNNN.xml` (next number in sequence).
2. It is validated as XML locally before it goes anywhere.
3. It is committed here.
4. That same committed file is uploaded to Blogger: theme manager -> المزيد من الإجراءات -> استعادة -> choose `themeNNN.xml`.
5. The live site is checked after the swap: home, a post, and a static page. An accepted upload is not proof the theme renders.

## Version history

| file | what changed |
| --- | --- |
| theme267.xml | First version in the repo. Current live theme. Includes the beautified source (one attribute per line on long tags, skin CSS one declaration per line), static-page clean-up, the rebuilt lineup pitch with computed formations, and the comments accordion. |

## Editing rules

- `b:` and `expr:` attributes must stay byte-correct; Blogger rejects malformed XML.
- CSS inside `<b:skin>` must be wrapped in `/*<![CDATA[*/ ... /*]]>*/`; JS inside `//<![CDATA[ ... //]]>`.
- Never upload a build whose rendered output has not been checked.

## JavaScript formatting status (26 Dec, evening)

The JS lives in 8 `<script>//<![CDATA[ ... //]]></script>` blocks, numbered 0-7 in document order.

**The safe route is whitespace-only line breaking.** `tokline.js` walks the token stream with acorn and inserts newlines and indentation only at safe boundaries (after `;`, `{`, `}` and after `,` at paren depth 0). It copies every original byte of every token and every original gap, so the output is byte-identical to the input after stripping whitespace. That check is the proof; run it on every block before uploading.

**Prettier must not be used on these blocks.** It requotes strings, adds parentheses and inserts semicolons. These blocks build HTML out of strings, so those token changes alter what they emit even though the syntax stays valid and the AST "matches". Blocks 1-5 each broke the page when formatted with Prettier and each passed with the whitespace-only route.

Progress, one block at a time, five checks each (home slider, ticker, fixtures table, post header chip, match pitch):

| block | size | status |
| --- | --- | --- |
| 0 | 8.8 KB | formatted (whitespace-only), verified |
| 1 | 2.9 KB | formatted (whitespace-only), verified |
| 2 | 2.6 KB | formatted (whitespace-only), verified |
| 3 | 1.9 KB | formatted (whitespace-only), verified |
| 4 | 2.6 KB | formatted (whitespace-only), verified |
| 5 | 141 KB | NOT YET - fixtures block, do it alone |
| 6 | 2.0 KB | NOT YET |
| 7 | 17.9 KB | NOT YET |

theme280 is the live theme: blocks 0-4 formatted, all five checks passed.

Small-script merges are still to do, one at a time, after the formatting loop.
