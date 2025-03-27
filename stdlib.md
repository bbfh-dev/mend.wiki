# Standard library

Mend contains a standard library of html files for convinience

<!-- vim-markdown-toc GFM -->

- [Root](#root)
- [Meta](#meta)

<!-- vim-markdown-toc -->

## Root

**Name**: `src="std:root"`

**Note**: Simply the default HTML root

**Indended**: for use in [Extend tags](/tags.md#extend)

```html
<!DOCTYPE html>
<html lang="en">
  <mend:slot />
</html>
```

## Meta

**Name**: `src="std:meta"`

**Note**: Can't be bothered to remember these meta tags

**Indended**: for use in [Include tags](/tags.md#include-operation)

```html
<meta charset="UTF-8" />
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta
  name="viewport"
  content="user-scalable=yes, initial-scale=1.0, width=device-width"
/>
```
