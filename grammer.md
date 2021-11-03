## Introduce TextMate Grammar System for syntax highlighting

Current syntax highlighting system is very slow, and there are noticeable lags when scrolling large C++ files which contain complex syntax elements.

Previously, most of people suggest something like nvim-treesitter which will analyze source code in a background treesitter process and render keywords in the foreground with text-property. 

But is it really a good idea ? I don't really think so, 
at least 4 disadvantages for treesitter like solutions:

- power consumption: an extra background job is required, cause less battery life and more carbon dioxide.
- buffer sync: code must be written very carefully to guarantee that the source code in two process (vim/treesitter) are exactly same, coc/nvim-treesitter sends the whole buffer to the background every time `changetick` increase to prevent such things, which is a little flaky.
- reliability: an external program installed by user is not reliable enough, they are plenty of errors in version compatibilities and environment errros, people need take extra efforts to get syntax highlighting work.
- poor parse quality: treesitter is a great project, but language parsers are contributed by people all over the world and their quality are not under control (performance issues or inaccurate result in certain languages).

Background syntax highlighter is still immature, there are still many other strange [issues](https://github.com/nvim-treesitter/nvim-treesitter/issues) in nvim-treesitters:

https://github.com/nvim-treesitter/nvim-treesitter/issues

If we introduce something like this, we shall take all these issues into account.

## TextMate Grammar

Syntax highlighting is the most important part of a editor, better not rely on any uncontrollable external programs. 

We need some new things can satisfy such goals below:

- reliable
- mature enough
- good performance
- accurate
- low power consumption
- work in the same process
- no need to install external programs

And TextMate's grammar engine is really a good candidate which is widely used in many IDE/editors, including: vscode (see [syntax-highlight-guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide) for details), sublime and many others.

> VS Code uses [TextMate grammars](https://macromates.com/manual/en/language_grammars) as the syntax tokenization engine. Invented for the TextMate editor, they have been adopted by many other editors and IDEs due to large number of language bundles created and maintained by the Open Source community.
> 
> TextMate grammars rely on [Oniguruma regular expressions](https://macromates.com/manual/en/regular_expressions) and are typically written as a plist or JSON. You can find a good introduction to TextMate grammars here, and you can take a look at existing TextMate grammars to learn more about how they work.

