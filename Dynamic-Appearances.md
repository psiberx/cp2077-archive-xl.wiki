ArchiveXL 1.5.0 introduces new approach for creating clothing mods called Dynamic Appearance.

The main goal is to eliminate repetitive work.
This is accomplished by interpolating properties values
and applying conditions directly to appearance definitions and components,
instead of having to manage tons of entity appearances for each color variant and suffix.

In many cases you'll need just one root entity template and one appearance.

## How to activate

To activate the new feature, you must add a visual tag `DynamicAppearance` to your root entity template (`visualTagsSchema`).

Then you have to add only one template appearance without suffixes and one appearance definition.
For example:

```
name: my_item
appearanceResource: mod\my_item.app
appearanceName: my_item
```

## Property interpolation

Instead of defining different appearances that depend on appearance suffixes,
you can use property interpolation to substitute parts of mesh path and mesh appearance name with dynamic values.

To activate interpolation for a property, the value must start with `*`.
For example:

```
mesh: *mod\meshes\my_item_{gender}.mesh
meshAppearance: default
```

All available attributes representing current state:

| Placeholder    | Substitution                                 |
|:---------------|:---------------------------------------------|
| `{camera}`     | `fpp` or `tpp`                               |
| `{gender}`     | `m` or `w`                                   |
| `{body_type}`  | body name in snake case (for refits)         |
| `{skin_color}` | skin color name from customization           |
| `{hair_color}` | hair color name from customization           |
| `{legs_state}` | `flat`, `lifted`, `high_heels`, `flat_shoes` |

> **Body type detection**  
> There are currently no body mods that register body types with ArchiveXL.  
> Release 1.5.0 will have a built-in database of some known body mods.

## Variants

To define different variants of your item you have to use a new syntax for item record's appearance name.
The name of the variant must be separated from appearance name by `!`.
The appearance name must match the name in entity template.
For example:

```yaml
Items.my_item_black:
  $base: Items.GenericFaceClothing
  entityName: my_item
  appearanceName: my_item!black
```

Then you can use a variant name as a substitution in your component:

```
mesh: *mod\meshes\my_item_{gender}.mesh
meshAppearance: *{variant}
```

Composite variant can be defined using `+` separator.
For example:

```yaml
Items.my_item_black:
  $base: Items.GenericFaceClothing
  entityName: my_item
  appearanceName: my_item!black+arasaka
```

In this case you can use different parts of variant name separately.
Parts of variant name are available using `.` and part index (starting from 1):

| Placeholder   | Substitution    |
|:--------------|:----------------|
| `{variant}`   | `black+arasaka` |
| `{variant.1}` | `black`         |
| `{variant.2}` | `arasaka`       |

## Conditions

You can define activation conditions for appearance definitions or single components.
The concept is similar to appearance suffixes in its purpose:
you can load different parts, apply different parts overrides, activate/deactivate components
depending on the current state.
For example, you can make your item invisible in FPP.

To add condition you have to add the expression directly to appearance definition name (in `.app`) or component name.
For example, appearance named `my_item&TPP` will be used only in TPP and replaced with a blank one in FPP.

You can define multiple elements with the same name but different conditions.
If several elements with the same name match the criteria,
then one with the highest priority will be used.
if several elements with the same name and the same highest priority match the criteria,
then the first in the order of definition will be used.

| Appearance/Component  | Priority | Description                                                                              |
|:----------------------|:--------:|:-----------------------------------------------------------------------------------------|
| `my_item!variant&TPP` |    1     | Has the highest priority because it requires a specific variant and one state condition. |
| `my_item!variant`     |    2     | Has second priority because it requires a specific variant.                              |
| `my_item&Female&TPP`  |    3     | Has third priority because it has two state conditions.                                  |
| `my_item&TPP`         |    4     | Has fourth priority because it has one state condition.                                  |
| `my_item`             |    5     | Has the lowest priority and will be used when no other elements match the criteria.      |
