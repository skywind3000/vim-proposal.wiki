## Introduce TextMate Grammar System for syntax highlighting

Current syntax highlighting system is very slow, and there are noticeable lags when scrolling large C++ files which contain complex syntax elements.

Previously, most of people suggest something like nvim-treesitter which will analyze source code in a background treesitter process and render keywords in the foreground with text-property. 

But is it really a good idea ? I don't really think so, 
at least 3 disadvantages for treesitter like solutions:

- power consumption: an extra background job is required, cause less battery life and more carbon dioxide.
- buffer sync: code must be written very carefully to guarantee