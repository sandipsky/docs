# 31 TanStack Query: Exercises

**How to do these:**

- Work in your practice app, one folder per exercise: `src/ch31/ex1/`, and so on.
- Install TanStack Query and its devtools, and set up `QueryClientProvider` and `ReactQueryDevtools` in `main.tsx`, as in the notes.
- Reuse your `src/api/` files from chapter 30: `client.ts`, `books.ts`, and `meals.ts`.
- Exercises 2, 3, 5, and 6 use the practice API. Keep it running with `npm run api` in a second terminal.
- Exercises 7 and 8 use the Rick and Morty API. Add the `rickAndMorty` instance and `src/api/characters.ts` from the notes first.
- **Two sittings.** Exercises 1 to 5 go with the notes up to "Reusing queries". Exercises 6 to 8 go with the sections after it: refetching, lazy queries, pagination, and infinite lists.
- Keep two panels open: the DevTools **Network** tab, and the TanStack Query devtools (the floating button in the corner of your page).
- An exercise is done when it works in the browser, VS Code shows no red squiggles, `npx tsc -b` prints nothing, and the Console has no unexpected errors.
- Try on your own first. Only open a hint if you've been stuck for a while.
- When you're done, ask Claude to check your code.

---

## Exercise 1 (Easy): The recipe search, one more time

You've written this search three times now: by hand in chapter 18, with a hook in chapter 21, and with Axios in chapter 30. This is the last time, promise.

In `src/ch31/ex1/Ex1.tsx`:

1. A search box whose text goes through `useDebounce` (400ms) and then into `useQuery`, using `searchRecipes` from `src/api/meals.ts`.
2. Show four states: "Type something to search", "Searching...", an error, and the results (or "No recipes found").
3. Don't run a request for an empty search. Pass `signal` on to Axios.
4. Search `chicken`, then `beef`, then `chicken` again. Write down what happened on the third search, and what the Network tab showed.
5. **Break it on purpose (1):** take `query` out of the query key, so it's just `["recipes"]`. Search for two different things. Write down what you see, and why. Then put it back.
6. **Break it on purpose (2):** move your `isPending` check above the empty-search check. Clear the box. Write down what the page says, and why. Then put it back.
7. Count the lines in your component and compare them with your chapter 18 version. Write both numbers in a comment.

<details>
<summary>Hint 1</summary>

The key and the function go together: `queryKey: ["recipes", debouncedQuery]` and `queryFn: ({ signal }) => searchRecipes(debouncedQuery, signal)`. Use the *debounced* value in both, not the live one.

</details>

<details>
<summary>Hint 2</summary>

For step 6: a query with `enabled: false` and no data is pending, but not fetching. It will never leave that state on its own. Reread the "Watch out for this one" part of the notes.

</details>

---

## Exercise 2 (Easy): Cache experiments

Time to watch the cache work, with the reading list. No new features, just experiments. Write what you see in comments as you go.

In `src/ch31/ex2/Ex2.tsx`:

1. Build `BookCount` and `BookTitles` from the notes, both using the key `["books"]`. Render both.
2. **One request:** check the Network tab. How many `GET /books` requests were there? In the devtools panel, how many components does it say are using `["books"]`?
3. **Instant return:** add a **Show / hide** button around both components. Hide them, and look at the query's state in the devtools. Show them again. Did you see "Counting..."? Did a request run?
4. **Refetch on focus:** switch to another browser tab, then back to your app. Watch the Network tab.
5. **Fresh for a while:** give both queries `staleTime: 30 * 1000`. Repeat step 4 straight away, then again after 30 seconds. Watch the query's label change in the devtools.
6. **Thrown away:** give both queries `gcTime: 5000`. Hide the components, wait 10 seconds, and watch the devtools. Then show them again. What's different from step 3?
7. **Server state, for real:** with the page open, edit `db.json` by hand and change a book's title. Save. Look at your page (nothing changes yet). Now switch to another browser tab and back. What happened, and which default made it happen?

