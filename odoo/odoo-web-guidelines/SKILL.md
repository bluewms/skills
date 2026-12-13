---
name: odoo-web-guidelines
description: >-
  House rules for the web framework code of Odoo 19 and 20 addons: the JavaScript,
  Owl templates and SCSS in static/src/ and static/tests/ of any addon
  (community, enterprise, or custom). Use when writing, reviewing, or
  moving files under static/ in an Odoo addon.
---

# Odoo web guidelines

First [select the Odoo 19.0 or 20.0 target](../odoo-guidelines/references/versions.md).
Use the matching rules below and check each requested series separately.

These rules apply to the web framework code an addon ships in `static/src/` and
`static/tests/`: JavaScript, Owl templates (XML) and SCSS. They do not apply to
`static/lib/`, which holds vendored or library-style code, nor to the images and
`static/description/` an addon ships alongside. They are house rules, not general web
development advice.

Guidelines are grouped by domain, one file per domain in `guidelines/`, one section per
guideline. No rule outranks another. Read the sections that match the code you are
touching instead of loading whole files.

| Guideline | Read it when |
| --- | --- |
| [Organize files by feature](guidelines/javascript.md#organize-files-by-feature-not-by-type) | creating a file, or deciding where new code lives |
| [End a sort comparator on a unique key](guidelines/javascript.md#end-a-sort-comparator-on-a-unique-key) | writing a comparator for `sort()` or `toSorted()` |
| [Batch RPCs](guidelines/javascript.md#batch-rpcs) | calling the server from a loop, or more than once for one user action |
| [Give every icon a role and a label or aria-hidden](guidelines/templates.md#give-every-icon-roleimg-and-a-label-or-aria-hidden) | adding or changing an icon in a template |
| [Avoid getters](guidelines/javascript.md#avoid-getters) | adding a computed value to a class or a component |
| [Avoid patching JavaScript code](guidelines/javascript.md#avoid-patching-javascript-code) | extending or overriding behaviour that already exists |
| [Browser APIs by version](guidelines/javascript.md#browser-apis-by-version) | writing `browser.`, or importing from `@web/core/browser/browser` |
| [Load Hoot tests from the addon](guidelines/tests.md#load-hoot-tests-from-the-addon) | registering test assets or verifying focus |
| [Pair every absence check with a positive one](guidelines/tests.md#pair-every-absence-check-with-a-positive-one) | asserting in a Hoot test or a tour that an element is absent |
| [Choose hooks for the bundled Owl](guidelines/javascript.md#choose-hooks-for-the-bundled-owl) | adding or converting an Owl hook: an effect, a sub-env, a forced render |
| [Order concurrent calls with the concurrency helpers](guidelines/javascript.md#order-concurrent-calls-with-the-concurrency-helpers) | sending a request each time the user acts on the same state, or chaining promises by hand |
| [JavaScript formatting](guidelines/javascript.md#javascript-formatting) | formatting a JS file, or running a formatter on it |
| [Freeze the time when a test meets a timer](guidelines/tests.md#freeze-the-time-when-a-test-meets-a-timer) | writing a Hoot test that types in a search, opens a delayed popover, or acts on code that debounces a call |
| [Tests (odoo-guidelines)](../odoo-guidelines/guidelines/tests.md#tests) | running Hoot through the matching 19 or 20 `WebSuite` |
| [SCSS and CSS](guidelines/scss.md#scss-and-css) | touching `*.scss` |
| [Assets](guidelines/assets.md#assets) | adding an image, font, or library |
| [No comment unless the code cannot show why](../odoo-guidelines/guidelines/comments.md#no-comment-unless-the-code-cannot-show-why) | adding or editing a comment in code |

To add a guideline, follow [AUTHORING.md](AUTHORING.md).
