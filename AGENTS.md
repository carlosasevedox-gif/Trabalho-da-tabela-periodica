# AGENTS.md

This public repository is a school project: the periodic table with its 118 elements, in one HTML page and one
stylesheet, with no JavaScript. The page is in Portuguese. Anything committed here is public. This file tells Codex
how to review pull requests here (added 21/12/2026). Write every review comment in English.

## Code Review Rules

Flag a finding as P0 or P1 only when it is a serious, real risk from the lists below; anything else is a short
suggestion and never blocks. A review approves nothing: Carlos merges.

### Blocks: a wrong fact or a missing element

- An element whose symbol, name, atomic number, atomic mass or category (the colour class of its cell) is wrong.
  Say which value is wrong, the right one and the source. Masses use the Portuguese decimal comma ("1,008"), and
  Portuguese names are right as they are: neither is an error.
- An element removed, repeated or moved to the wrong group or period. The table has 118 elements.

### Blocks: nothing private or unsafe goes public

- Real personal data of a student or teacher (phone, e-mail, documents, class list), in any file.
- A key, token or password for any service, in any file.
- A script, tracker or outside file that the page needs to open. It must keep working by opening `index.html` in a
  browser.

### Suggestions only (never P0/P1)

- Accents in the element names, the page language (`lang="pt-BR"`), the page title, contrast and small screens.
- Wording, naming and style.
