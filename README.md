<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/txtworm-lockup-dark.svg">
    <img src="logo/txtworm-lockup-light.svg" alt="TXTworm" width="420">
  </picture>
</p>

<p align="center"><em>Pronounced “text worm”. A bookworm for plain text.</em></p>

<p align="center">
  <a href="https://jeronimovis.github.io/txtworm/story/"><strong>See a story →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://jeronimovis.github.io/txtworm/antology/"><strong>See an anthology →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://jeronimovis.github.io/txtworm/"><strong>Open your own file →</strong></a>
</p>

<p align="center">
  <a href="https://jeronimovis.github.io/txtworm/download/txtworm.zip"><strong>⬇ Download TXTworm</strong></a>
  &nbsp;·&nbsp;
  <a href="https://jeronimovis.github.io/txtworm/reference.html"><strong>📖 Illustrated reference</strong></a>
  &nbsp;·&nbsp;
  <a href="https://jeronimovis.github.io/txtworm/binder.html"><strong>📚 Binder: make a book</strong></a>
</p>

---

**TXTworm** is a single HTML page that turns plain `.txt` and `.md` files into beautiful, book-like reading. Put it next to one story and it shows that story. Put it next to a list of stories or chapters and it becomes a book, with a cover, a title page, a table of contents and numbered pages.

Nothing to install or build, and you don't need an account. Any aspiring writer can drop their text in a folder, put it online, and send people a link.

