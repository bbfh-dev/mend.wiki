# 🔩 Welcome to the Mend wiki!

Mend is a simple HTML template processor designed to, but not limited to be used to generate static websites.

The produced HTML is always consistently formatted and sorted.

> [!IMPORTANT]
> Mend writes into **stdout** instead of a file. This is **not** a limitation, it's an [important advantage](#taking-advantage-of-stdout).

> [!TIP]
> If you are on Linux, you can also provide inputs from a file using tools like [jq](https://jqlang.org/):
>
> ```bash
> cat <input.json> | jq -c . | xargs -0 -d "\n" -I {} mend -i {} <input.html>
> ```
>
> This will pass the contents of `<input.json>` file as parameters for `<input.html>`

<!-- vim-markdown-toc GFM -->

- [Example](#example)
- [Taking advantage of stdout](#taking-advantage-of-stdout)
  - [Writing to a file](#writing-to-a-file)
  - [Using in tools](#using-in-tools)

<!-- vim-markdown-toc -->

# Example

Source file:

```html
<mend:extend src="std:root">
  <head>
    <!-- some comment -->
    <mend:include src="std:meta" />
    <meta name="author" content="github.com/bbfh-dev/mend" />
    <meta name="description" content="An example website" />
    <title>
      {{ -to-lower -to-snake-case -capitalize -invert ^.page.title }} ({{
      -get-length ^.page.title }})
    </title>
  </head>

  <body>
    <mend:include src="header.html" :color="#ffffff" />
    <mend:slot />
    <section>
      <mend:range for="^.items">
        <div id="@index">
          <mend:if value="{{ @index == 0 }}">
            <b>FIRST!</b>
          </mend:if>
          <mend:unless value="{{ @index == 0 }}">
            <b>NOT FIRST!</b>
          </mend:unless>
          <span data-not-hello-world="{{ @.name != Hello World }}">
            {{ -quote @.name }}
          </span>
          <footer>This is not always here: {{ -quote @.count ||}}</footer>
        </div>
      </mend:range>
    </section>
  </body>
</mend:extend>
```

Using:

```bash
mend example/root.html -i '{"page": {"title": "Hello World"}, "items": [{"name": "Hello", "count": 1}, {"name": "b", "count": 15}, {"name": "c"}]}'
```

Results in:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- some comment -->
    <meta charset="UTF-8" />
    <meta content="text/html; charset=utf-8" http-equiv="Content-Type" />
    <meta
      name="viewport"
      content="user-scalable=yes, initial-scale=1.0, width=device-width"
    />
    <meta name="author" content="github.com/bbfh-dev/mend" />
    <meta name="description" content="An example website" />
    <title>hELLO_WORLD (11)</title>
  </head>
  <body>
    <header>
      <svg
        width="16"
        height="16"
        xmlns="http://www.w3.org/2000/svg"
        viewbox="0 0 16 16"
        fill="#ffffff"
      >
        <path
          d="m6.766 2.282-5.532 9.581a1.425 1.425 0 0 0 1.234 2.137h11.06a1.425 1.425 0 0 0 1.234-2.137l-5.532-9.581a1.425 1.425 0 0 0-2.468 0zm1.234 1.79c0.5523 0 1 0.4477 1 1v4c0 0.5523-0.4477 1-1 1-0.5523 0-1-0.4477-1-1v-4c0-0.5523 0.4477-1 1-1zm0 7c0.5523 0 1 0.4477 1 1 0 0.5523-0.4477 1-1 1-0.5523 0-1-0.4477-1-1s0.4477-1 1-1z"
        />
      </svg>
      This is a header!
    </header>

    <section>
      <div id="0">
        <b> FIRST! </b>
        <span data-not-hello-world="false"> "Hello" </span>
        <footer>This is not always here: "1"</footer>
      </div>
      <div id="1">
        <b> NOT FIRST! </b>
        <span data-not-hello-world="true"> "b" </span>
        <footer>This is not always here: "15"</footer>
      </div>
      <div id="2">
        <b> NOT FIRST! </b>
        <span data-not-hello-world="true"> "c" </span>
        <footer>This is not always here:</footer>
      </div>
    </section>
  </body>
</html>
```

# Taking advantage of stdout

## Writing to a file

If you are using a proper shell, simply [redirect](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) the output to a file

```bash
# Writes the result into output.html
mend ... > output.html

# If you want to APPEND to a file instead (suppose you are composing an HTML file out of different ones)
mend ... base.html > output.html
mend ... file2.html >> output.html
```

## Using in tools

If you are using a proper shell you can also [pipe](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) the result into a different program

```bash
# Add syntax highlighting to the output (adds color)
mend ... | bat -l html
```
