# A book of books

A small illustrated book of book recommendations.

## Add a book

1. Open `books.json` on GitHub and click the pencil icon to edit it.
2. Copy one of the existing books (everything from `{` to `}`) and paste it at the end of the `books` list.
3. Put a comma after the `}` of the book before it. The last book has no comma after it.
4. Change the fields:

```json
{
  "title": "Book title",
  "author": "Author name",
  "tags": ["genre", "second genre"],
  "margin": "a short handwritten line",
  "art": "",
  "note": "Why you recommend it."
}
```

5. Click **Commit changes**. The site updates within a minute or two.

`margin` is optional. `art` can be left empty: new books get a default hand-drawn picture. The existing drawings are `door`, `mask`, `ghost`, `mars`, `robot`, `satchel`, `paris` and `candle`.

If the site shows "The pages couldn't be loaded", there's usually a missing comma or quote in `books.json`.

## Change the intro or closing

Edit the `intro` paragraphs or the `closing` line at the top of `books.json`.
