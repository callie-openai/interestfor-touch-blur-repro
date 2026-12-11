# A pending interest hint survives a touch blur

```sh
npm install --ignore-scripts --no-package-lock
```

Open `index.html` in Firefox or WebKit, keep the page focused and the pointer away from the button, and wait one second. No server or touch hardware is required. The page loads the published `interestfor@1.0.14` script. Chromium with native interest invokers serves as a comparison.

| Run | Expected | Firefox 155 and WebKit 26.6 |
| --- | --- | --- |
| Move focus during touch (default) | Focus on Second, hint closed | **Hint opens for First** |
| Move focus without touch | Focus on Second, hint closed | Pass |
| Keep focus on First | Focus on First, hint open | Pass |

The page focuses First to start its 100 ms delay. It dispatches a bubbling `touchstart` on Second, focuses Second and dispatches `touchend` before the delay expires. The touch events are synthetic. The focus changes and popover are real. Use the links on the page to run the two controls.
