# Exercise 3 — Layout: Flexbox & Grid (50 points · ~70 min)

Reproduce each drawing in `style.css`. Magenta marks (sizes, guides, labels) are annotations, not part of the page.

## Rules

| | |
|---|---|
| R1 | Write only in `style.css` — do not change `index.html` or `base.css`. |
| R2 | Forbidden: `float`, `position`, `display: inline-block` / `table`, `!important`, `order`, `grid-template-areas`. |
| R3 | No `width`, `height`, `margin` or `padding`: the sizes are already in `base.css` (one exception in Part A). |

Breaking a rule or a part's constraint = 0 for that part of the work, even if it looks right.
✍️ = write your answer in the matching `ANSWER` comment in `style.css` (1–3 sentences: explain *why*).

---

## Part A — Navbar · 7 pts

![Part A](images/ex3-a.png)

**Constraints:** Flexbox · Login is placed with an auto margin (the only margin allowed).

✍️ **A3** (2 pts) — A classmate used `justify-content: space-between` on `.navbar` instead. What goes wrong?

## Part B — Hero · 7 pts

![Part B](images/ex3-b.png)

**Constraints:** Flexbox · centering rules on `.hero` only · the badge is moved by a rule on `.badge` only, without margin.

## Part C — Proportions · 7 pts

![Part C](images/ex3-c.png)

**Constraints:** Flexbox · the ratio must be exact.

✍️ **C2** (2 pts) — Why does `flex-grow: 1 / 2 / 1` alone not make B exactly twice as wide as A?

## Part D — Page layout · 10 pts

![Part D](images/ex3-d.png)

**Constraints:** Grid · place the items with grid line numbers.

## Part E — Gallery: debug · 9 pts

![Part E](images/ex3-e.png)

The gallery code in `style.css` was written by a classmate and has **4 bugs**. Fix it and complete it.

**Constraints:** Grid · keep the selectors `.gallery` and `.g1` · `.g1`: columns with `span`, rows with line numbers.

✍️ **E3** (2 pts) — List the 4 bugs: what was wrong → your fix.

## Part F — Cards · 10 pts

![Part F](images/ex3-f.png)

**Constraints:** Flexbox **or** Grid, your choice (not both) · rules on `.cards` only.

✍️ **F3** (4 pts) — Why is your tool the right one here? What would happen with the other one?
