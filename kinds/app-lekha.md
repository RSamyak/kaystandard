# Lekha

Applies to a lekha.  `app.md` also applies.

Start from `kaystandard-template-app-lekha`.  Each app has its own `<app>-template-data`; the owner makes a private repo from it.

- Four layers.  Remote: files in a repo, read and compare-and-swap write by opaque id.  Log: events to files and back.  Store and sync: what the device keeps, and how it comes to match the repo.  Book: the app's events, its `fold`, and its page.
- The remote is an interface.  GitHub and a folder are adapters.  The host is a transport, never the data model.
- The book is pure.  No DOM, storage, or network.
- `lekha/` is vendored from the template at a pinned commit.  Not edited in the app.
- Layout: `<book>/meta.json`; `<book>/log/<device>/<yyyy-mm>.jsonl`.  A device appends only to its own files.
- Secrets travel after `#`.  Never in a file, never sent to the page's host.
- No build, no framework, no dependencies.
