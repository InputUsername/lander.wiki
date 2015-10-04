The site configuration can be changed by editing `_config.lua`. By default,
it contains the following settings:
```lua
{
    siteName = "A website",
    pagesAsDirectories = false,
}
```

`siteName` is rather obvious; it's the name of the site.

`pagesAsDirectories` causes pages to be converted to a directory, for example:
somepage.html will be copied to the output directory as `/somepage/index.html`
That way, you can navigate to your page by visiting `/somepage/` instead of `/somepage.html`.

Note that most settings don't have any impact on the creation of your site. They
can be placed here for easy reference later, in template code.

Next section: [Lua template code](https://github.com/InputUsername/Lander/wiki/Lua-template-code)