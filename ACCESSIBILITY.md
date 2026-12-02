# Accessibility (WCAG 2.1 AA)

The FinGuardX frontend (`frontend/index.html`, mirrored in `frontend/finguardx.html` for the Docker image) was audited and fixed against WCAG 2.1 AA.

## Results

| Screen | Lighthouse accessibility, before | After |
|---|---|---|
| Sign-in | 90 | 100 |
| App (dashboard, after sign-in) | 83 | 100 |

Lighthouse 12.2.1, headless Chrome, 1280×800. Lighthouse does not test keyboard use, so keyboard behaviour was checked with a scripted Puppeteer test (all checks pass).

## What changed

- **Contrast (1.4.3):** secondary text `--text2` raised from `#4a6070` (2.3–3.0:1) to `#7f95a8` (≥ 4.8:1 on every background); two avatar colours lightened.
- **Keyboard (2.1.1):** sidebar items, organisation picker and the logout icon are now real `<button>`s. Table rows are focusable and open on Enter or Space. Alert cards have a "Details" button.
- **Dialog (2.4.3, 4.1.2):** the transaction dialog has `role="dialog"`, `aria-modal` and a title. Focus moves into it, Tab stays inside, Escape closes it, and focus returns to the row that opened it.
- **Names and labels (1.3.1, 3.3.2, 4.1.2):** every input and select has a label; icon buttons (close, dismiss, log out) have `aria-label`s; decorative icons are `aria-hidden`.
- **Structure (1.3.1, 2.4.1, 2.4.2):** skip link, labelled `nav`, one `h1` per screen, table caption and `scope="col"` headers, and the page title follows the screen.
- **Status messages (4.1.3):** sign-in errors, the risk score result, filter counts and alerts are announced to screen readers.
- **Focus visible (2.4.7):** a visible focus ring on every interactive element.
- **Motion (2.3.3):** animations are off when the OS asks for reduced motion.
- **Forms:** sign-in is a real `<form>` (Enter submits) with `autocomplete` hints for password managers.

## Keyboard checks

1. Tab to an organisation and press Space: it is selected (`aria-pressed`).
2. Press Enter in the password field: you are signed in and focus moves to the page heading.
3. The first Tab stop is "Skip to main content".
4. Sidebar items open with Enter and set `aria-current="page"`.
5. Enter on a table row opens the dialog; Tab stays inside it; Escape closes it and focus returns to the row.
