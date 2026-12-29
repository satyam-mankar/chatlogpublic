# 06 — React — Answer Key

## Section A

1.

```js
const mdPaths = entries
  .filter(e => e.type === "blob" && e.path.endsWith(".md"))
  .map(e => e.path);
```

2.

```jsx
function Title({ title }) {
  return <h1>{title}</h1>;
}
```

3.

```jsx
function Counter() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{n}</button>;
}
```
A re-render happens when state (or a parent re-render) changes — `setN` schedules
it.

4.

```jsx
function Tree() {
  const [tree, setTree] = useState([]);
  useEffect(() => {
    fetch("/api/tree").then(r => r.json()).then(setTree);
  }, []);
  return <pre>{JSON.stringify(tree)}</pre>;
}
```
`[]` = run once on mount. Without it the effect runs after every render (→
infinite loop if it sets state).

5. `key` lets React match list items across renders. Using the array index breaks
   when the list reorders/inserts — React reuses the wrong DOM/state. Use a stable
   id (e.g. `path`).

6. `<button onClick={() => onSelect(node.path)}>`

## Section B

1.

```jsx
function Sidebar({ nodes, onSelect }) {
  return (
    <ul>
      {nodes.map(n =>
        n.type === "tree"
          ? <li key={n.path}>{n.name}<Sidebar nodes={n.children} onSelect={onSelect} /></li>
          : <li key={n.path}><button onClick={() => onSelect(n.path)}>{n.name}</button></li>
      )}
    </ul>
  );
}
```

2.

```jsx
function Page({ path }) {
  const [content, setContent] = useState(null);
  const [error, setError] = useState(null);
  useEffect(() => {
    setContent(null); setError(null);
    fetch(`/api/file?path=${encodeURIComponent(path)}`)
      .then(r => { if (!r.ok) throw new Error(r.status); return r.json(); })
      .then(d => setContent(d.content))
      .catch(e => setError(e.message));
  }, [path]);
  if (error) return <p>Error {error}</p>;
  if (content === null) return <p>Loading…</p>;
  return <ReactMarkdown>{content}</ReactMarkdown>;
}
```

3. Parent holds `const [selected, setSelected] = useState(null)`; passes
   `onSelect={setSelected}` to Sidebar and `path={selected}` to Page.

## Section C

1. Warning: "Each child in a list should have a unique key". Without it React
   can't diff the list correctly on reorder → wrong items / lost state.
2. No dep array → effect runs after every render → `setData` → render → effect →
   loop. With `[data]` where the effect sets `data`, same loop. Depend only on
   things the effect does **not** set, or guard.
3. `arr.push` mutates in place; `setArr(arr)` passes the same reference, so React
   sees no change. Fix: `setArr([...arr, item])`.
4. `res.data` is `undefined` — `fetch` gives a `Response`; you must `await
   res.json()`.
5. Hooks must run in the same order every render. A conditional hook changes the
   call order → React mis-associates state. Call hooks unconditionally at the top.

## Rubric

| Section | Points |
|---|---|
| A (6 items) | 30 |
| B (3 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 70% on A+B (≥ 42/60). Docs allowed.
