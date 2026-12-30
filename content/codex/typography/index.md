---
title: Typography
stage: evergreen
category: Meta
toc: true
tags:
  - web
  - hugo
description: Every Markdown element, to check the style of the site.
date: 2026-12-30
lastmod: 2026-12-30
# Test page: keep it as a draft.
draft: true
---

# Typography

A first paragraph, long enough to wrap on two or three lines, to check the line height, the width of the column and the space between two blocks of text.

A second paragraph with **bold**, _italic_, **_bold italic_**, ~~deleted~~, `inline code`, a [link](/log/), a [link with `code`](/codex/) and a **[bold link](/bookshelf/)**.\
This line comes after a forced line break.

An abbreviation: <abbr title="HyperText Markup Language">HTML</abbr>. Hover over it to read its meaning.

## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6

Text after the headings.

## Heading with `code` and a [link](/codex/)

### A very long heading to check how the text wraps on the small screen of a phone

## Links

- Internal: [Connecteurs](../climbing-connector.md)
- External: [Hugo](https://gohugo.io)
- Bare address: https://gohugo.io/content-management/formats/
- Long address: https://example.com/a/very/long/address/without/any/space/to/check/that/it/wraps/on/a/phone?query=typography
- Email: <hello@example.com>
- To a section of this page: [Tables](#tables)

## Lists

- First item
- Second item, long enough to wrap on a second line, to check that the text stays aligned under the text and not under the bullet
  - Nested item
    - Third level
- Last item

1. First step
2. Second step
   1. Nested step
   2. Nested step
3. Third step

- [x] Task done
- [ ] Task to do

Loose list:

- An item with its own paragraph.

  A second paragraph in the same item.

- Another item.

Term
: Its definition.

Other term
: A first definition.
: A second definition.

## Quotes

> A short quote.

> A quote with two paragraphs, a [link](/log/) and some `code`.
>
> > A nested quote.
>
> The last paragraph of the quote.
>
> — Someone, _Some book_

> **NOTICE** The form that some notes use for a warning.

## Code

```bash
# A comment
count=0
for f in *.md; do
  echo "$f" | grep -v 'draft'
  count=$((count + 1))
done
sudo apt install --yes hugo
```

```python
def hello(name: str = "world") -> int:
    """Say hello."""
    print(f"Hello, {name}!")  # A comment
    return 42
```

```yaml
title: Typography
draft: true # A comment
tags: [web, 12]
```

```
A block without a language, with a very long line that must scroll inside the block and must not make the page wider than the screen
```

    A block made with four spaces

1. Code in a list:

   ```bash
   git status
   ```

2. Next step

## Tables

| Name     | Value[^table] |
| -------- | ------------- |
| Short    | 1     |
| **Bold** | `2`   |

| Left | Center | Right |
| :--- | :----: | ----: |
| a    |   b    |  1.50 |
| aa   |   bb   | 12.75 |
| aaa  |  ccc   |   100 |

| #   | Model        | Type   | Strength | Weight | Length | Notes                                      |
| --- | ------------ | ------ | -------: | -----: | -----: | ------------------------------------------ |
| 1   | Example One  | Screw  |    24 kN |   60 g | 100 mm | A long cell, to check how the text wraps   |
| 2   | Example Two  | Wire   |    22 kN |   35 g |  95 mm | [Link](/codex/), `code` and **bold**       |
| 3   | Example Three | Oval  |          |   70 g |        |                                            |

The same table, wide and with a caption:

| #   | Model        | Type   | Strength | Weight | Length | Notes                                      |
| --- | ------------ | ------ | -------: | -----: | -----: | ------------------------------------------ |
| 1   | Example One  | Screw  |    24 kN |   60 g | 100 mm | A long cell, to check how the text wraps   |
| 2   | Example Two  | Wire   |    22 kN |   35 g |  95 mm | [Link](/codex/), `code` and **bold**       |
| 3   | Example Three | Oval  |          |   70 g |        |                                            |
{.wide caption="Three examples of anchors, with a [link](/codex/)"}

## Images

![Anatomy of a carabiner](/files/climbing/carabiner-parts-min.jpg)

Text just after the image.

![A missing image shows this text](/files/missing.png)

![A missing image with a caption](/files/missing.png "The caption of a missing image")

With a caption:

![Shapes of carabiners](/files/climbing/carabiner-shape.jpg "The shapes of carabiners, with a [link](/codex/climbing-connector/)")

Wide, with a caption:

![Anatomy of a carabiner](/files/climbing/carabiner-parts-min.jpg#wide "The same image, wide")

SVG with a transparent background, black in light mode and white in dark mode:

![The character in seal script](/files/chinese/seal_script.svg "Seal script (篆書, zhuànshū)")

SVG with several colors, wide:

![Strength ratings of a carabiner](/files/climbing/carabiner-strength-ratings.svg#wide "The strength ratings of a carabiner")

## Videos

![A pink ball that moves on a dark background](example.mp4 "A video with a caption")

Wide:

![A pink ball that moves on a dark background](example.mp4#wide "The same video, wide")

## Separator

Before.

---

After.

## Footnotes

A sentence with a note.[^1] Another one.[^long]

[^1]: A short note.

[^table]: A note called from the header of a table.

[^long]: A longer note, with a [link](/codex/) and `code`.

## Characters

- Quotes: "double", 'single', « French »
- Dashes and dots: a-b, 2024--2026, wait...
- Accents: àâäçéèêëîïôöùûüÿœæ ÀÉÈÇŒ
- Chinese: 学习中文 xué xí zhōng wén
- Russian: Привет, как дела?
- Symbols: ← → ↑ ↓ ⌃ ⌥ ⇧ ⌘ ✓ ○ ◉ … × ÷ ≈ ≤ ≥ °
- Emoji: :rocket: 🧗
- Keys: `Ctrl+A`, `⌃+A`, `Ctrl+B ,`, and code for comparison: `git status`
- Long word: Donaudampfschifffahrtselektrizitätenhauptbetriebswerkbauunterbeamtengesellschaft
