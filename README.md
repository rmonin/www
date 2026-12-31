# www

Source of [monin.vip](https://www.monin.vip/), built with [Hugo](https://gohugo.io). Plain HTML, one stylesheet, no JavaScript.

## Write

- `content/codex/`: reference notes. The Codex page lists them by `category`.
- `content/log/`: dated entries, `YYMMDD-title.md`.
- `content/bookshelf.md`, `now.md`, `about.md`: single pages.

In the Bookshelf, the link of a book is on its language: `` `○ …` **Title** ([fr](https://...)), 2016 ``.

A line `---` in a note gives the short magenta separator.

To sign a quote, end it with its own paragraph: `> — Author, _Book_`.

Inline code that starts with a modifier (`Ctrl+A`, `⌘+V`) shows as a key. Give the language of a code block (` ```bash `) to get the syntax colors.

An external link gets an arrow, automatically.

Images, videos and tables have the width of the text. To caption or widen one:

```markdown
![Description](/files/photo.jpg "Caption")
![Description](/files/video.mp4#wide "Caption")

| A   | B   |
| --- | --- |
| 1   | 2   |
{.wide caption="Caption"}
```

An SVG has no background: it must be transparent, and must hold its own colors for dark mode (`@media (prefers-color-scheme: dark)` in the file). The other images have a white background.

A note needs a title and one sentence. `title` is the short name, for the lists. For a longer title on the page, start the text with `# Longer title`.

Optional front matter:

| Key | Values | Use |
| --- | --- | --- |
| `description` | one sentence | for the search engines and the shared links |
| `category` | free text | theme on the Codex page (required there) |
| `stage` | `seedling`, `budding`, `evergreen` | how finished the note is |
| `lang` | `fr`, `es`, `ru`, `zh` | no `lang` means English |
| `toc` | `true` | closed list of the headings under the title |
| `tags` | list | links at the end of the note (only the tags of 2 pages or more), and choice of the "See also" notes, with `category` |
| `draft` | `true` | not published, but readable in this public repository. The local site shows **draft** under the title, and the link in gray italics in the lists |

### Tags

The rules are the same as in my private notes:

- 1 to 3 tags per note.
- A tag is a subject (`knots`). It is not the kind of page (`bookmarks` for a link, `til`, `tips`), except if this is the subject of the note.
- In English, in lowercase, with dashes and no accent: `ski-touring`.
- Plural for the things that you can count (`knots`), no change for an activity (`climbing`), a field (`security`) or a name (`linux`).
- Reuse a tag before you create one. A real subject gets its tag from its first note.

### Translations

The versions of a note are files next to each other. The English version has no language in its name, the others have one:

- `compass.md`: the English version, at `/codex/compass/`.
- `compass.fr.md`: the French version, at `/codex/compass.fr/`.

A note with no English version keeps its simple name, with its language in the front matter (`lang: fr`). When you translate it into English, rename it to `compass.fr.md`. The drawings with words follow the same rule: `parts.svg`, `parts.fr.svg`.

The language of a note is at the right of the line under the title. With a translation, it becomes `en / fr`, with a link to the other version. The lists show a note in the first language that it has: English, French, Spanish, Russian, then Chinese. This order is in `hugo.yml`.

A file with a language in its name needs only `title`, `date` and `stage`. It takes `category`, `tags` and `toc` from the file with no language in its name. The RSS feed shows the note only.

### Dates

Each page has a date under its title, except the home page and the lists. It links to the history of the page on GitHub. It is the day of the last commit. A note older than the redesign keeps its line `lastmod` until its next commit. A Log entry shows the day of writing (`date`), then the day of its last change if there is one.

On paper, a page shows only the note. The menu becomes a path above the title: `~ RMM / Codex`.

## Preview

```sh
mise install
hugo server -D
```

After a change in `assets/style.css`, check the draft page `/codex/typography/`: it shows every Markdown element.

## Publish

A push on `main` builds and deploys the site with GitHub Actions.
