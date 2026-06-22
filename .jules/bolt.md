## 2024-05-18 - Optimizing Playwright scraping loops
**Learning:** Sequential `.count()` followed by `.innerText()` in Playwright loops is a performance anti-pattern. Because Playwright has a client/server architecture, each `locator.count()` and `locator.innerText()` call adds round-trip IPC overhead. In large loops (e.g., hundreds of games on a single page like `steam-games.js`), this causes significant slowdowns.
**Action:** When scraping elements from a long list, batch Playwright requests concurrently using `Promise.all` alongside `.allInnerTexts()`. This extracts all matching text in a single round-trip, significantly reducing overhead.

## 2024-05-19 - Optimizing sequential element attribute extraction in Playwright
**Learning:** Even when `allInnerTexts()` isn't applicable because you need a mix of attributes, classes, and inner text from different sub-elements (like in `unrealengine.js` and `prime-gaming.js`), using sequential `await` for each locator action inside a `.map()` or loop still incurs significant IPC overhead.
**Action:** To minimize Playwright IPC overhead when processing lists of elements, use `Promise.all` with `.map()` to batch sequential locator actions (like `.innerText()` and `.getAttribute()`) concurrently instead of awaiting them one by one inside a loop.

## 2026-03-25 - Non-blocking configuration I/O
**Learning:** Performing synchronous file operations (`fs.writeFileSync`, `fs.readFileSync`) within an `async` function blocks the Node.js event loop, preventing it from handling other concurrent tasks even if the operation itself is relatively fast.
**Action:** Always prefer `fs.promises` (or `fs/promises`) for I/O operations inside `async` functions to ensure the event loop remains unblocked and the application stays responsive.

## 2024-05-20 - Optimizing bulk attribute extraction in Playwright
**Learning:** Using `Promise.all` with `.elementHandles()` mapping or `locator().all()` mapping to extract single properties (like `href` or `innerText`) from a list of elements still incurs O(N) IPC overhead, because each element requires a separate command to be sent to the browser.
**Action:** Replace `await Promise.all((await locator.elementHandles()).map(el => el.getAttribute('href')))` with `await locator.evaluateAll(elements => elements.map(el => el.getAttribute('href')))`. Replace `await Promise.all((await locator.all()).map(el => el.innerText()))` with `await locator.allInnerTexts()`. These native batch methods execute directly in the browser context, reducing IPC calls to O(1).
