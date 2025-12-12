# Web Performance Basics (Day 1 Notes)
*A Senior Frontend Engineer View*

---

# 1. Performance as a Budget

Web performance is not a single optimization — it is the result of managing
**finite resources** across competing subsystems like JavaScript, layout,
paint, and network. A “performance budget” defines the limits your application
must respect to maintain smooth, predictable UX.

---

## Why performance is a systems concept

- Performance emerges from the combined cost of **network → JS → style → layout → paint → composite**.
- All of these components must fit within a strict **16.67ms** frame window for 60 FPS.
- A budget forces engineering teams to make **trade-offs** instead of endlessly adding cost.
- Google’s **RAIL** model defines UX-centered budgets:
  - **Response:** <100 ms  
  - **Animation:** <16.67 ms per frame  
  - **Idle:** Background work only during idle periods  
  - **Load:** Fast initial interactivity (ideally <1 second)
- Senior engineers treat performance as a **resource allocation problem**, not a checklist of tricks.

---

## How CPU, JS, network, layout, and paint compete

- JavaScript execution, style recalculation, layout, and paint all run on the **main thread**.
- If JavaScript monopolizes the main thread (heavy loops, parsing, rendering), layout and paint cannot execute → **jank**.
- If layout is repeatedly triggered (layout thrash), JS must wait → slower interactions.
- Network timing affects JS execution → delayed hydration → delayed rendering.
- The objective is not to “optimize React,” but to **reduce the total amount of work** across the entire pipeline.

---

## Why low-end devices matter more

- Low-end devices reveal systemic inefficiencies hidden on high-end hardware.
- Constraints:
  - 4–10× slower CPU  
  - Weak GPUs → slower compositing  
  - Smaller memory budgets  
  - Aggressive thermal throttling  
- Real performance budgets must target the **slowest acceptable devices**, not the developer’s machine.
- A site that feels instant on a MacBook Pro may feel unusable on a $100 Android device.

---

---

# 2. How the Browser Builds a Page

Frameworks like React or Vue do not perform layout or paint; the **browser** does.
Understanding this pipeline is essential for meaningful performance work.

---

## DOM Construction

- Browser downloads and tokenizes HTML.
- Creates a hierarchical **DOM Tree**.
- `<script>` with no `defer/async` blocks DOM construction.

---

## CSSOM Construction

- CSS files are downloaded, parsed, and converted into the **CSS Object Model**.
- CSSOM creation blocks rendering.
- Expensive selectors and large style sheets increase processing cost.

---

## Render Tree Assembly

The render tree merges DOM + CSSOM to decide what is **visible** and how it should be **styled**.

```
DOM Tree        CSSOM Tree
   |               |
   +-------+-------+
           |
       Render Tree
           |
   Layout → Paint → Composite
```

- Nodes with `display: none` do *not* appear in the render tree.
- This is the input for layout and paint operations.

---

## First Render vs Reflow

**First Render:**  
The initial layout + paint of visible content.

**Reflow (Layout):**  
Recalculation of geometry when layout-affecting properties change:
- size  
- position  
- fonts  
- inserted/removed elements  
- content changes  

Reflow is often **more expensive** than the first render because it may recalc
large portions of the document tree.

---

---

# 3. Layout & Reflow — The Real Bottleneck

Layout (reflow) is one of the most expensive rendering steps because the browser
must compute *exact positions and sizes* for potentially large sections of the page.

---

## What triggers layout

- DOM insertions or deletions
- Changing width, height, padding, margins, fonts
- Animating layout properties (instead of using `transform`)
- Measuring layout (e.g., `offsetHeight`) after modifying DOM
- Complex nested layouts

---

## Why layout is expensive

- Layout requires a **tree walk**: parent → children → descendants.
- A change in one area can cascade through large portions of the document.
- More DOM nodes = more layout work.
- Frequent layout inside loops or scroll events causes **heavy jank**.

---

## Forced synchronous layout (the “silent killer”)

Occurs when code:
1. **Writes** to the DOM  
2. Immediately **reads** layout values  

Example:

```js
element.style.width = "500px";
console.log(element.offsetWidth); // Forces a layout flush
```

This blocks JS execution until the browser recalculates layout.

---

## Real example from Steve Kinney’s lesson

Inside a loop:

```js
for (let i = 0; i < nodes.length; i++) {
  nodes[i].style.width = "200px";         // write
  console.log(nodes[i].offsetWidth);      // read → forces layout EACH iteration
}
```

This triggers **N forced synchronous reflows**, causing catastrophic slowdown.

---

## Why virtualization reduces layout cost

Virtualization reduces:
- The number of DOM nodes needing layout  
- The total surface area of geometry calculations  
- The chance of layout thrash  
- Scroll-related reflows and repaints  

Instead of laying out 10,000 items, the browser lays out ~20 at any given moment.

---

# Senior-Level Summary

Performance = **minimizing total work** across the rendering pipeline.

A Senior Frontend Engineer must:
- Understand JS → DOM → CSSOM → Layout → Paint as a single chain.
- Reduce workload in each stage.
- Avoid forced synchronous layout.
- Design for low-end device constraints.
- Use patterns like virtualization to reduce layout and paint pressure.
- Treat performance as a **system-design problem**, not a code optimization exercise.

