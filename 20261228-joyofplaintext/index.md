---
title: "The Joy of Plain Text Formats"
date: "2026-12-28"
description:
    "A post detailing useful plain text formats for storing data, and when it's
    appropriate to use them."
tags:
    - design
---

I love plain text. Every operating system on the planet talks them, every
programming language has libraries for working with them, and they're trivial
for humans to write and read. As much as possible, for everything I write for
myself, I try and stick with a plain text format.

But, there's still a bit of an art to creating or choosing a good format;
getting the right format for a particular task is just as important as
structuring the data into it! Pick the wrong one and it's going to feel like
you're kludging around text like you're metaphorically banging rocks together
like a programmer 40 years ago.

This is essentially a list of my favourite formats and the reasons I use them,
but an important thing to remember is that these are just format starting
points; the real joy of plain text is you're usually not beholden to them 100%
of the time, and plain text is always very easy to recover from if you do change
your mind!

## Lines (and JSONL)

First and foremost; good old fashioned lines. An array of data, each datum is on
its own line, data delimited by newlines. This seems incredibly obvious, but
this actually gets you a pretty large amount of flexibility and benefits right
from the start!

```
first
second
third
```

For one, it's trivially easy to parse. Accumulate text until you hit a newline,
emit datum, repeat. Pretty much every language out there supports consuming a
stream of text like this, and most also include helpers for line-by-line
processing.

Another benefit is that it's great for streamed responses from APIs; there's no
need to have a termination character (like `]` for JSON), so every stream of
data with lines is a valid document. Good for a "pipe" of data.

A conditional benefit is if the data contains its own datetime information (and
is temporal), merging is very easy with traditional diffing or merging tools
that have been in use and refined for decades, which traditionally are very
line-focused.

The main downside is that, pretty much by definition, it's difficult to
represent data that can itself contain newlines. Schemes that involve escaping
need their own semantics to be defined, but for a usually good enough solution,
JSONL is a great way to go.

### JSONL

JSONL (also known as NDJSON) is actually a specialization of the Lines format;
it's a file where each line is a JSON document. This is a good way to represent
more well structured data by keeping a series of JSON objects, but it's also a
good way to keep strings that may contain newlines (and other special
characters) in a single line.

```jsonl
{"time": "2026-11-30T11:07:42Z", "text": "Hello!"}
{"time": "2026-11-30T13:24:10Z", "text": "World!"}
```

```jsonl
"Another example\nwith text"
"And special characters: \u0000"
```

## CSV

Often bemoaned as a bad format, CSV is still a well supported two dimensional
table format for stringly typed data. As long as you stick to the most well
supported CSV dialect features, it's a simple way to get a table or spreadsheet
of data.

```csv
TIME,TEXT
2026-11-30T11:07:42Z,Hello!
2026-11-30T13:24:10Z,World!
```

By "well supported", opinions are obviously divided, but I've found the
following to be commonly accepted:

- Use commas to separate fields.
- Use a newline to separate rows.
- If you need to represent a comma or a newline in a field, wrap the field in
  double quotes.
- If you need a double quote in a field already surrounded by double quotes,
  escape the double quote with another double quote.
- If you need to start a line with a field containing a hash `#`, put it in
  double quotes. (Some parsers treat hashes as comments)

```csv
KEY,VALUE
KEY,"VALUE,WITH,COMMA"
KEY2,"VALUE
WITH NEWLINE"
KEY3,"VALUE, ""QUOTED"""
```

While you theoretically can represent nearly any data this way, if you think
you're going to need complex data, you're probably better off with a more well
structured and defined format.

## Markdown

Markdown is already an extremely popular format for concise representation of
marked up text, and a large part of that is its simple syntax that can handle
most of the common markup elements you'd want to use for typical text.

If all you need is a bit of extra syntax like bolding, headers, lists, etc.
Markdown as-is will do the job just fine. If you need more esoteric elements
infrequently, regular HTML is supported as-is to embed anything else.

Additionally, certain constructs (like tables), while not in the base Markdown
specification, are very well supported by most Markdown parsers, and it's a good
idea to check what your parser supports above the base syntax.

### Extending Markdown

Of course, nearly everyone eventually wants to support some small specialized
constructs that still "looks like Markdown"; I've found the best ways to do this
are to use existing syntax elements in ways that would still be valid Markdown
in a "regular" parser, but that you can recognize and handle specially.

For example, in my blog, I have note or tip callouts:

> **Note**: Like this!

I represent this in the base markdown as a `> blockquote` with a `**strong**`
"Note", "Tip", or "Warning"; my parser recognizes this and changes the output
HTML. This way, it stills looks like Markdown and renders somewhat appropriately
in a regular parser, but I still get to have nice extra elements.

Another pretty common escape is the fenced code blocks that start with ` ``` `.
A well supported convention is specifying a language for the code block with
text directly after the opening fence, like ` ```javascript `. Other libraries
have added support for more custom elements by adding their own "languages",
accepting configuration or input data inside the block, like
[Mermaid Diagrams](https://mermaid.js.org/):

    ```mermaid
    flowchart LR
        A[Write] --> B[Preview] --> C[Publish]
    ```

You can also use this to add your own custom elements, as long as you use words
or names that are unlikely to be a language with highlighting. Additionally,
every parser I've tried will ignore everything after the first word on the same
line as the fence, so you can also put extra "arguments" there for extra
information.

(I use this in my blog to mark code blocks to have titles or linenumbers.)

    ```javascript linenumber title="My Code"
    console.log('Hello World!');
    ```

```javascript linenumber title="My Code"
console.log("Hello World!");
```

## Frontmatter

This is less of a format unto itself, but an "extension" that you can add to
nearly any other plaintext format. If you need to add some metadata to a file
and don't want to use a sidecar file (for example, a file with the same name but
with `.json` on the end), you can add a frontmatter block at the top of your
file to embed structured YAML data.

This is already supported for Markdown by most parsers, but you'll need to
support this yourself for other formats. Thankfully, because YAML is indentation
based, it's very easy to parse this yourself before handing the data off;
frontmatter blocks start with a `---` at the beginning of the file, and continue
until a `---` is on a line by itself. Split that, and the rest of the file is
your regular file.

```yml
---
title: "My File"
tags:
    - first
    - second
---
Rest of the file.
```

Since YAML supports most of the common data structures you'd need (numbers,
strings, arrays, objects, etc), you should be able to support most any metadata
you need in your files.
