# Select the Odoo target

Resolve the target separately for each checkout, addon and deployment. Use this
guide for 19.0 and 20.0. Check the matching source for forks, SaaS or development
branches. Ignore unrelated sibling checkouts.

1. Honor the requested target. For an existing deployment, compare its actual
   server version and bundled web assets with the matching source. A reference
   checkout alone cannot identify a running container.
2. Read the community checkout's `odoo/release.py` as text. The first two
   entries of `version_info` identify the series. For standalone addons use
   the paired server, pinned image, CI matrix or a series-qualified manifest
   such as `19.0.1.0.0`. A short version like `1.0` is inconclusive.
3. If evidence conflicts, identify the mismatch. Distinguish a deliberate port
   from a change to the deployed system. Ask a focused question only if the
   choice still affects the work. Never silently pick 20 because it is newer.
4. For both versions, share business logic where APIs agree. Keep version-specific
   data, manifests, views, hooks and tests in the project's respective branches
   or build outputs. Load only the matching files. Test each target separately
   on an isolated database and state which checks actually ran.

| Area | 19.0 | 20.0 |
| --- | --- | --- |
| [Access](../guidelines/security.md) | `ir.model.access.csv` plus XML `ir.rule` | `ir.access.csv` with operations and domain |
| Empty group | ACL grants to everyone. Global rule constrains all. | Restriction only. No grant. |
| [Bearer routes](../guidelines/controllers.md) | Built-in check uses `rpc` scope | Declare `bearer_scope` |
| [ORM SQL](../guidelines/orm.md#raw-sql-flush-invalidate-recompute) | `query.table` is a string alias | `query.table` is a `TableSQL` |
| [Web](../../odoo-web-guidelines/guidelines/javascript.md#choose-hooks-for-the-bundled-owl) | Owl 2, `useState`, `useRef`, static props | Owl 3, `signal`, `proxy`, `signal.ref()`, `useProps` |
| [Test defaults](../guidelines/tests.md) | `standard`, `at_install` | `standard`, `post_install` |
| Registry test mode | `enter_registry_test_mode()` | `registry_test_mode()` |

Both support `fields.Domain`, `Command`, `models.Constraint`, `models.Index`,
`models.UniqueIndex`, `@api.model_create_multi`, `@api.private`, `search_fetch`,
`_read_group` and `type='jsonrpc'`. Check signatures of overrides and XML
anchors on each target. Avoid blanket downgrades to pre-19 conventions.

## Upstream and custom work

Apply [stable policy](../../odoo-stable-policy/SKILL.md) and Odoo's branch
workflow to upstream contributions or repositories explicitly adopting them.
For custom addons, follow the project's own release, migration and Git rules.
A released server can run new custom features. Extend core through addon
dependencies and inheritance. Preserve upstream sources and the target's
existing public contracts. A repository branch called `master` alone says
nothing about the installed Odoo series or its release policy.
