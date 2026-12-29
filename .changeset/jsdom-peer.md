---
"@marko/testing-library": major
---

Make `jsdom` an optional peer dependency, so a project picks the version its test runner can load. Only server side tests use it: a project that has them must now list `jsdom` in its own `devDependencies`.
