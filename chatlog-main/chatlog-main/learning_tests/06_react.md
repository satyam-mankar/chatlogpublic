# 06 — React (+ basic JS) 🟡 Working

**Time:** ~60–75 min · **Docs allowed** (React docs; no AI)
**Gates:** the sidebar tree + page renderer
**Answer key:** `answers/06_react.md` (open only after the Gate)

---

## Section A — Recall / understand

1. JS: given an array of tree entries, write a `filter`+`map` that keeps `.md`
   blobs and returns their paths. Write it once with arrow functions.
2. Write a functional React component that takes a `title` prop and renders it.
3. `useState`: write a counter component. What triggers a re-render?
4. `useEffect`: write a component that fetches `/api/tree` on mount. Explain the
   dependency array — what does `[]` mean, and what happens without it?
5. Why does a list need a `key`? What's wrong with using the array index as key?
6. Write an `onClick` handler that calls a prop function with an argument.

## Section B — Applied (project task, docs allowed)

1. **Sidebar component:** receives a nested tree, renders folders (recursively)
   and files, and calls `onSelect(path)` when a file is clicked.
2. **Page component:** fetches `/api/file?path=...`, renders the markdown, and
   shows loading + error/404 states.
3. Show how a file click in the sidebar updates the page's `selectedPath` state.

## Section C — Debug / predict (docs allowed)

1. A list renders with no `key` — what does React warn about, and what can break?
2. `useEffect(() => { fetch(...).then(setData) })` with **no** dependency array —
   what happens? And with `[data]` where `data` is set inside — explain the loop.
3. You do `arr.push(item); setArr(arr)` — why doesn't it re-render? What's the fix?
4. `fetch` returns a Promise — you read `res.data` without `await`/`.json()` —
   what do you get?
5. A hook is called inside an `if` — why is that a bug (rules of hooks)?

## Section D — The Gate (docs open, 45 min)

Build a Vite React app with two components:

- a **sidebar** that renders a nested tree from mock JSON and calls a callback
  when a file is clicked,
- a **page** that fetches a file from `/api/file` and renders it as markdown,
  with loading and 404 handling.

**Pass:** components render, props/state/effect are correct, keys are used, and
you can explain re-rendering, the dependency array, and state updates.

**If you fail:** re-read `learning.md` row 6, work the escalation ladder, retake.
