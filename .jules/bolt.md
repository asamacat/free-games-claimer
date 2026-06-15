## 2024-05-18 - Optimizing Playwright scraping loops
**Learning:** Sequential `.count()` followed by `.innerText()` in Playwright loops is a performance anti-pattern. Because Playwright has a client/server architecture, each `locator.count()` and `locator.innerText()` call adds round-trip IPC overhead. In large loops (e.g., hundreds of games on a single page like `steam-games.js`), this causes significant slowdowns.
**Action:** When scraping elements from a long list, batch Playwright requests concurrently using `Promise.all` alongside `.allInnerTexts()`. This extracts all matching text in a single round-trip, significantly reducing overhead.

## 2024-05-19 - Optimizing sequential element attribute extraction in Playwright
**Learning:** Even when `allInnerTexts()` isn't applicable because you need a mix of attributes, classes, and inner text from different sub-elements (like in `unrealengine.js` and `prime-gaming.js`), using sequential `await` for each locator action inside a `.map()` or loop still incurs significant IPC overhead.
**Action:** To minimize Playwright IPC overhead when processing lists of elements, use `Promise.all` with `.map()` to batch sequential locator actions (like `.innerText()` and `.getAttribute()`) concurrently instead of awaiting them one by one inside a loop.

## 2026-03-25 - Non-blocking configuration I/O
**Learning:** Performing synchronous file operations (`fs.writeFileSync`, `fs.readFileSync`) within an `async` function blocks the Node.js event loop, preventing it from handling other concurrent tasks even if the operation itself is relatively fast.
**Action:** Always prefer `fs.promises` (or `fs/promises`) for I/O operations inside `async` functions to ensure the event loop remains unblocked and the application stays responsive.
## 2026-06-15 - Playwright native batch methods over Promise.all
**Learning:** While `Promise.all()` with `.map()` executes actions concurrently across multiple Playwright element locators (e.g., retrieving `href` from an array of elements), it still triggers multiple client-server IPC boundary crossings (one for each element). This incurs significant overhead when scraping lists.
**Action:** Always favor Playwright's native batch methods like `evaluateAll()` or `allInnerTexts()` over `Promise.all` with `elementHandles().map()` or `locator.all().map()`. These batch methods execute inside the browser context and return all results in a single IPC call, changing latency from O(N) to O(1).
