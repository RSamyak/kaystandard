# Lekha

Applies to a lekha.  `app.md` also applies.

Start from `kaystandard-template-app-lekha`.  Each app has its own `<app>-template-data`; the owner makes a private repo from it.

- The book is pure.  No DOM, storage, or network.
- `lekha/` is vendored from the template at a pinned commit.  Not edited in the app.
- Secrets travel after `#`.  Never in a file, never sent to the page's host.
- No build, no framework, no dependencies.
