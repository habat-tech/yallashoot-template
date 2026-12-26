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

## JavaScript formatting status (26 Dec)

The JS lives in 8 `<script>//<![CDATA[ ... //]]></script>` blocks, numbered 0-7 in document order. Formatting was tried one block at a time against theme267, uploading and checking home (slider, ticker, fixtures table), a post (header chip) and the match page (pitch) after each.

| block | size | formatted result |
| --- | --- | --- |
| 0 | 8.8 KB | SAFE - formatted, all five checks passed (theme270) |
| 1 | 2.9 KB | BREAKS the post header chip (no chip, row sometimes absent) |
| 2 | 2.6 KB | BREAKS the post header chip |
| 3 | 1.9 KB | BREAKS the post header chip |
| 4 | 2.6 KB | BREAKS the post header row entirely (row not built at all) |
| 5 | 141 KB | BREAKS the fixtures table (section collapses to 0 height while the API still returns games) |
| 6 | 2.0 KB | not tested |
| 7 | 17.9 KB | not tested |

Do not reformat blocks 1-5 blind. Each one was formatted with Prettier (syntax valid, and for most of them the token stream matched the original apart from added parentheses) and each one still broke the page at runtime, so a syntax check is not evidence here. theme267 is the live theme and the safe base for any future JS work.