The [illustrated reference](https://jeronimovis.github.io/txtworm/reference.html) shows every feature step by step, with drawings. The [Binder](https://jeronimovis.github.io/txtworm/binder.html) puts a book together for you and gives you a folder ready to upload.

![A story in TXTworm, light mode](reading_light.png)

## Features

- **A single story or a whole book:** one `text.md` gives you a story; a `content.md` plus numbered files or folders gives you an anthology or a novel.
- **Paste and read:** paste any text into the opening screen, or choose **Open ▾ → Paste a text**, and it opens as a story.
- **Edit and export:** the pencil button opens the story's plain text. Change it, click **Read** to see the result, or **Export** to download the new file.
- **Three layouts:**
  - **Scroll:** continuous text in a calm central column.
  - **A5:** numbered A5 pages, ready to print or save as a PDF.
  - **A4:** the same book on A4 pages, with wider margins and slightly larger text.
- **Save as a web page:** <kbd>Ctrl</kbd> + <kbd>S</kbd> saves the story as one simple `.html` file, in the style you're using, with its pictures inside. Send it by e-mail or put it on any website.
- **Five styles:** Book, Academic, Editorial, Concrete and Modern, each in light and dark.
- **Book typography:** justified, hyphenated paragraphs; a drop cap on each story's first paragraph; curly quotes, em dashes and ellipses.
- **Covers and pictures:** a cover for the book, a cover for each chapter, and pictures anywhere in the text. Pictures shaped like a page fill a whole page in A5 and A4.
- **English and Spanish texts:** the language of each text is detected automatically. Hyphenation follows it, and the contents page is titled “Contents” or “Índice”. Texts in other languages are read as English.
- **An interface in English or Spanish:** menus and the opening screen follow your browser's language, and one click on **EN / ES** switches.
- **Text size** with **−** and **+**, and it remembers your layout, page size, text size, style, theme and language.
- **A Binder to make books:** add your stories, covers and pictures to [`binder.html`](https://jeronimovis.github.io/txtworm/binder.html), see the book as it will look, and download a zip with every file already named and in its place.

![Reading modes: the A5 title page, an A5 chapter opening in light and dark, and the Scroll view](reading_modes.png)

## Quick start

[Download TXTworm](https://jeronimovis.github.io/txtworm/download/txtworm.zip) and unzip it to get `index.html`.

### A single story
Put `index.html` and your story, named `text.md` (or `text.txt`), in a folder:

```
story/
├── index.html
└── text.md
```

Upload the folder to your website or GitHub Pages and open its address. That's it. → [See it in action](https://jeronimovis.github.io/txtworm/story/)

On GitHub Pages, also add an empty file called `.nojekyll` at the top of the repository. Without it, GitHub turns any `.md` file that starts with a `---` header block into a web page of its own, and the reader can't find the text.

### A book (anthology or novel)
Add a contents file, `content.md` (or `content.txt`), and one numbered file per story or chapter:

```
antology/
├── index.html
├── content.txt
├── cover.jpg        (optional)
├── 01.md
├── 02.md
└── 03.txt
```

→ [See it in action](https://jeronimovis.github.io/txtworm/antology/)

The contents file has the book's title on the first line, then an optional subtitle and author, then the list:

```
Stories of the River
A small anthology
By Jerónimo Visñovezky

1. The boy who lived
2. A trip to school
3. Understanding Steven
```

The list can be numbered `1.`, `1)`, `01.`, lettered `A.`, in Roman numerals `IV.`, or bulleted with `-`.

### Or let the Binder do it
The [Binder](https://jeronimovis.github.io/txtworm/binder.html) builds these folders for you, with every file named correctly. See [The Binder](#the-binder) below.

## The Binder

[`binder.html`](https://jeronimovis.github.io/txtworm/binder.html) is a separate page for putting a book together. You add the pieces, it shows you the result, and it gives you a zip to unzip and upload as it is.

1. **Add the files.** Drop stories (`.md` or `.txt`), pictures and covers anywhere on the page, or use the buttons. You can also drop a whole TXTworm book folder to change it.
2. **Shape the book.** Choose **Book** or **Single story**. Give the book a title, subtitle, author, cover and style. Open each story to change its title, author, cover or text, and drag the stories into order. **Insert picture** and **Scene break** add the right tags to the text.
3. **Check it.** The preview on the right is TXTworm itself, with every style and layout. *Before you download* lists anything missing, such as a story with no text or a picture the text asks for.
4. **Download.** **Download zip** (or <kbd>Ctrl</kbd> + <kbd>S</kbd>) gives one folder named after the title:

```
night-trains/
├── index.html
├── content.md
├── cover.jpg
├── .nojekyll
├── 01/
│   ├── text.md
│   ├── cover.jpg
│   └── map.png
└── 02/
    └── text.md
```

- Each story starts with its title, subtitle and a “By” or “Por” line, chosen from the language of the text.
- A picture used in one story goes in that story's folder; one used in several goes next to `index.html`. Pictures no story uses are left out.
- The `.nojekyll` file is already there for GitHub Pages.
- Online, the Binder uses the `index.html` in its own folder for the preview and the zip. On your computer, add `index.html` once in its **Reader** section; the Binder remembers it.
- Your work is saved in your browser and comes back after a reload. **New book** clears it.

## Building a book

### Naming the chapters
Chapters can be numbered files or numbered folders. Use whichever naming you like:

| Naming | Files | Folders |
|---|---|---|
| Numbers | `1.md` `2.md` `3.md` | `1/text.md` `2/text.md` |
| Zero-padded | `01.md` `02.md` `03.md` | `01/text.md` `02/text.md` |
| Letters | `a.md` `b.md` or `A.md` `B.md` | `a/text.md` `A/text.md` |

Each chapter can be `.md` or `.txt`, and you can mix them.

Folders are handy when chapters have their own pictures:

```
novel/
├── index.html
├── content.md
├── cover.png
├── 1/
│   ├── text.md
│   └── cover.jpg      ← shown before chapter 1
├── 2/
│   ├── text.md
│   └── storm.png      ← used inside chapter 2
└── 3/
    └── text.md
```

### Chapter titles
- With a contents file, chapter titles come from its list. If a chapter file also starts with the same title, it isn't repeated.
- Without one, put a `title.md` (or `title.txt`) in the folder with the book's title, subtitle and author. Each chapter's title then comes from the first line of its file.
- If a chapter in the list has no file, the contents shows it as “(missing)”. Hover over it to see which file names were tried.

### Covers
- `cover.png`, `cover.jpg`, `cover.jpeg` or `cover.webp` next to `index.html` is shown first, as wide as the text. This also works for a single story.
- The same file name inside a chapter folder is shown before that chapter.

### Pictures inside the text
Put a tag on a line of its own, wherever you want the picture:

```
[map.png]
[map.png "The road to school"]
[img map.png "The road to school"]
![The road to school](map.png)
```

Text in quotes becomes the caption. Pictures are looked for in the chapter's folder first, then next to `index.html`. If one can't be found, the page says “Image not found: map.png” instead of showing a broken image.

### Full-page pictures
In the A5 and A4 layouts, any picture shaped like the page (148 × 210 mm, about 5:7; A4 has the same shape) fills the whole page, edge to edge, with no margins or page number. A book cover becomes a full cover. A chapter cover becomes the chapter's opening page. A picture in the middle of a story goes on the next page, after the current one fills with text.

## Writing your files

- **One paragraph per line.** Write the way you normally do: each line is a paragraph, and blank lines between them are optional. Dialogue lines starting with “—” each get their own line.
- **Hard-wrapped text** (lines cut at a fixed width, like Project Gutenberg books) is detected and joined back into full paragraphs, even when a few lines, such as web addresses, are longer than the rest.
- **Title, subtitle and author:** start a story with a heading, an optional line in italics and a “By …” or “Por …” line:

  ```markdown
  # Pendular
  *A short story*
  Por Jerónimo Visñovezky
  ```

  Or use a header block:

  ```markdown
  ---
  title: Pendular
  subtitle: A short story
  author: Jerónimo Visñovezky
  style: editorial
  ---
  ```

- **Sections:** `## ELLA` makes a heading inside the story.
- **Scene breaks:** a line with `---` or `***`.
- **Emphasis:** `*italics*` and `**bold**`. Quotes, `>`, lists and links also work in `.md` files. Curly quotes come out right next to italics and bold too: `"*Hola*," dijo.`
- In a `.txt` file, the first line is the title if it's short and doesn't end in a full stop.
- In a pasted text without a heading or header block, the first line is the title if it's short.

## Layouts

Switch with the **scroll | A5** buttons in the toolbar. Click **A5** a second time to change to **A4**, and again to go back. The **Aa** menu has the same three choices in its *Page* row.

### Scroll
Continuous text in a central column. In a book, the contents links jump to each chapter, and the list button in the toolbar takes you back to the contents.

### A5 and A4
Pages laid out like a printed book:

- The front pages (cover, title page and contents) have no numbers.
- Page 1 is the first page of the first story or chapter, always on a right-hand page.
- Each chapter starts on a new page.
- Running heads show the book title on left-hand pages and the chapter title on right-hand pages.
- The contents lists the page number of each chapter.
- Paragraphs flow across pages without leaving a lonely first line at the bottom.
- A4 pages have wider margins, and the text starts two sizes larger, so lines stay easy to read.
- Pages are measured again when you zoom the browser, so no line gets cut off.

Click the printer icon and choose “Save as PDF” to get a little book you can read anywhere. The paper size follows the layout: A5 or A4. Printing from Scroll gives A5 pages with margins.

## Editing a story

Click the pencil button in the toolbar (or press <kbd>E</kbd>) to open the story's text in a plain editor:

- **Read** (<kbd>Ctrl</kbd> + <kbd>Enter</kbd>) shows your changes in the reader, in the same style, layout and place.
- **Export** (<kbd>Ctrl</kbd> + <kbd>S</kbd> inside the editor) downloads the text with its own file name, such as `text.md`. A pasted text is named after its title.
- **Close** (<kbd>Esc</kbd>) leaves the editor, and asks first if you changed something.

The editor works with single stories. A browser can't write to the files on your computer, so Export downloads a new copy for you to put in place of the old one. A story you opened or pasted comes back with your changes after a reload; a story loaded from a website goes back to the website's version until you upload the exported file.

## Saving a story as a web page

Press <kbd>Ctrl</kbd> + <kbd>S</kbd> (<kbd>⌘</kbd> + <kbd>S</kbd> on a Mac) while reading to save one `.html` file named after the story. It has:

- the text in the Scroll layout, in the style and text size you're using;
- a light / dark button, starting in light;
- the pictures and covers stored inside the file, so it works on its own;
- print settings with margins, and each chapter on a new page.

Like the reader, it needs an internet connection for the fonts.

## Styles

![The five styles](styles.png)

| Style | Look |
|---|---|
| **Book** | A classic printed book. EB Garamond and Cormorant, warm paper, a red drop cap. |
| **Academic** | A scholarly edition. Crimson Pro, white paper, navy accents, numbered left-aligned chapter headings, the first line in small capitals and a ∎ at the end. |
| **Editorial** | A magazine feature. Big Fraunces headlines, Source Serif text, small Libre Franklin labels, a double rule under the title and a ■ end mark. |
| **Concrete** | Brutalist. Space Grotesk in capitals, orange monospaced chapter numbers (“01”), heavy black rules and a drop cap in a solid orange square. |
| **Modern** | Sans serif. Bricolage Grotesque and Figtree, deep green ink on pale sage with coral accents, with spaced paragraphs. |

Choose a style from the **Aa** button. A story or book can set its own default with `style: modern` (or another name) in its header block, in `text.md`, `content.md` or `title.md`. A reader who picks another style from the menu gets theirs instead.

### Adding a style
All the looks are kept apart from how the page works, so a new style never breaks anything. In `index.html`:

1. Copy one of the style blocks in the second `<style>` section and give it a new name. Change its fonts, colours, sizes, ornaments or page margins.
2. Add the name to `STYLES` at the top of the script, with its label and Google Fonts link.

It then appears in the Aa menu. Comments in the file explain each setting.

## Languages

TXTworm works out by itself whether a text is in English or Spanish. The language decides the hyphenation and the words the page writes: “Contents” or “Índice”, “Chapter 3” or “Capítulo 3”. Texts in any other language are treated as English.

The interface (menus, buttons and the opening screen) is in Spanish when your browser is in Spanish, and in English otherwise. To switch, click the **EN / ES** button in the toolbar, or use the row at the bottom of the opening screen. TXTworm remembers your choice.

## Reading on your own computer

[Download TXTworm](https://jeronimovis.github.io/txtworm/download/txtworm.zip), unzip it and open `index.html` in any modern browser, then:

- **A story:** click **Choose a file**, or drag a `.txt` or `.md` file onto the page.
- **A book:** click **Open a folder** and choose the book's folder, or drag the whole folder onto the page.
- **A text you copied:** paste it into the box on the opening screen and press **Read this text** (or <kbd>Ctrl</kbd> + <kbd>Enter</kbd>).

While reading, the **Open ▾** button in the toolbar has the same three choices: **Open a file**, **Open a folder** and **Paste a text** (which opens an empty editor).

Browsers don't let a page read the other files in its folder by itself, so on your computer you open them by hand. Online, the page finds everything on its own. Your files and pasted texts stay in your browser and are never uploaded anywhere.

To open a different story in the same online folder, add `?file=` to the address:

```
https://example.com/stories/index.html?file=the-lamplighter.md
```

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| <kbd>+</kbd> / <kbd>−</kbd> | Larger / smaller text |
| <kbd>P</kbd> | Switch between Scroll and pages |
| <kbd>4</kbd> | Switch between A5 and A4 |
| <kbd>D</kbd> | Light / dark mode |
| <kbd>S</kbd> | Next style |
| <kbd>L</kbd> | Switch between English and Spanish |
| <kbd>C</kbd> | Go to the contents (books) |
| <kbd>O</kbd> | Open a file |
| <kbd>E</kbd> | Edit the story |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save the story as an `.html` page |
| <kbd>Esc</kbd> | Close a menu |

In the editor:

| Key | Action |
|-----|--------|
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Read with your changes |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Export the text file |
| <kbd>Esc</kbd> | Close the editor |

On a Mac, use <kbd>⌘</kbd> in place of <kbd>Ctrl</kbd>.

## Good to know

- Everything is in one file, `index.html`. There's nothing to install and no build step. The [download](https://jeronimovis.github.io/txtworm/download/txtworm.zip) always has the latest version.
- Fonts come from Google Fonts, so the page needs an internet connection to look its best. Offline, the page falls back to fonts already on your computer.
- If a folder has both a `text.md` and a `content.md`, the book wins.
- Opened from your computer, the reader can't see the pictures next to it: use **Open a folder** (or drag the folder) to see a story with its pictures. Online, it finds them by itself.
- For a clean PDF, turn off the browser's own headers and footers in the print window.
- Every feature, with drawings, is in the [reference](https://jeronimovis.github.io/txtworm/reference.html).

## Logo

The logo files are in [`logo/`](logo/): the icon, the wordmark, the full logo and a favicon, each in light and dark. All are SVGs with the letters turned into shapes, so they display correctly without any fonts installed.

## License

[MIT](LICENSE). Use it, change it and share it. Just keep the credit.
