This page holds configuration for your SilverBullet space. See [[^Library/Std/Config]] for all options and defaults.

Run ${widgets.commandButton "System: Reload"} to reload.

## User configuration
Anything you add to the block below is yours, edit freely.

```space-lua
-- boot: true
-- Add custom configuration here, e.g.:
-- config.set("shortWikiLinks", false)

-- Encode the todo contract from [[Protocol]] (Page frontmatter) as a
-- linted tag schema. Deliberately no mustValidate: a non-conforming todo
-- should surface a lint warning, not vanish from index-backed views.
tag.define {
  name = "todo",
  schema = {
    type = "object",
    properties = {
      status = schema.enum({"open", "in-progress", "done"}),
      opened = schema.date(),
      resolved = schema.date(),
      parent = schema.ref("todo"),
    },
    required = {"status", "opened"},
  },
  -- Done todos get a check icon everywhere pages are linked/picked, a
  -- todo-done body/link class, and are hidden from the Space Tree
  -- (still reachable via picker, search, and links; dimmed under All).
  transform = function(o)
    if o.status == "done" then
      o.pageDecoration = {
        icon = "check",
        cssClasses = {"todo-done"},
        tree = {hide = true},
      }
    end
    return o
  end,
  validate = function(o)
    if o.status == "done" and o.resolved == nil then
      return "resolved is required when status is done"
    end
    if o.status ~= "done" and o.resolved ~= nil then
      return "resolved must be absent unless status is done"
    end
    return nil
  end,
}
```

## Managed by the Workbench
The block below is maintained by the ${widgets.commandButton("Configuration", "Configuration: Open")} tab of the Workbench. Prefer editing it there, although simple hand edits should survive.

```space-lua
-- managed-by: configuration-manager
-- boot: true
config.set("theme", "Library/Std/Themes/SilverBullet Light")
```