# Link Format

This page specifies the link format that tS accepts and uses.

## Description

DokuWiki `[[link:here]]` or Markdown `[title here](link/here)` link format is acceptable for the container.  Inside the link, either a colon `:` or forward slash `/` may be used as the path separator. If referencing a book passage the chapter and verse/frame reference needs to be separated by a hyphen `-`.

## Examples

Valid examples of links:

###DokuWiki (deprecated)
The primary difference between the DokuWiki format and the Markdown format is the organization of data within the link.
* `[[en:tw:canaan]]`
* `[[en:tw/canaan]]`
* `[[en/tw/canaan]]`
* `[[bible:en:gen:01-02]]`

###Markdown - wiki form
* `[[tw:en:jesus]]`
* `[[obs:en:01-02]]`
* `[[bible:en:gen:01-02]]`
* `[[bible/en/gen/01-02]]`

**Titled**

Links that are titled should only be used when referencing external content. Internal links can have their title's automatically fetched from the content that is referenced.
* `[Google](http://google.com)`
