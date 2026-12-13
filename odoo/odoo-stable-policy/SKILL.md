---
name: odoo-stable-policy
description: >-
  Check upstream Odoo 19.0 and 20.0 stable fixes for compatibility with
  existing databases, APIs and translations. Use for upstream contributions
  or projects explicitly adopting Odoo's stable policy.
---

# Odoo stable policy

First [select the Odoo 19.0 or 20.0 target](../odoo-guidelines/references/versions.md).
Use the matching rules below and check each requested series separately.

For custom addons, use the project's feature and migration policy. Identify
schema, data and XML changes that require an upgrade and test both fresh
installation and upgrade when relevant. The remaining rules cover upstream.

A released version runs in production on databases that get new code with a
pull and a restart, most of them without a module update. A change there is
held to the rules below. On master they do not apply. Find out which one the
checkout is before designing the change.

## Find out whether the checkout is a released version

Read `version_info` in `odoo/release.py`, at the root of the community
checkout:

    grep '^version_info' odoo/release.py

| `version_info` | Version | Policy |
| --- | --- | --- |
| `(19, 0, 0, FINAL, 0, '')` | 19.0, released | stable |
| `(20, 0, 0, FINAL, 0, '')` | 20.0, released | stable |
| `('saas~19', 4, 0, FINAL, 0, '')` | saas-19.4, released | stable |
| `(20, 1, 0, ALPHA, 1, '')` | master, the future 20.1 | master |

- `FINAL` means released: the stable policy applies, saas versions included.
  `ALPHA`, `BETA` or `candidate` means master or a version not released yet:
  it does not.
- Match the checkout to the intended target. Pair enterprise with its
  community source, and flag mismatches that affect the change.
- A fix for a released version goes to the oldest supported version that has
  the bug; see the odoo-git skill, Branches and pull requests.

## Changes in a stable version

Only bug fixes and localizations go to a released version; improvements and
features go to master. A fix merged in a released version is forward-ported
by the bots, never re-submitted per branch.

- Value over risk: keep the change minimal and strictly about the bug. If the
  risk is high or the value low, it belongs in master.
- No improvements, technical or functional, and no purely cosmetic changes
  (formatting, PEP 8, restyling). Match the surrounding code's style.
- Public model methods (no `_` prefix) are API for integrators: never change
  their signature. Avoid changing private signatures too, extension modules
  override them.
- No data-model change: stored columns are never added, removed, or changed
  to an incompatible type. Compatible tweaks (`ondelete`, `size`) are allowed
  when needed; a non-stored computed field may be added if really necessary.
- Keep XML ids of existing data, and don't delete data records that user data
  may reference, unless essential and the records were `noupdate` from the
  start.
- Don't modify existing translatable source terms, even for a typo; that
  breaks existing translations. Correct a term in master, or add an
  English-to-English translation in stable. Adding or deleting terms is fine;
  don't ship `.pot` updates, they are exported and synced automatically.

## The fix must work on a database that is not updated

After a pull and a restart without `-u`, a database runs the new Python and
JavaScript, but keeps the views, QWeb templates (mail and report templates
included), menus, and data records it was installed with. Records in a
`noupdate` block stay as they are even after an update. So:

- The fix must work from the code alone. Python must never depend on a
  changed XML view, template, or record: no new class, attribute, field
  reference, or markup in XML that the Python code then relies on.
- Change XML only when inevitable, and then the database that keeps the old
  XML must keep working and still get the fix.
- To change what a template renders, produce the change in Python or
  JavaScript instead, even if that duplicates the template's markup. Leave a
  comment saying it is a stable fix, so master can move it back.
- A fix may need an explicit module update as long as users who don't run it
  are safe. A critical security fix must work with a pull and a restart
  alone.

## On master

None of the stable rules apply. Fix the cause where it belongs: add the
field, change the signature and its callers, edit the template. Don't carry
a stable workaround into master code; when one was forward-ported, master is
where it gets cleaned up.
