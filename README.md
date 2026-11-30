# character-pages

## API
Rick and Morty API: https://rickandmortyapi.com

## How paging works
- What does ?page= in the URL do?
    Determines the page that the browser is retrieving and displaying information for.

- What does your page variable do when someone clicks Next?
    Clicking Next adds 1 to the numeric value of the variable, then fetches again.

- How does your code know there are 42 pages, and how do your buttons stop at the ends?
    Your code only remembers 1 number: the page it is on. The .disabled property is activated for the Prev button on page 1, and for the Next button on page 42. This is set manually by the user.

## Live site
    - Live Pages: https://rja87sd.github.io/character-pages/

| # | What changed? | Commit Message | Branch |
|---|---------------|----------------|--------|
| 1 | Created page, added styling, and JavaScript to populate with cards and information. | Load the first page | Main |
| 2 | Added Prev and Next button functionality. | Add Next and Prev | Main |
| 3 | Added page label and stop functionality for buttons on first and last pages. | Page label and stop at the ends | Main |