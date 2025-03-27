# Mend tags

Mend only performs custom behavior for tags that begin with `mend:`. This creates a clear separation of parts that are non-standard.

<!-- vim-markdown-toc GFM -->

- [Extend](#extend)
- [Include operation](#include-operation)
- [Slot](#slot)
- [If statement](#if-statement)
- [Unless statement](#unless-statement)
- [Range operation](#range-operation)

<!-- vim-markdown-toc -->

## Extend

> Syntax: `<mend:extend src="...">`

Extends the specified file.

`src` can point to either a local file or [standard library file](https://github.com/bbfh-dev/mend/wiki/stdlib).

You can provide parameters for the file by prefixing them with `:` (e.g. `<mend:extend src="file.html" :color="#ffffff" :another="value">` will provide `{"color": "#ffffff", "another": "value"}` into `file.html`)

> [!IMPORTANT]
> Extended file must contain a [Slot](#slot) inside. Otherwise the compiler won't know where to place the insides and simply discard them.

## Include operation

> Syntax: `<mend:include src="..." />`

Includes the specified **HTML-like** file inside (i.e. you can use optimized `.svg` files as well).

`src` can point to either a local file or [standard library file](https://github.com/bbfh-dev/mend/wiki/stdlib).

You can provide parameters for the file by prefixing them with `:` (e.g. `<mend:extend src="file.html" :color="#ffffff" :another="value">` will provide `{"color": "#ffffff", "another": "value"}` into `file.html`)

## Slot

> Syntax: `<mend:slot />`

Use once to specify where contents will be placed if this file when it gets [extended](#extend).

## If statement

> Syntax: `<mend:if value="..." >`

Keeps its children if `value="true"` (used in combination with [expressions](https://github.com/bbfh-dev/mend/wiki/expressions)), otherwise removes them.

## Unless statement

> Syntax: `<mend:unless value="..." >`

Same as an [If statement](#if-statement) but inverse.

## Range operation

> Syntax: `<mend:range for="..." >`

Repeats its children for every element in array specified in `for`.

In [expressions](https://github.com/bbfh-dev/mend/wiki/expressions):

- Prefix access properties with `@` to access the current child (e.g. `{{ @.name }}` will turn into `{{ items.0.name }}`, `{{ items.1.name }}`, etc.)
- Use `@index` to access the current child's index
