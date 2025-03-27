# Expressions

All expressions are surrounded with double curly-braces (i.e. `{{ ... }}`).

They allow to insert and compare variables.

You can use them inside of text blocks and tag attributes.

<!-- vim-markdown-toc GFM -->

- [Properties](#properties)
  - [Global](#global)
  - [Modifiers](#modifiers)
    - [List of modifiers with examples:](#list-of-modifiers-with-examples)
- [Fallbacks](#fallbacks)
- [Comparisons](#comparisons)

<!-- vim-markdown-toc -->

## Properties

Access properties with `.` followed by a valid [gjson path syntax](https://github.com/tidwall/gjson?tab=readme-ov-file#path-syntax).

Example: `{{ .page.title }}` to access `{"page": {"title": "<THIS>"}}`

### Global

Global properties (the ones you provide in the CLI as JSON) are accessible anywhere with `^` prefix.

Example: `{{ ^.page.title }}` to access `mend -i '{"page": {"title": "<THIS>"}}'`

### Modifiers

Modifiers allow you to modify the underlying value (assuming it exists) in various ways.

You can combine any amount of modifiers in any order you wish to achieve the result you are looking for.

#### List of modifiers with examples:

- `-capitalize` — turns `hello world` into `Hello world`.
- `-invert` — turns `Hello World` into `hELLO wORLD`.
- `-quote` — turns `Hello World` into `"Hello World"`.
- `-get-length` — turns `Hello World` into `11`.
- `-get-lines` — turns `Hello World` into `1`. (counts `\n` characters)
- `-get-fields` — turns `Hello World` into `2`. (counts whitespace between words)
- `-to-upper` — turns `Hello World` into `HELLO WORLD`.
- `-to-lower` — turns `Hello World` into `hello world`.
- `-to-snake-case` — turns `Hello World` into `hello_world`.
- `-to-camel-case` — turns `Hello World` into `helloWorld`.
- `-to-pascal-case` — turns `Hello World` into `HelloWorld`.
- `-to-kebab-case` — turns `Hello World` into `hello-world`.

## Fallbacks

When trying to access an undefined property mend compiler throws an error.

If you want a property to be optional use `||` syntax. Everything after `||` (including nothingless) will be put in place of the expression if underlying value doesn't exist.

Example: `{{ .page.title || }}` to print the title or print nothing otherwise.

## Comparisons

You can compare values using `==` or `!=`. The result is always `true` or `false` as strings.

Example `{{ .page.length == 5 }}` will result in `true` or `false`.

This is useful in [If/Unless statements](/tags.md#if-statement)
