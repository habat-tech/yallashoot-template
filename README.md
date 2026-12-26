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
