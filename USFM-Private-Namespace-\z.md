This page details how we are using the `\z` namespace in USFM to define certain metadata related to translations.  Clients and servers in the Door43 ecosystem should implement this specification if they want to make the most use of the data encoded in our translations.

Note: *this is a draft specification*.

## Chunk Markers `\zc`

Chunks of a passage suitable for translating at one time should be marked with `\zc`.  This marker should occur on its own line.

Example:
```
\zc
\c 1
\p
\v 1 Jude, a servant of Jesus Christ, and brother of James, to those who are called, beloved in God the Father, and kept for Jesus Christ:
\v 2 may mercy to you and peace and love be multiplied.
```

### Positioning of chunk markers

**Case 1**: Chunk markers should not be placed immediately after a paragraph marker. At least one verse marker must come between a paragraph marker and a chunk marker, or the chunk marker must be placed immediately before the paragraph marker. The paragraph marker must be included in the same chunk as the first verse following it.

Incorrect: In this example the paragraph marker belongs to the previous chunk.
```
\p
\zc
\v 7 Then Herod secretly called the learned men to ask them exactly what time the star had appeared.
\v 8 He sent them to Bethlehem, saying, "Go and search carefully for the young child. When you have found him, bring me word, so that I also may come and worship him."
```

Correct:
```
\zc
\p
\v 7 Then Herod secretly called the learned men to ask them exactly what time the star had appeared.
\v 8 He sent them to Bethlehem, saying, "Go and search carefully for the young child. When you have found him, bring me word, so that I also may come and worship him."
```