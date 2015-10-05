Posts are written in Markdown format, which is a simple file format that supports
multiple kinds of markup. This way you can easily add styling like emphasised or
strong text and block quotes. More on Markdown at http://daringfireball.net/projects/markdown.

## How to create a post
Your posts should be stored in the `_posts` folder. The file name doesn't matter, as long as it's a Markdown file (`.md` or `.markdown`).

The post file can contain Markdown syntax and [Lua templates](https://github.com/InputUsername/Lander/wiki/Lua-template-code). It should contain at least one piece of template code, in which a table `post` should be defined. This table must contain the following elements:

* `title`: whe post title
* `timestamp`: when the post was written (will be used to sort the posts)

Other properties can be added as desired, but are not necessary.

## Example post
```markdown
<%
post = {
	title = "Hello there!",
	timestamp = 1442265761,
}
%>

Hello!

*This is a post!*

**Just testing Markdown**
```