---
'@inkforge/editor-html': minor
'@inkforge/editor-react': patch
---

`cms-body-v2` writes the `http` and `https` scheme of a link in lower case, so `HTTPS://example.com` is stored as `https://example.com`. The host and the rest of the address are unchanged. The controller-based editor applies the same rule to typed addresses and host picker results. `cms-body-v1` keeps addresses as typed.
