# Nova share redirect

Tiny static page used by Nova's **Shop-Link kopieren** button.

It accepts the `shop`, `objectId` and `title` query parameters and forwards them
to the desktop app:

```text
hydralauncher://game?shop=...&objectId=...&title=...
```

Everything happens in the browser. The page stores no data and has no analytics.
