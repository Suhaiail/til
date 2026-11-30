# AbortController

> Learned: 2026-11-30

Use `AbortController` to cancel fetch requests:
```javascript
const ctrl = new AbortController();
fetch(url, { signal: ctrl.signal });
ctrl.abort();
```
