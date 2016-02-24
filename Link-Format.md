# Link Format

This page specifies the link format that tS accepts and uses.

## Description

Markdown Wiki `[[link:here]]` or Titled `[title here](link/here)` links are acceptable containers.  Inside the link, either a colon `:` or forward slash `/` may be used as the path separator. If referencing a book passage the chapter and verse/frame reference needs to be separated by a hyphen `-`.

## Examples

Valid examples of links:

###Markdown - wiki style
This is very similar to the DokuWiki link format except it does not support link titles.

* `[[en:tw:canaan]]`
* `[[en:tw/canaan]]`
* `[[en/tw/canaan]]`
* `[[en:obs:01-02]]`
* `[[en:bible:gen:01-02]]`

Key points regarding the structure of wiki styled links:
* language
* type
* sub-type (optional)
* reference

A reference must be either a single integer or two integers separated with a hyphen.

###Markdown - url style

Links that are titled should only be used when referencing external content. Internal links can have their title's automatically fetched from the content that is referenced.
* `[Google](http://google.com)`
