# Changelog

## Unreleased

- Fix: links to `.md` files now point to the generated page (`./overview/01-introduction.md` → `overview/introduction.html`) on every page, including the home page. A link to a missing page prints a warning during the build.
- Fix: links between pages of the same section no longer get `../` added (`./03-users.md` → `users.html`; a `users.html` link is kept as is).

## 0.1.0

- Initial release