<details>
<summary>Hint 1</summary>

The number next to a query in the devtools is how many components (called **observers**) are using it right now. When it drops to 0, the query becomes **inactive**, and the `gcTime` countdown starts.

</details>

<details>
<summary>Hint 2</summary>

If step 7 doesn't update, check your `staleTime`. From step 5, the data may still count as fresh, and fresh data isn't refetched on focus. Set `staleTime` back to the default and try again.

</details>

<details>
<summary>Hint 3</summary>

If steps 4 and 7 do nothing at all, check *how* you left the page. v5 only notices when the tab stops being visible and becomes visible again. Switching browser tabs does that. Clicking on another window that sits next to the browser doesn't.

</details>

---

## Exercise 3 (Medium): The reading list, with mutations

In chapter 30's exercise 3, you reloaded the list by hand after every change. Let's do it properly.

In `src/ch31/ex3/Ex3.tsx`:

1. Show every book with `useQuery` and the key `["books"]`.
2. An **Add a book** button (hard-coded values are fine) using `useMutation` with `addBook`.
3. A `<select>` on each book to change its status between `want`, `reading`, and `finished`, using `updateBook`.
4. A **Delete** button on each book, using `deleteBook`.
5. Every mutation invalidates `["books"]`. Disable each control while its mutation is pending.
6. A separate `ReadingSummary` component, placed somewhere else on the page, that shows `2 want to read · 1 reading · 2 finished`. It gets **no props**: it calls `useQuery` with the same key. It must update by itself after every change.
7. Add three filter buttons: **Want**, **Reading**, **Finished**. Add a function `getBooksByStatus(status: BookStatus)` to `books.ts` that uses `params: { status }`, and give the filtered list the key `["books", { status }]`. Change a book's status and check that the filtered list updates too, even though you only invalidated `["books"]`.
8. In a comment, compare this with chapter 30's exercise 3. How many "reload the list" calls did you need this time?

<details>
<summary>Hint 1</summary>

`mutationFn` takes one argument. For the status change, pass an object and unpack it: `({ id, status }: { id: string; status: BookStatus }) => updateBook(id, { status })`.

</details>

<details>
<summary>Hint 2</summary>

The counts in `ReadingSummary` are **derived**: `filter` the books during render and count them ([chapter 08](../08-state/notes.md)). Don't store them in state.

</details>

<details>
<summary>Hint 3</summary>

For step 7: invalidating `["books"]` matches every key that *starts with* `"books"`. So `["books", { status: "want" }]` is marked out of date too. That's why keys go from general to specific.

</details>

---

## Exercise 4 (Medium): One query waits for another

