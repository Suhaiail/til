# AbortController

> Learned: 2026-12-16

Use `AbortController` to cancel fetch requests:
```javascript
const ctrl = new AbortController();
fetch(url, { signal: ctrl.signal });
ctrl.abort();
```
