## Blog Post Format

Posts are stored in folders of the format `YYYYMMDD-slug`, with the post itself
having a filename of `index.md`.

Posts start with a front-matter; three dashes, followed by a YAML block,
followed by three dashes.

Front-matter specification:

```yaml
title: >
    String. Mandatory.

    The human-friendly title for the post.
date: >
    ISO-8601 Date as a String. Mandatory.

    The date the post was first published.
edited: >
    ISO-8601 Date as a String. Optional.

    The date the post was last edited.
tags: >
    List of strings. Mandatory.

    The topics associated with the post.
description: >
    String. Optional.

    A short, two sentence or less description of the contents of the post.
hidden: >
    Boolean. Optional.

    If true, the post will not show up in the index or tag pages.
```

## Draft Posts

Posts that are not yet ready for publication are stored in folders prefixed with
`DRAFT-` instead of a date, for example `DRAFT-monads`. Drafts use the same
`index.md` and front-matter format as regular posts, with two conventions:

- `date` is set to the sentinel value `"9999-01-01"` so that drafts sort after
  every published post and never appear as the newest post.
- `hidden` is set to `true` so that drafts do not appear in the post index, tag
  pages, or RSS feed.

## Microblog Format

Short-form posts live in a single file, `microblog.yml`, in this directory. The
file is a YAML list of entries, sorted newest first when rendered regardless of
the order they appear in the file.

Entry specification:

```yaml
date: >
    ISO-8601 String. Mandatory.

    The date the post was published. Recommended to be a full datetime with UTC
    offset.
uuid: >
    String. Mandatory.

    A UUID uniquely identifying the post. Used for permalinks or
    cross-referencing.
post: >
    String, or Array of Strings. Mandatory.

    The contents of the post, formatted with Markdown. Usually written as a YAML
    folded block scalar (`>`).

    The post can contain hashtags; a literal hash `#` followed by a sequence of
    upper / lowercase letters, numbers, and underscores. For maximum
    compatibility, use a space before the hash and only use . , ! or a space to
    terminate a hashtag.

    Posts should be less than 280 characters. For posts longer than that, split
    it into an array of posts that are each less than 280 characters. Try to
    split at sentence boundaries to avoid awkward cutoffs.
```

Entries which do not match this schema cause a build error rather than being
silently dropped. Folded block scalars keep a single trailing newline, which is
stripped before rendering.

The microblog is rendered to `/microblog/index.html`, and an RSS 2.0 feed of the
posts is written to `/microblog/rss.xml`.

## Blog Post Formatting

Posts are formatted with markdown.

Note, Tip, and Warning callouts can be created by starting blockquotes with a
**strong** highlighted text of either `Note`, `Tip`, or `Warning`. A colon `:`
can optionally appear within the strong highlighting.

Codeblocks can have a title by adding `title=Name` after the language specifier.
Names with spaces can be used by wrapping in quotes: `title="My Name"`.

```c title=Name
int x = 0;
```

Codeblocks can have line numbers by adding `linenumber` after the language
specifier. Linenumbering can start on any arbitrary number by using
`linenumber=5`.

```c linenumber
int x = 0;
```

Codeblocks can have a copy button by adding `copy` after the language specifier.
The button appears at the right end of the codeblock header (a header is shown
even if no `title` is set) and copies the code block contents to the clipboard
when clicked.

```c copy
int x = 0;
```

Codeblocks can be turned into interactive HTML demos by adding `htmldemo` after
the language specifier. The block is rendered as a vertically split container:
an editable textarea on the left containing the raw HTML, and an iframe on the
right rendering the code. Editing the textarea live-updates the iframe. The
iframe is server-rendered with the initial code so the demo is visible even
without JavaScript.

```html htmldemo
<p>This is a <strong>Demo!</strong></p>
```

The demo container is `20em` tall by default. Adding a value with
`htmldemo=small` renders the same split container at a compact `8em` height
instead.

```html htmldemo=small
<p>This is a <strong>Small Demo!</strong></p>
```

Codeblocks can have negative, cautionary, or positive styling attached by adding
`type=doesntcompile`, `type=errors`, `type=incorrect`, `type=badpractice`,
`type=dangerous`, or `type=correct` after the language specifier.

```c type=incorrect
int x = 0;
```

Codeblocks can have multiple properties by separating them with a space after
the language specifier.
