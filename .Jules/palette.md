## 2026-05-08 - Disable Native Browser Input Features on Terminal Emulators\n**Learning:** Terminal emulators that use native HTML input fields (like `<input type="text">`) suffer from poor UX if native browser features like autocomplete dropdowns and red squiggly spellcheck lines are left enabled, as they break the terminal illusion.\n**Action:** Always disable these features using `autocomplete="off"` (`autoComplete` in React), `spellcheck="false"` (`spellCheck` in React), `autocorrect="off"` (`autoCorrect` in React), and `autocapitalize="off"` (`autoCapitalize` in React) on web-based terminal inputs.

## 2024-05-20 - Mobile Trap in Keyboard-only Modals
**Learning:** Help panels or modal dialogs that specify "Press ESC to close" without providing an explicit close button or click-to-dismiss functionality trap mobile touch-device users, as they lack an ESC key.
**Action:** Always ensure modals have alternative dismissal methods (like clicking the modal, a close button, or clicking outside) and update the helper text to indicate these alternatives to the user.

## 2026-05-11 - Dynamic Elements for ARIA Context
**Learning:** When creating repeating dynamic elements (like progress bars for downloads), using generic `aria-label` or failing to associate context makes the experience confusing for screen readers. By dynamically generating IDs (e.g., `id=\"task-title-${task.id}\"`) and referencing them via `aria-labelledby`, we ensure each progress bar is correctly associated with its specific dynamic task name, providing clear context.
**Action:** When mapping over dynamic data to create accessible components like progress bars or form groups, always dynamically generate and link IDs and `aria-labelledby`/`for` attributes based on the unique item ID. Also ensure custom dialog components fully support accessibility patterns, including `aria-modal=\"true\"` and explicit exit triggers like `Escape`.

## 2026-05-12 - Preserving Focus Visibility on Custom Inputs
**Learning:** When styling custom input areas (like terminal prompts) where the default browser outline is removed (`outline: none`), keyboard users lose track of focus. Using `:focus-within` on the container restores a visible focus indicator without breaking the custom styling. Similarly, focusable non-input elements (like dialogs) need explicit `:focus-visible` styles to guide keyboard navigation.
**Action:** Whenever `outline: none` is used, implement a custom focus indicator using `:focus-visible` for individual elements or `:focus-within` for composite input components.

## 2026-05-13 - Accessible Scrollable Regions & Placeholder Contrast
**Learning:** Custom scrollable regions (like terminal output bodies defined with `overflow-y: auto`) are inaccessible to keyboard-only users unless they receive focus. Additionally, ultra-dark colors used for hacker themes (e.g., `#006600` on `#1a1a1a`) often fail WCAG contrast requirements for placeholder text, making inputs appear broken or empty to users with low vision.
**Action:** Always add `tabindex="0"`, a descriptive `aria-label`, and a clear `:focus-visible` outline to custom scrollable containers. Adjust placeholder colors using semi-transparent high-contrast colors (e.g., `rgba(0, 255, 65, 0.5)`) to maintain aesthetics while meeting contrast standards.

## 2025-02-20 - Contextual terminal input and text selection fix
**Learning:** Aggressive global click-to-focus listeners designed to keep the user engaged in a primary input field can inadvertently break standard browser functionality like text selection, leading to user frustration. Furthermore, static terminal placeholders and prompts can be confusing when the app context changes to expect specific structured input (e.g., waiting for an option number).
**Action:** Always check `\!window.getSelection().toString()` before programmatically forcing focus on a click event. For terminal-like interfaces, bind dynamic state variables to update input placeholders, prompts, and `aria-label`s to accurately reflect the current required context or "mode" of the app.

## 2026-05-14 - Modal Keyboard Navigation with Non-Interactive Elements
**Learning:** Custom modal dialogs (like help panels) constructed from non-interactive HTML elements (e.g., `<div>`) often disrupt keyboard navigation or become entirely untabbable for screen readers when they pop up. If they are rendered into the DOM, they don't automatically receive focus, meaning keyboard users lose their place, and assistive tech fails to announce the modal's presence correctly.
**Action:** Always assign a `tabindex="-1"` to custom modal containers to make them programmatically focusable without adding them to the general tab sequence. Use Vue's `watch` API (or React's `useEffect`) with `nextTick()` (or `setTimeout`) and a template `ref` to explicitly set focus on the modal when it opens, and return focus to the primary input element when it closes.
