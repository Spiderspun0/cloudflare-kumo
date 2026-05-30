---
"@cloudflare/kumo": minor
---

Add `disabled` prop to `LinkButton`. When `true`, the anchor renders with `aria-disabled="true"`, prevents navigation and consumer `onClick`/`onKeyDown` handlers, and uses the same disabled styling as `Button`. The element remains focusable so assistive technology can announce its state.
