# Avalonia worker compositor prototype

A published build of the Avalonia ControlCatalog that renders on a worker thread while the app runs on single-threaded .NET in the browser.

- Worker compositor: https://kekekeks.github.io/remcomp/?UseWorkerCompositor=true
- Regular compositor on the UI thread, for comparison: https://kekekeks.github.io/remcomp/

The comparison page is **Media & Graphics → Render Thread Benchmark**. It has sliders for UI thread load and render load, and shows the UI thread frame rate and timer delay. The overlay in the top corners shows the compositor frame rate and frame times.

How it works: the app runs on single-threaded Mono. The compositor is compiled with NativeAOT-LLVM and runs on a pthread in the same wasm module, with shared memory. It draws with WebGL into a transferred OffscreenCanvas.

Notes:

- Tested in Chromium only.
- The page needs cross-origin isolation for SharedArrayBuffer. GitHub Pages cannot send the COOP/COEP headers, so `coi-serviceworker.js` ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker) 0.1.7, MIT) adds them. The first visit reloads the page once.
- This is a prototype build, not a release.
