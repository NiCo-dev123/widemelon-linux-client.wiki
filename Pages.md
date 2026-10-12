# Pages

Application menus are defined in `src/display/pages/`. Each page has a small `.cpp` file returning a `PageDefinition`.

```cpp
const PageDefinition &settingsPage();
```

The common menu code renders every page. A page definition contains:

- `title`: centered header text.
- `footer`: right-aligned control hints.
- `sections`: one vertical, scrollable list.

## Sections

A page menu is made of `SectionDefinition` entries. A section may contain:

| Property    | UI element       | Purpose                                                                                |
| ----------- | ---------------- | -------------------------------------------------------------------------------------- |
| `title`     | Section title    | Groups related fields. It is not selectable.                                           |
| `hintLines` | Explanation text | Explains a section or a mode. Each string is one displayed line and is not selectable. |
| `fields`    | Menu fields      | Selectable controls.                                                                   |

All section titles, hint lines and fields are items in the same scrollable vertical list and use the same item gap.

## Fields

`FieldDefinition` supports five field types:

| Type               | Purpose                                     |
| ------------------ | ------------------------------------------- |
| `TextInput`        | Opens a text or numeric editor              |
| `NavigationButton` | Opens another page                          |
| `ActionButton`     | Runs an action                              |
| `Choice`           | Changes a value from a list with left/right |
| `Range`            | Changes a numeric value with left/right     |

`ValueId` identifies the displayed value. `ActionId` identifies the action to run. `PageId` identifies a destination page.
