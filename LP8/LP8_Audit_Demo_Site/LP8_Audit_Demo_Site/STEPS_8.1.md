# DT 8.1 Web Trends and Performance: demo steps

Pages: `demos/8.1-cls-bad.html`, `8.1-cls-good.html`, `8.1-image-lab.html`; `before/index.html` for the lazy-loading trap.

## 1. Core Web Vitals (slide 3): see LCP and CLS for real
1. Serve `before/` (or put it on GitHub Pages). Open `before/index.html` in Chrome.
2. DevTools, Lighthouse, Performance, Generate report. Read out **LCP** and **CLS** (about 20 s and 0.17 in my run).
3. Open `after/index.html` and run it again (LCP about 0.9 s, CLS 0).
4. Say the thresholds: LCP under 2.5 s, CLS under 0.1, INP under 200 ms. (INP can't be measured by a page load test. It needs interaction.)

## 2. CLS demo (slides 3 and 7)
1. Open `demos/8.1-cls-bad.html`. The "image" arrives 1.5 seconds after the page. Watch the text jump. The live readout shows the layout shift score.
2. View source: the `<img>` has **no** width or height.
3. Open `8.1-cls-good.html`. Same delay. The space is already reserved, no jump, score 0.000.
4. The only difference: `width="800" height="320"`.
- The bad score depends on window size. At about 1280 x 720 it is around 0.1. A shorter window gives a smaller number. Use the visible jump as the main evidence.
- For the real thing on a real page: DevTools, Network, throttling set to **Slow 3G**, reload `before/products.html`. The layout jumps as images arrive (Lighthouse CLS 0.33 for that page).

## 3. Image optimization (slide 4)
1. Open `demos/image-lab/photo-original.jpg`. About 3.9 MB, 4000 x 3000. A stand-in for a phone photo.
2. Go to squoosh.app and drag the file in. Choose WebP at about 80%, resize to 800 wide. Compare. (The pre-made results are `photo-800.webp` at 3.5 KB and `photo-400.webp` at 1.6 KB. This synthetic image compresses far better than a real photo would. A real photo typically drops 60 to 80%.)
3. Open `demos/8.1-image-lab.html`. DevTools, Network tab: compare the two requests.
4. Show the `srcset` and `sizes` attributes on the second image. Resize the window with Network open to see which file loads.

## 4. The lazy-loading trap (slide 9, "Which Images Get loading="lazy"")
Pages: `demos/8.1-lazy-bad.html` and `demos/8.1-lazy-good.html`. Serve the `demos/` folder (`python -m http.server`) and open them over `http://localhost`, not `file://`.
The two pages are identical except for the hero image tag. Each shows a live readout (bottom right) with when the hero was requested, the LCP time, and how many images have been requested.

1. Open `8.1-lazy-good.html`. DevTools, Network tab, set throttling to **Slow 3G**, tick **Disable cache**, then reload.
2. Point at the readout: the hero is requested almost at once, LCP is the hero, and only **1 of 7** images is requested. The six cards are far below the fold, so they wait.
3. View source. Hero: `fetchpriority="high"`, no `loading` attribute, `width` and `height` set. Cards: `loading="lazy"`.
4. Scroll down to the "Upcoming group rides" cards. Watch the readout count climb to 7 and the Network tab fill in as each card nears the screen. That is lazy loading working as intended.
5. Open `8.1-lazy-bad.html` and reload with the same Slow 3G setting. The only change is `loading="lazy"` on the hero. In my test (1280 x 720, Slow 3G style throttle) the hero request started at about 1.0 s instead of 0.45 s, and LCP was about 2.0 s instead of 1.6 s.
6. Say the rule: **above the fold, never lazy. Below the fold, lazy.** The trap is putting `loading="lazy"` on everything.
7. Optional: run Lighthouse on the bad page and show the finding that the LCP image was lazy loaded.

Notes for the video:
- Numbers change from run to run. Use the order (good is faster than bad), not the exact milliseconds.
- With no throttling on a fast connection, Chrome starts some of the nearest cards early, so the count is not 1 of 7 at load. Use the Slow 3G setting.
- The card images are small on purpose (about 15 KB each). The point is when they load, not how big they are.
- Where it matters most: the same trap is on `before/index.html` (hero has `loading="lazy"`). `after/index.html` is the fix.

## 5. Modern CSS (slide 5)
Nesting, container queries and `:has()` are on the slide only. Nothing in the demo site uses them, so type the examples live in DevTools or a scratch file. I did not build or test a demo for these.
