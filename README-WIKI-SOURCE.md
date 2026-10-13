# KOMPOSE GitHub Wiki Source

This folder is the **canonical English-language wiki source** for the v0.2.0 reference release. These Markdown pages can be imported into GitHub's separate wiki Git repository, usually `<OWNER>/<REPO>.wiki.git`, after creating and enabling the wiki.

- `Home.md`: homepage.
- `_Sidebar.md`: sidebar navigation.
- `_Footer.md`: persistent footer.
- Remaining `*.md` files: topic pages.

## Synchronization

A GitHub wiki uses a **separate Git repository** from the project's source code. Changes must be synchronized intentionally. Avoid `git push --force` on any collaboratively edited wiki.

Wiki page links use GitHub's `[[Page-Name|Label]]` syntax. The normative source of structural contracts remains `contracts/`: this wiki explains the system and links to paths in the code repository.

## Publish after creating the GitHub repository

1. Publish the KOMPOSE source to a GitHub repository under appropriate access permissions.
2. Enable the **Wiki** feature and create its first page.
3. Clone the wiki using the URL shown by GitHub (`git clone https://github.com/OWNER/REPO.wiki.git`).
4. Copy `wiki/*.md` to the wiki repository; omit `README-WIKI-SOURCE.md` if it should not be published as a wiki page.
5. Run `git add . && git commit -m "docs: publish English KOMPOSE wiki" && git push`.

Publication and GitHub permissions remain with the repository owner. **No online wiki is created by the provided archives.**
