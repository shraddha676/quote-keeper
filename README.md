# Quote Keeper

A quote of the day and new quotes from an outside API, with a built-in list when the service is down, and a searchable list of saved quotes you can copy.

**Live app:** PASTE YOUR RENDER LINK HERE

**Built for:** Workora Full Stack Development, Task 4 (Quote Generator with History)

![Screenshot of the app](screenshot.png)

## What it does

- A quote of the day that stays the same until midnight, India time
- New quotes from DummyJSON, with a built-in list when the service is slow or down
- Save quotes with no repeats, then search and remove them
- Copy any quote to the clipboard

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.
4. To clear the saved quotes, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/quotes/random | A new quote: `{ text, author, source }` |
| GET | /api/quotes/today | The quote of the day, the same until midnight in India |
| GET | /api/favorites?q= | Saved quotes, newest first. `q` searches them |
| POST | /api/favorites | Saves `{ text, author }`. Answers 201, 400, or 409 if already saved |
| DELETE | /api/favorites/:id | Removes a saved quote. Answers 204, or 404 |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- `npm run check` runs check-api.mjs against the running server (add a URL to test the live app).
- I also clicked New quote, Save, Copy and Remove in the browser, reloaded to confirm the quote of the day stays put, and started the server with `QUOTES_API_URL=http://localhost:9` so the built-in fallback still works when the quote service is unreachable.

## What this project taught me

I learned how a Node server sits between the page and an outside API: it sets a time limit, checks the answer, and falls back to a built-in list so the page always gets a quote. The hardest part was keeping the quote of the day stable when the service fails, by caching with India's date and `builtInQuote(date)`. Next I would put the saved quotes in a real database so they survive free-host restarts, then deploy the app on Render.
