# Preslee's Christmas & Birthday List

A shareable gift list. Anyone with the link taps an item, types their name, and it comes off the list
so nobody buys the same thing twice.

Live: https://djbenthomas.github.io/preslee-christmas-list/

## How it works
- Page is static (GitHub Pages).
- Shared state lives on a public ntfy topic (`preslee-gifts-4f8d2c-8a71b`), read/written from the browser.
- `claims.json` is the durable floor, used if the channel is cold.
- Nothing to log into. No accounts. No cost.
