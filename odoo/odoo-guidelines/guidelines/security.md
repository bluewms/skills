# Access rights

Use the schema of the server that will import the module. Declare custom
groups before their grants. Check access for each operation as an ordinary
user, a user without the group and a user in another company.

## Odoo 19.0

Define model grants in `security/ir.model.access.csv`. Use a model external
ID and four permission flags. For a read-only internal grant on a new model:

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_library_book_user,library.book internal,model_library_book,base.group_user,1,0,0,0
```

- ACLs add grants across groups. An empty group grants to **all users**,
  including public and portal users. Zero flags never revoke another grant.
- Add record domains as XML `ir.rule` records with `model_id`, `domain_force`
  and optional `groups`. A rule's `perm_*` flags select operations to which
  it applies. They grant no model access. After the ACL check, applicable
  global rules intersect and applicable group rules combine by union within
  that boundary. With no applicable rule, the ACL grant stands.
- For a required company field, a global rule can restrict records with
  `[('company_id', 'in', company_ids)]`. Include shared records only when
  the business policy permits them.

For the same model with a required company field, load this XML rule too:

```xml
<odoo>
    <record id="library_book_company" model="ir.rule">
        <field name="name">Library books in active companies</field>
        <field name="model_id" ref="model_library_book"/>
        <field name="domain_force">[('company_id', 'in', company_ids)]</field>
    </record>
</odoo>
```

## Odoo 20.0

Odoo 20.0 combines ACLs and record rules in `ir.access`. Declare the rows
in `security/ir.access.csv`.

- `operation` is required: a subset of `crud` letters (`r`, `cru`, `crud`, ...);
  a row applies to exactly the operations it lists. The optional `domain`
  restricts the row to matching records (what record rules used to do).
- Rows **with** a group are *permissions*: OR-ed together (union over the
  user's groups); a row's domain limits only what that row grants. Rows
  **without** a group are *restrictions*: AND-ed onto **every** user; they
  never grant anything, and non-overlapping restrictions can lock everyone
  out.
- Default deny: a model with no permission row is inaccessible. Granting to
  everyone (portal/public included) is done via `base.group_everyone`; flag
  any `c`/`u`/`d` granted to `base.group_everyone`, `base.group_portal`, or
  `base.group_public`.
- Multi-company models need a group-less restriction row with a company
  domain such as `"[('company_id', 'in', company_ids)]"`. `company_ids` evaluates to
  the active companies. Append `+ [False]` only if shared records should
  be visible.

This example grants internal read access and restricts all operations to
active companies for a model with a required company field.

```csv
id,name,model_id,group_id/id,operation,domain
access_library_book_user,library.book internal,library.book,base.group_user,r,
library_book_company,library.book companies,library.book,,crud,"[('company_id', 'in', company_ids)]"
```

When porting, evaluate the combined permissions per operation. A broad group
grant can neutralize another grant's domain. Rebuild the intended restrictions
and test representative allowed and denied records before switching formats.

For a full audit, follow [odoo-security](../../odoo-security/SKILL.md).
