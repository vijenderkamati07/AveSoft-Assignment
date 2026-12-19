# Personal Profile Portfolio Test Cases

Use these manual tests to check the behavior of [`index.html`](index.html) against the [assignment requirements](REQUIRMENTS.md). Record **Pass**, **Fail**, or **Blocked** for each case. For failures, note the browser, viewport, and observed result.

## Test setup

- Double-click `index.html` to open it from the project folder. Start with JavaScript enabled and the browser zoom at 100%.
- Use the browser’s responsive design tools to set specific viewport widths. Use its appearance settings or DevTools to emulate light, dark, and reduced-motion preferences.
- Use a configured default email app or browser mail handler for TC-11 and a signed-in Gmail session for TC-14.

## Profile, layout, and navigation

| ID | Check | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-01 | Open locally and offline | Open `index.html` directly. Set the browser to offline mode and reload. | The portfolio, portrait, styles, and interactive controls load from the local file. | |
| TC-02 | Profile content | Review the profile heading, biography, portrait, and caption. | The page shows Vijender Kamati, Full Stack Developer, a short bio, and an AI-generated portrait based on Vijender’s photo. The caption shows **Available to work immediately** and **Yamunanagar, India**. | |
| TC-03 | Technical skills | Select **Skills** in the header and count the cards. | Exactly three cards appear with descriptions for Node.js, RESTful APIs, and React.js. | |
| TC-04 | Desktop and tablet layout | Check the page at 1440 px and 768 px in both themes. | The profile text and portrait sit side by side. The three skill cards fit in one row. Text remains readable, with no horizontal scrolling. | |
| TC-05 | Phone layout | Check the page at 390 px and 320 px in both themes. Scroll through the full page. | The profile and skill cards stack vertically. The navigation, portrait, and buttons fit and remain usable without horizontal scrolling. | |
| TC-06 | Section navigation | Select **Profile**, **Skills**, and **Contact** from the header. Also try **Explore my skills**, **Back to top**, and the brand link. | Each link moves to its corresponding section. Both top links return to the header. | |

## Themes and accessibility

| ID | Check | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-07 | First-visit theme | Open the file in a browser profile without a saved preference for this page. Emulate a dark system preference and reload. Repeat with a light preference before using the toggle. | The initial theme follows the emulated system preference each time. | |
| TC-08 | Toggle and persistence | With reduced motion off, switch to dark mode, reload, then switch to light mode and reload again. | Colors transition smoothly on each toggle. The control updates its icon, and the selected theme persists after each reload when local storage is available. | |
| TC-09 | Reduced motion | Emulate reduced motion. Switch themes and select **Skills**. | The theme still changes and the link still navigates. Both actions occur without animation. | |
| TC-10 | Keyboard controls | Use `Tab` and `Shift+Tab` to move through links and buttons. Use `Enter` on a navigation link and `Space` on the theme and copy buttons. | Each control shows visible focus and responds to keyboard activation. The theme toggle reports its pressed state in dark mode. | |

## Email and clipboard

| ID | Check | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-11 | Prefilled email draft | Select **Contact Me** with a mail handler configured. Inspect and close the draft. | The handler opens a draft addressed to `vijenderkamati71@gmail.com` with the subject `Project inquiry`. The body starts with `Hi Vijender,` and includes fields for the project overview, timeline, and sender’s name. The page expands **More email options**. | |
| TC-12 | Copy email | Select **Copy email** and paste into a blank text field or editor. | The page shows `Email copied.` and the pasted text is `vijenderkamati71@gmail.com`. | |
| TC-13 | Clipboard unavailable | Simulate blocked clipboard access using the instructions below. Select **Copy email**. | The page selects the email address and shows `Email selected. You can copy it manually.` | |
| TC-14 | Gmail draft without a default mail app | With no mail handler configured, select **Contact Me**. Select **Open draft in Gmail** under **More email options**, using a signed-in Gmail session. | The options expand even without a mail handler. Gmail opens in a new tab with the same recipient, subject, and body as TC-11. | |
| TC-15 | Plain-text email draft | Expand **More email options** and select **View draft as text**. Select the draft and copy it into a text editor. | The copied text contains the recipient, subject, and complete message template from TC-11. | |

### Simulate blocked clipboard access for TC-13

Open the browser’s DevTools Console on the local portfolio page and run this snippet. It applies only to the current page session. Reload the page after the test to restore normal behavior.

```js
Object.defineProperty(navigator, 'clipboard', {
  configurable: true,
  value: { writeText: () => Promise.reject(new Error('Clipboard blocked for test')) }
});
document.execCommand = () => false;
```
