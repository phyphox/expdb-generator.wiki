# How to use the wiki

## Reading the wiki

The sidebar to the right leads you to more information on a specific topic. To make it easier to follow there are examples given from time to time:
> _This would be the example:_ Example 
>
> _code is even specially characterized:_ `foo()`

> _If there is second blockquote following, it is an explanation specific to the example:_ `foo` and `bar` are typical placeholders for examples in computer science. There's a [reference](https://en.wikipedia.org/wiki/Foobar) for more information

## Editing and expanding the wiki
The project uses GitHub's wiki function. It is not the most powerful, but it's independent of other tools and is deemed sufficient.

GitHub offers to edit the entries online. Alternatively, you can clone the wiki locally and work offline. Since you probably won't have permission to push and edit to the repository, you will most likely need to clone the wiki. Either way all content is written in Markdown, you can find a good tutorial [here](https://www.markdownguide.org/getting-started/). Please be aware that if you write a new page it will not automatically show up in the sidebar. You need to edit `_sidebar.md` to include your page. To keep the structure you should follow the used naming convention, where each 'subfolder' and file starts capitalized: 
`Section name Title of your page`

> This page is titled `Home How to use the wiki`

You can then set the 'Title of your page' as a level 1 heading directly at the beginning of your file. Here you can choose the capitalization freely: `# Title of Your Page`