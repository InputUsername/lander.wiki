Pages and blog posts can contain Lua templates, which are snippets of Lua code
that are embedded in the content and executed before the content is written to
the output directory. The output of these snippets is substituted in their place.
If you're familiar with PHP, this works more or less the same way.

Lua templates are surrounded by `<%` and `%>`, that is, blocks denoted by `<%` and `%>`
can contain Lua code. When the code is run, output is collected and after the snippet
has finished executing, it will be replaced by the output.

Example: `<% echo("Hello world!") %>`
This will replace, in the contents of the file where it resides, everything between
the `<%` and `%>` with `Hello world!`

## Built-in functions
These templates can use all built-in Lua functions. In addition to that, there are some
useful functions and variables that Lander provides:

### `echo(...)`
Takes a variable number of arguments. Writes every argument to the output of the snippet.
Note that functions like `print()` will write output to STDOUT; this means that `print()`
and friends won't output anything in your page! Use `echo()` for that.

### `include(file)`
Includes a file from the `_includes` directory. This basically writes it to the snippet's
output. The include file is directly included, so includes cannot contain template code.

### `config`
The config variable that is set in `_config.lua` is available in every piece of template code.
An example use of this is showing the site name in the `<title>` tags of a page. More about this in the section about [the site configuration](https://github.com/InputUsername/Lander/wiki/The-site-configuration).

### `posts`
In pages, that is, HTML files placed in the `_pages` directory, the special variable
`posts` is available.* This is a Lua array (table) containing the site's posts, parsed
from the files in the `_posts` directory. The posts are ordered by their timestamp,
in descending order (newest post first). Every element of the posts is a table
describing the post. More info on the format of these tables in the next section.

\* The exception to this is the `_pages/post.html` file.

Next section: [writing blog posts](https://github.com/InputUsername/Lander/wiki/Writing-blog-posts).