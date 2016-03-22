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

