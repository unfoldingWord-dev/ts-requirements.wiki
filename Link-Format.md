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

###Markdown
* `[[tw:en:jesus]]`
* `[[obs:en:01-02]]`
* `[[bible:en:gen:01-02]]`
* `[[bible/en/gen/01-02]]`

**Titled**
* `[Jesus](tw:en:jesus)`
* `[OBS 1:2](obs:en:01-02)`
* `[Gen 1:2](bible:en:gen:01-02)`
* `[Gen 1:2](bible/en/gen/01-02)`
