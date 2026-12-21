# Guidelines — Liora landing pages index

This repo holds a single page: `index.html`. It lists every Liora landing page by language and category. Most of the time, the task is to check the landing page repos for newly created pages and add them to the index.

## Source repos

| Local repo | Domain | Index section |
| --- | --- | --- |
| `~/Sites/liora-lp/fr` | `formation.liora.io` | FR (Data, Cyber, Dev, Digital, Nouveau design, Secondaire, Lizaru) |
| `~/Sites/liora-lp/alternance` | `alternance.liora.io` | FR → Alternance |
| `~/Sites/poei-landing-page` | `poei.liora.io` | FR → POEI |
| `~/Sites/career-landing-page` | `career.liora.io` | FR → Career |
| `~/Sites/quiz-landing-page` | `quiz.liora.io` | FR → Quiz |
| `~/Sites/certification-landing-page` | `certification.liora.io` | FR → Certification |
| `~/Sites/liora-lp/en` | `courses.liora.io` | EN |
| `~/Sites/liora-lp/de` | `weiterbildung.liora.io` | DE |

The legacy repos (`cyberuniversity-landing-page`, `devuniversity-landing-page`, `datascientest-landing-page`) are not part of the index.

## Finding missing pages

1. Run `git fetch` in each source repo and compare against the remote branch, so you work from the latest state.
2. Use each repo's `src/templates/*.html` files as the reference. Each file maps to `https://<domain>/<file-name>`.
3. Compare that list with the links in `index.html`, both ways: pages missing from the index, and index links pointing to a deleted page.
4. Skip pages not meant for the index: `index`, `404`, templates (`_poei-template`) and test pages (`*-test`, `test-*`). Report them separately without adding them.
5. Flag any page that has no file in `dist/` yet: it is probably not deployed.
6. Present the list and ask for confirmation before editing the index.

## Adding a page

- Put the link in the section and subcategory matching the page's domain and topic.
- Copy the markup and classes of the neighbouring links exactly, including `target="_blank"`.
- Use the page's `<title>` as the label, shortened like the neighbouring links. Labels stay in the page's language.
- When a page is a new version of an existing one, use the version group (`version-group`, V1, V2… links).
- Do not touch `index.css` or `index.js` unless needed. Prefer Bootstrap utilities.

## Commits

- Never mention Claude or any AI tool in commits: no `Co-Authored-By` line, no signature, no mention in the message.
- Message format: `Scope: Imperative verb + short description`, in English, on a single line, no trailing period. Examples: `POEI: Add new page`, `Business Analyst: Add new page`, `Ebook: Add Outils IA`.
- The scope is the name of the page, section or topic concerned (`Index`, `POEI`, `Choisir mon parcours`, `Style`, `Fix`, etc.).
- Only commit files related to the requested change, adding them explicitly by path rather than with `git add .`.
- Only commit when explicitly asked.
