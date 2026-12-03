---
'@inkforge/editor-html': patch
---

An encoded carriage return (`&#13;`) in text is written as `&#13;` again instead of a raw carriage return, which read back as a line feed and so did not survive a second check. In a code block it is a line break. Found by fuzzing the CMS server port of the same rules.
