# playwright-iframe-recorder

A workaround for Playwright's known iframe recording limitations ([#20642](https://github.com/microsoft/playwright/issues/20642), [#12988](https://github.com/microsoft/playwright/issues/12988), [#34828](https://github.com/microsoft/playwright/issues/34828), [#34829](https://github.com/microsoft/playwright/issues/34829)).

Playwright's built-in `codegen` recorder **cannot record interactions inside iframes**. This is a known limitation that affects enterprise applications using embedded iframes (Sigma Computing, Power Platform, Salesforce embeds, etc.).

This repo documents a working approach to record and replay browser interactions inside iframes using Playwright, including:

- Right-click context menus inside iframes
- Hover-triggered submenus (e.g., Export > CSV)
- Multi-tab navigation with iframe content
- Cross-origin iframe targeting during replay

## The Problem

When using `npx playwright codegen`, interactions inside iframes are not recorded. The recorder overlay only attaches to the top-level page. This is documented in multiple Playwright issues:

- [#20642](https://github.com/microsoft/playwright/issues/20642) - Codegen not recording steps with iframe web app
- [#12988](https://github.com/microsoft/playwright/issues/12988) - Codegen via iframes does not work all the time
- [#34828](https://github.com/microsoft/playwright/issues/34828) - Feature request: iframe interaction in recorder
- [#34829](https://github.com/microsoft/playwright/issues/34829) - Codegen doesn't record in Power Platform iframes

## The Workaround

Instead of using Playwright's built-in recorder, inject a custom recording overlay via `page.evaluate()` which works inside iframes. The key techniques:

### 1. Inject recorder into all frames via polling

Playwright's `addInitScript` runs before the DOM is ready, so the overlay can't render. Instead, poll all pages and frames and inject via `page.evaluate()`:

```typescript
// Poll every 2 seconds, inject into all pages and all frames
while (recording) {
  for (const page of context.pages()) {
    await injectOverlay(page, recorderScript);
    for (const frame of page.frames()) {
      if (frame === page.mainFrame()) continue;
      const hasPanel = await frame.evaluate(
        () => !!document.getElementById('__recorder_panel')
      ).catch(() => false);
      if (!hasPanel) {
        await frame.evaluate(recorderScript).catch(() => {});
      }
    }
  }
  await new Promise(r => setTimeout(r, 2000));
}
```

`page.evaluate()` runs via the DevTools protocol, which **bypasses Content Security Policy** and works in cross-origin iframes that Playwright has access to.

### 2. Track which frame each action belongs to

Each recorded step needs context about which page/tab and frame it was captured in:

```javascript
// Inside the injected overlay (runs in browser context)
function getIframeContext() {
  if (window === window.top) return null;
  return {
    url: window.location.href,
    isSigma: window.location.href.includes('sigmacomputing'),
  };
}

function addStep(step) {
  step.context = {
    pageUrl: window.location.href,
    pageTitle: document.title,
    isIframe: window !== window.top,
  };
  window.__recorderSteps.push(step);
}
```

On the Node.js side, enrich with frame paths during step collection:

```typescript
// Node.js side — collecting steps from all frames
for (const frame of page.frames()) {
  if (frame === page.mainFrame()) continue;
  const steps = await frame.evaluate(() => window.__recorderSteps || []);
  const framePath = await getFramePath(frame); // e.g., ["iframe#sigma"]
  for (const step of steps) {
    step.context = {
      ...step.context,
      pageAlias: tracker.getPageAlias(page),
      framePath,
      isIframe: true,
    };
  }
}
```

### 3. Menu tracking with MutationObserver

Right-click context menus and hover-triggered submenus are common in embedded applications. The recorder needs to capture the hover that opens the submenu, not random page hovers.

**Key insight**: Only track hovers inside floating menus detected by MutationObserver:

```javascript
// Track floating elements (menus, dropdowns) as they appear
const activeMenus = new Set();
const observer = new MutationObserver((mutations) => {
  for (const m of mutations) {
    for (const node of m.addedNodes) {
      if (node.nodeType !== 1) continue;
      const style = window.getComputedStyle(node);
      if ((style.position === 'absolute' || style.position === 'fixed')
          && node.offsetWidth > 20 && node.offsetHeight > 20) {
        activeMenus.add(node);
      }
    }
    for (const node of m.removedNodes) {
      activeMenus.delete(node);
    }
  }
});
observer.observe(document.body, { childList: true, subtree: true });

// Only capture hovers INSIDE active menus
document.addEventListener('mouseover', (e) => {
  const el = e.target;
  let inMenu = false;
  for (const menu of activeMenus) {
    if (menu.contains(el)) { inMenu = true; break; }
  }
  if (!inMenu) return; // Skip — not in a menu
  
  const text = el.innerText?.trim();
  if (!text || text.length > 50) return;
  hoveredMenuItems.push({ el, text, timestamp: Date.now() });
}, true);
```

When a click happens inside a menu, the recorder inserts hover steps for menu items the user hovered to reach the clicked element:

```javascript
document.addEventListener('click', (e) => {
  const el = e.target;
  let inMenu = false;
  for (const menu of activeMenus) {
    if (menu.contains(el)) { inMenu = true; break; }
  }
  
  if (inMenu && hoveredMenuItems.length > 0) {
    // Insert hover steps for items that opened submenus
    for (const hovered of hoveredMenuItems) {
      if (hovered.text !== el.innerText) {
        addStep({
          action: 'hover',
          selectors: { text: hovered.text },
          description: 'Hover "' + hovered.text + '"',
        });
      }
    }
    hoveredMenuItems = [];
  }
  
  addStep({ action: 'click', selectors: genSelectors(el) });
}, true);
```

### 4. Replay with frame path resolution

During replay, use the recorded `framePath` to navigate into the correct iframe before executing the action:

```typescript
async function resolveFramePath(page: Page, framePath: string[]): Promise<Frame | null> {
  let currentFrame: Frame = page.mainFrame();
  for (const selector of framePath) {
    const handle = await currentFrame.$(selector);
    if (handle) {
      const child = await handle.contentFrame();
      if (child) currentFrame = child;
    }
  }
  return currentFrame === page.mainFrame() ? null : currentFrame;
}

// During replay
const frame = step.context?.framePath
  ? await resolveFramePath(page, step.context.framePath)
  : null;

const target = frame || page;
await target.locator(selector).click();
```

### 5. Use Locators, not ElementHandles

`waitForSelector()` returns an `ElementHandle` that goes stale when React re-renders or the iframe reloads. Use `locator()` instead — it re-queries on each action:

```typescript
// Bad — goes stale
const element = await frame.waitForSelector('[data-testid="export"]');
await element.click(); // May throw "element detached"

// Good — never stale
const locator = frame.locator('[data-testid="export"]');
await locator.click(); // Re-queries every time
```

### 6. Skip JWT-bound iframe URLs

Embedded applications often load iframes with one-time JWT tokens. Don't record these as navigation steps — they can't be replayed:

```javascript
// In the recorder overlay
setInterval(() => {
  const cur = window.location.href;
  if (cur !== lastUrl) {
    lastUrl = cur;
    // Skip iframe URLs with JWTs
    if (window !== window.top) return;
    if (cur.includes('jwt=') || cur.includes('sigmacomputing.com')) return;
    addStep({ action: 'navigate', url: cur });
  }
}, 1000);
```

## Multi-selector capture

Generate multiple selector types per element and pick the best during replay based on element type:

```javascript
function genSelectors(el) {
  return {
    testId: el.getAttribute('data-testid') ? `[data-testid="${el.getAttribute('data-testid')}"]` : null,
    id: el.id ? `#${el.id}` : null,
    accessibility: el.getAttribute('aria-label') ? `[aria-label="${el.getAttribute('aria-label')}"]` : null,
    text: el.innerText?.trim().length < 50 ? el.innerText.trim() : null,
    css: generateUniqueCSSPath(el),
  };
}
```

Priority during replay varies by element type:
- **Inputs**: testId > id > form attributes > accessibility > css
- **Links**: testId > id > href > accessibility > css
- **Text elements**: testId > id > accessibility > text > css
- **Menu items**: text (most stable across sessions)

## Tested with

- Playwright 1.59+
- Chromium (via `channel: 'chrome'`)
- Enterprise applications with:
  - Sigma Computing embedded workbooks (cross-origin iframes)
  - Multi-tab navigation (window.open popups)
  - Frameset-based legacy pages
  - Context menus with submenus (right-click > hover > click)
  - Async file downloads (CSV exports that take minutes)

## Limitations

- The injected overlay can only access iframes that Playwright has access to (same security context). Truly cross-origin iframes with no Playwright bridge are not reachable.
- The MutationObserver approach for menu tracking may not work with shadow DOM menus.
- ElementHandles are still used in some paths (auth flow, iframe handler). Full Locator migration recommended.

## License

MIT

## Related Issues

- [microsoft/playwright#20642](https://github.com/microsoft/playwright/issues/20642)
- [microsoft/playwright#12988](https://github.com/microsoft/playwright/issues/12988)
- [microsoft/playwright#34828](https://github.com/microsoft/playwright/issues/34828)
- [microsoft/playwright#34829](https://github.com/microsoft/playwright/issues/34829)
