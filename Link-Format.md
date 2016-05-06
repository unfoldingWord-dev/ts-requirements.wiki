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

Key points regarding the structure of wiki styled links and their order of appearence:
* `language` the language of the linked content
* `type` the data type of the linked content
* `sub-type(s) (optional)` any number of strings may be inserted with appropriate delimiting.
* `reference (optional)` ends the link and provides the chapter-reference/frame reference

A reference must be either a single integer or two integers separated with a hyphen.

> NOTE: a link may not need a reference or sub-type(s). For example `[[en:obs]]` would open to the beginning of OBS.

###Markdown - url style

Links that are titled should only be used when referencing external content. Internal links can have their title's automatically fetched from the content that is referenced.
* `[Google](http://google.com)`

##Link Types
When creating a wiki styled link you must use a valid link type otherwise you link will not work correctly. Below are a list of valid link types and how they should be handled.

> THOUGHT: it might be nice to unify this with the types we specify in [[Target Translation#types]]. This would make it a lot easier to manage links since the types defined for target translations are more generic than what is defined below. It would also keep linking consistent with how we identify resources.

###tw
A translationWord link has a single sub-type and no reference. The sub-type should be the slug of the translationWord you are linking to.

```
[[en:tw:jesus]]
```

The title should be rendered as `Jesus`. You can programmatically look up the title of the `jesus` translationWord.


###bible
A Bible link has a sub-type and a reference. The sub-type should be the slug of the Bible project and the reference should be the chapter and verse/frame. When parsing the link you should first assume the reference is a `chapter-frame`. If no frame can be identified you should treat it as a `chapter-verse` and identify which frame contains the verse then link to that frame.

```
[[en:bible:gen:01-02]]
```

The title should be rendered as `Genesis 1:2`. You can programmatically look up the title of the `gen` bible project.

###obs
An Open Bible Stories link has a reference and no sub-type. The reference should be the chapter and frame.

```
[[en:obs:01-02]]
```

The title should be rendered as `Open Bible Stories 1:2`. You can programmatically look up the title of the obs project.