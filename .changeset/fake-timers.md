---
"@marko/testing-library": patch
---

Fix `render`, `rerender` and `fireEvent` never resolving with Jest's fake timers and `@marko/jest` 7. A Tags API template still updates only once the test advances the timers.