Back to [chapter 18's exercise 5](../18-fetching-data/exercises.md): choose a category, then see its meals. That needed two effects and two sets of state. Let's see how it looks now.

In `src/ch31/ex4/Ex4.tsx`:

1. Add two functions to `src/api/meals.ts`: `getCategories()` (from `/list.php`, with `params: { c: "list" }`) and `getMealsByCategory(category: string, signal?: AbortSignal)` (from `/filter.php`, with `params: { c: category }`).
2. A `<select>` of categories from a query with the key `["categories"]`. Categories hardly ever change, so give it `staleTime: Infinity`.
3. A second query for the chosen category's meals. It must not run until a category is chosen.
4. A default `-- choose a category --` option. Choosing it again clears the meal list.
5. Choose **Beef**, then **Chicken**, then **Beef** again. The third choice should be instant.
6. While a *background* refetch runs, show a small `Updating...` next to the list, without hiding it.
7. Count your lines against your chapter 18 version, and write both numbers in a comment. Did you need to do anything special to keep the two loading states separate?

<details>
<summary>Hint 1</summary>

This is called a **dependent query**: one that waits for something else first. It's just `enabled`. Something like `enabled: category !== ""`, with `category` in the key too.

</details>

<details>
<summary>Hint 2</summary>

Step 6 is `isFetching`, not `isPending`. `isPending` means "no data yet". `isFetching` means "a request is running right now", even when there's data on screen.

</details>

---

## Exercise 5 (Challenge): Instant status changes, custom hooks, and a test

Make the reading list feel instant, then prove it with a test. Combines this chapter with chapters 20 and 28.

1. In `src/api/bookQueries.ts`, write `booksQuery` with `queryOptions`, a `useBooks()` hook, and a `useUpdateBook()` hook that returns a mutation for changing a book.
2. Make `useUpdateBook` **optimistic**, the cache way: cancel `["books"]` queries, save a snapshot, change the book in the cache, roll back on error, and invalidate when settled.
3. Rebuild exercise 3's status `<select>` with your hooks. Throttle to **Slow 3G**: the status should change the moment you choose it, long before the request finishes.
4. **Force a failure:** stop `npm run api`, then change a status. It should change, then snap back. Show a message like `Couldn't save that change, so it was undone.`
5. You'll use this exact pattern in the [task board project](../37-project-task-board/notes.md) for moving tasks between columns. Write a comment explaining, in your own words, why step 2's "cancel" part is needed.
6. **A test.** Add `QueryClientProvider` to your `renderWithProviders`, with a fresh `QueryClient` and `retry: false`. With `vi.mock("../api/books.ts")`, write a test that the list shows the books that `getBooks` returns.
7. **Bonus test:** make `updateBook` reject, change a book's status with `user-event`, and check that the old status comes back.

<details>
<summary>Hint 1</summary>

The cache change in step 2 is a `map`: every book stays the same, except the one whose `id` matches, which gets `{ ...book, ...changes }`. That's [chapter 11](../11-updating-objects-and-arrays/notes.md)'s copying rule, applied to the cache.

</details>

<details>
<summary>Hint 2</summary>

In step 4, the refetch in `onSettled` fails too, because the server is still stopped. Once its retries run out, the *list* query is in an error state as well. If your component does `if (isError) return ...`, the whole list disappears. Try showing the list whenever `data` exists, and the error as a small message above it.

</details>

<details>
<summary>Hint 3</summary>

For step 7, `user.selectOptions(select, "finished")` from [chapter 28](../28-testing/notes.md) chooses an option. Give each select a label (like `Status of Dune`), so you can find it with `getByRole("combobox", { name: ... })`. A `<select>` counts as a "combobox" for `getByRole`. To wait for the old value to come back, `findByDisplayValue` works on a select: it matches the text of the chosen option.

</details>

<details>
<summary>Hint 4</summary>

If the bonus test waits a long time and fails, check that `retry: false` is really in your test `QueryClient`. Mutations don't retry by default, but the refetch after the rollback is a query, and queries do.

</details>

---

## Exercise 6 (Medium): You decide when it fetches

Refocus, reconnect, a timer, a button, and a lazy query. Part building, part experiments. Write what you see in comments as you go.

In `src/ch31/ex6/Ex6.tsx`:

1. Show the reading list with `useQuery(booksQuery)`. Add a **Refresh** button that calls `refetch()`. Disable it while a request is running.
2. Under the button, show `Last updated: 14:03:27`. `useQuery` also returns `dataUpdatedAt`: the moment the data last arrived, as a timestamp. Now you can *see* every refetch on the page.
3. **Refocus:** switch to another browser tab, wait a few seconds, and come back. Did the time change? Now put another window (VS Code, say) *next to* the browser, click into it, and click back. Did the time change this time? Write down why.
4. **Fresh or stale:** give the query `staleTime: 10 * 1000`. Switch tabs and come straight back. Then wait ten seconds and do it again. Then set `refetchOnWindowFocus: "always"` and try once more. Write down what happened each time. Put both settings back to their defaults.
5. **Reconnect:** go offline (the Wi-Fi icon in the Query devtools, or **Offline** in the Network tab). Press **Refresh**. What does your button say? What does the Query devtools panel say about `["books"]`? Add a message, `You're offline. This is your last saved copy.`, that shows whenever the query is paused. Now go back online and touch nothing. What happened to the time?
6. **Polling:** add a **Live updates** checkbox. While it's ticked, the list refetches every 3 seconds. Change a title in `db.json` by hand, save, and watch the page catch up by itself.
7. Still polling: clear the Network tab, switch to another browser tab for 20 seconds, and come back. Count the new `books` requests. Is it about seven, or about one? Why?
8. **Lazy:** below the list, build `SurpriseMeal` from the notes, showing the meal's name and thumbnail. Reload the page and check the Network tab: there must be **no** `random.php` request until you press the button. Press it three times. Then switch tabs and come back: the meal must **not** change. What does the Query devtools panel say about `["random-meal"]` before your first press?
9. In a comment, answer this: you used `refetch()` for the Refresh button, and `invalidateQueries` after the mutations in exercise 3. Why not the other way round?

<details>
<summary>Hint 1</summary>

`dataUpdatedAt` is a number of milliseconds, the same kind `Date.now()` gives you. `new Date(dataUpdatedAt).toLocaleTimeString()` turns it into a clock time.

</details>

<details>
<summary>Hint 2</summary>

For step 5: a paused query isn't *fetching*, so `isFetching` is `false`. That's why the button doesn't say "Refreshing...". There's a separate value for this state. Look at the two-status table in the "Reconnect" section of the notes.

</details>

<details>
<summary>Hint 3</summary>

For step 6: `refetchInterval` takes a number of milliseconds, or `false` for "off". So one piece of state for the checkbox can decide which of the two it gets.

</details>

<details>
<summary>Hint 4</summary>

For step 8: if the meal changes when you come back to the tab, the query isn't really disabled. And if a request runs on page load, check you didn't leave out `enabled: false`. A disabled query only ever runs when you call `refetch()`.

</details>

---

## Exercise 7 (Medium): Characters, page by page

A long list, twenty at a time. Uses the "Pagination" section of the notes.

In `src/ch31/ex7/Ex7.tsx`:

1. Show page 1 of the characters as cards: picture, name, species, and status. Under them, a **Previous** button, `Page 1 of 42`, and a **Next** button. Take the `42` from the API's answer. Don't type it in.
2. Build it **without** `placeholderData` first. Throttle the Network tab to a slow setting and click **Next** a few times. Write down what happens to the list and to the buttons while a page loads.
3. Now add `placeholderData: keepPreviousData`. Dim the old page while the new one loads. Disable **Next** while the old page is still showing, and on the last page. Disable **Previous** on page 1.
4. Click **Next** three times, then **Previous** three times. Which clicks made a request, and which didn't? How many `["characters", ...]` entries does the Query devtools panel show?
5. Add **First** and **Last** buttons. Jump to the last page and check that **Next** is disabled there.
6. Take the throttling off. In a comment, explain why the page number is in the query key. What would you see if you left it out?
7. **Bonus (the URL):** keep the page in the URL as `?page=3`, with `useSearchParams` from [chapter 24](../24-react-router/notes.md), so a refresh keeps your place. Then try `?page=banana` and `?page=999` by hand. Decide what each should show, and make it so.
8. **Bonus (prefetch):** whenever a page arrives, quietly fetch the one after it with `queryClient.prefetchQuery`. **Next** should now feel instant, even when throttled. Check the Network tab to see the request go out early.

<details>
<summary>Hint 1</summary>

The total is in every answer: `data.info.pages`. It only exists once `data` does, so the buttons that need it belong after your `isPending` and `isError` checks.

</details>

<details>
<summary>Hint 2</summary>

For step 3, one value tells you "this is still the old page": `isPlaceholderData`. Use it twice, once for the dimming and once for the **Next** button.

</details>

<details>
<summary>Hint 3</summary>

For step 7: `useSearchParams` only works under a router, so wrap this exercise in a `<BrowserRouter>` as you did in chapter 24. A search param is always a string, or `null` when it's missing. Turn it into a number, and fall back to `1` when the result isn't a whole number of 1 or more.

`?page=999` is a different problem: the API answers **404**, and your error message takes about seven seconds to show up. Remember why? The notes say `retry` can be a function, so you can skip retrying a 404.

</details>

<details>
<summary>Hint 4</summary>

For step 8: `prefetchQuery` takes the same `queryKey` and `queryFn` as `useQuery`. The key must match *exactly* what the next page's `useQuery` will ask for, or the prefetched data sits in the cache under a name nobody looks up. Do it in an effect, and skip it on the last page.

</details>

---

## Exercise 8 (Challenge): The endless character feed

One list that keeps growing, first with a button, then by scrolling. Combines this chapter's "Infinite queries" with effects ([17](../17-effects/notes.md)), refs ([19](../19-refs/notes.md)), `useDebounce` ([20](../20-custom-hooks/notes.md)), and `IntersectionObserver` ([JavaScript chapter 48](../../JavaScript/48-performance/notes.md)).

In `src/ch31/ex8/Ex8.tsx`:

1. Show the characters with `useInfiniteQuery` and a **Load more** button. Above the list, show `Showing 40 of 826`. Both numbers come from the data.
2. The button says `Loading more...` while the next page is on its way. When there's nothing left, replace it with `That's everyone!`.
3. Load three pages. In the Query devtools panel, how many queries are there? Look inside the data for `pages` and `pageParams`. Now switch to another browser tab and back. How many requests ran, and in what order? Why?
4. **Search by name.** The API takes a `name` too: `/character?page=1&name=rick`. Add a function `getCharactersByName(name, page, signal)` to `characters.ts`, and a debounced search box (400ms) above the list. Try `rick` (6 pages) and `jerry` (2 pages). After a new search, the list must start again from page 1. Did you have to write any code for that? Why not?
5. **The 404 surprise.** Search for `zzzz`. This API answers **404** when no character matches. Watch what your page does, and how long it takes. Then fix it, so an empty search says `No characters found` straight away. A real failure, like no internet, must still show your error message.
6. **Endless scrolling.** Replace the button with an empty marker `<div>` at the end of the list. When the marker scrolls into view, fetch the next page. Use an `IntersectionObserver` inside an effect, and clean it up.
7. Check your work with the Network tab open. Scroll quickly to the bottom several times: every page should be requested **once**, in order. Search `jerry` and scroll to the end: `That's everyone!` appears, and the requests stop.
8. In a comment, give one reason a team might keep the **Load more** button and skip endless scrolling.

<details>
<summary>Hint 1</summary>

`data.pages` is an array of pages. `flatMap` turns it into one list of characters, and that list's `length` is your first number. Every page carries the total in `info.count`, so `data.pages[0]` has your second number.

</details>

<details>
<summary>Hint 2</summary>

For step 4: put the name in the key, something like `["characters", "feed", { name }]`. A different key is a different query, with its own pages, starting from `initialPageParam` again. That's why there's nothing to reset.

</details>

<details>
<summary>Hint 3</summary>

For step 5: by default, a failed query is retried three times before you see the error, and a 404 will never succeed. The tidiest fix is inside your API function, so components never see a status code. Catch the error there. If it's an Axios error whose status is 404, return an empty page: no results, and `next: null`. Throw anything else again.

</details>

<details>
<summary>Hint 4</summary>

For step 6: make a ref and attach it to the marker. In an effect, create the observer, tell it to `observe` the marker, and return a cleanup that calls `disconnect()`. The observer's callback gets a list of entries, and the first one's `isIntersecting` is `true` when the marker is in view.

Only call `fetchNextPage()` when there *is* a next page and one isn't already loading. Your effect reads three things from the query, so all three go in its dependency array.

</details>

<details>
<summary>Hint 5</summary>

If the same page is requested twice in step 7, your effect is probably calling `fetchNextPage()` while a next-page request is already running. Check `isFetchingNextPage` first.

</details>
