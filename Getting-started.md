To get started with Lander, you'll first need to download the main program, `lander.lua`, and place it somewhere so that you can run it from the command line. Also download the Markdown library from `http://www.frykholm.se/files/markdown.lua` and place it somewhere so that it can be `require`d.

Unfortunately, because this library only works with Lua 5.1, you will need this Lua version installed on your system.

## Setup
To create a website, Lander needs a couple of special files and folders, to generate the site from. Luckily, Lander can create these necessary files and folders for you:
```
$ lua lander.lua setup [directory]
```

This will create all necessary subdirectories and files for a new Lander site in [directory]. If no directory is
given, the working directory will be used.

## Files and folders
When you set up a site, the following directory structure is created in the
target directory:
```
/
|- _includes/
|- _output/
|- _pages/
|  |- index.html
|  |- post.html
|- _posts/
|- _config.lua
```

### _includes
The `_includes` directory contains HTML files that can be included in your main pages.
This is useful for recurring items like a menu or a footer.

### _output
The `_output` directory is where the site will be placed when it is built.
The contents are ready to be copied to your web server.

### _pages
The `_pages` directory contains all pages of your website. These pages can contain
HTML code and Lua templates, which will be covered later. These pages will be copied
to the output directory after processing.

### _posts
The `_posts` directory should be filled with all your blog posts. They are written
in Markdown and should contain a piece of template code that describes the post.
How this works exactly will be covered later.

### _config.lua
The configuration file, `_config.lua`, contains a Lua table in which the site configuration
variables are stored. More info on how this works can be found in the next section.

Before continuing, it might be useful to check out an example Lander site here: https://github.com/InputUsername/Lander/tree/master/example

Next section: [the site configuration](https://github.com/InputUsername/Lander/wiki/The-site-configuration)