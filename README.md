# Personal Profile Portfolio

This project is a single-page portfolio for Vijender Kamati, a full-stack developer based in Yamunanagar, India. It highlights three technical skills, includes an embedded AI-generated portrait based on Vijender’s photo, and gives visitors a way to start a project inquiry.

## What you need

- A modern browser such as Chrome, Edge, Firefox, or Safari.
- For email drafts, use a default mail handler, Gmail in the browser, or the copyable text draft.
- A text editor if you want to customize the profile.

The page runs directly from `index.html`. It contains the HTML, CSS, JavaScript, and portrait, so the portfolio itself works offline.

## Open the project

1. Open the project folder in File Explorer.
2. Double-click [`index.html`](index.html) to open it in your browser.

You can also open it from PowerShell in the project folder.

```powershell
Start-Process .\index.html
```

## Features

| Feature | How it works |
| --- | --- |
| Profile | Shows Vijender’s name, professional role, short bio, and portrait, with his location and immediate availability below the photo. |
| Technical skills | Three cards explain Node.js, RESTful APIs, and React.js. |
| Responsive layout | The profile uses two columns on wider screens and stacks on smaller screens. The skill cards sit in one row on desktop and tablets and stack on phones. |
| Light and dark mode | The first visit uses the device’s theme preference. The header toggle switches themes, and the browser saves the choice in local storage when available. |
| Contact Me | Opens a draft in the default mail handler and expands **More email options**. You can also open the same draft in Gmail or view it as plain text to copy into any mail service. The draft includes the recipient, subject, greeting, and prompts for the project overview, timeline, and sender’s name. |
| Copy email | Copies the address for use in another app. If clipboard access is blocked, the page selects the address and tells the visitor to copy it manually. |
| In-page navigation | The header links jump to Profile, Skills, and Contact. The footer links back to the top. |
| Accessibility | The page has semantic headings, portrait alt text, visible keyboard focus, and a screen-reader status for the copy action. Theme transitions and smooth scrolling respect the device’s reduced-motion preference. |

## Customize the portfolio

1. Open `index.html` in a text editor and update the name, role, bio, location, availability, and skill descriptions. Update the page title and description in the `<head>` as well.
2. To change the recipient, update `vijenderkamati71@gmail.com` in both the **Contact Me** link and the address displayed in the contact section. Adjust the link’s URL-encoded `subject` and `body` values to change the draft template.
3. To use your own portrait, replace the image’s `src` with an image data URL and update its `alt` text and dimensions. An embedded data URL keeps the portfolio in one file.
4. To adjust the palette, edit the CSS variables in `:root` and `:root[data-theme="dark"]`.

## Quick verification

- Resize the browser from a desktop window to a phone-sized viewport and check that the page fits without horizontal scrolling.
- Toggle the theme and reload the page to check that your preference is saved when browser storage is available.
- Select **Contact Me** and check the draft in your default mail app. Check that **Open draft in Gmail** and **View draft as text** show the same recipient, subject, and body.
- Select **Copy email** and paste the result into a text field. If the browser blocks clipboard access, check that the address is selected.
- Use `Tab` and `Enter` to move through the links and buttons and check the visible focus indicator.

See [`TEST_CASES.md`](TEST_CASES.md) for the full manual test plan and expected results.

## Project files

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | The complete portfolio and its embedded assets. |
| [`REQUIRMENTS.md`](REQUIRMENTS.md) | The original assignment requirements. |
| [`TEST_CASES.md`](TEST_CASES.md) | Manual test cases with steps, expected results, and a place to record outcomes. |
| `README.md` | Setup, feature descriptions, customization, and verification. |
