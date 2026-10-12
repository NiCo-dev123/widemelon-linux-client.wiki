# Themes

Theme directories are stored in `assets/themes/<ThemeName>/`. The app discovers each directory automatically.

```text
<ThemeName>/
├── theme-config.json
├── <font>.ttf
├── backgrounds/
└── icons/
```

## `theme-config.json`

```json
{
  "name": "WaterMelon",
  "author": "Nicolas C",
  "description": "Red and green theme",
  "title-font-size": 34,
  "footer-font-size": 16,
  "gameplay-status-font-size": 25,
  "hint-font-size": 35,
  "form-font-size": 24,
  "keyboard-value-font-size": 35,
  "keyboard-action-font-size": 28,
  "font": "comfortaa-latin-400-normal.ttf",
  "background-dark": "#cc3333",
  "background-light": "#ff5050",
  "text-color": "#330c00",
  "hint-color": "#ff7272",
  "button-fill": "#ff7272"
}
```

| Parameter                 | Description                                         |
| ------------------------- | --------------------------------------------------- |
| name                      | name displayed by the UI                            |
| author                    | author of the theme                                 |
| description               | description of the them                             |
| title-font-size           | font size used for page titles                      |
| footer-font-size          | font sized used in the footer                       |
| gameplay-status-font-size | font sized used for connection status while in-game |
| hint-font-size            |                                                     |
| form-font-size            | regular font size                                   |
| keyboard-value-font-size  |                                                     |
| keyboard-action-font-size |                                                     |
| font                      | font file                                           |
| background-dark           | background color, darker variation                  |
| background-light          | background color, lighter variation                 |
| text-color                | color used for regular text                         |
| hint-color                | color used for hints                                |
| button-fill               | color used for selected items                       |

## Backgrounds

The following files are found in `backgrounds/`:

| File                      | Used for                      |
| ------------------------- | ----------------------------- |
| `background.png`          | Menus and configuration pages |
| `background-gameplay.png` | Gameplay screen               |
| `popup-background.png`    | Pop-ups; optional             |

## Icons

The following files are found in `icons/`:

| File                         | Used for                          |
| ---------------------------- | --------------------------------- |
| `field-input-selected.png`   | Selected menu field               |
| `field-input-unselected.png` | Unselected menu field             |
| `numpad-selected.png`        | Selected numeric-keypad key       |
| `numpad-unselected.png`      | Unselected numeric-keypad key     |
| `keyboard-selected.png`      | Selected keyboard key; optional   |
| `keyboard-unselected.png`    | Unselected keyboard key; optional |
| `hint-A.png`                 | A button hint                     |
| `hint-B.png`                 | B button hint                     |
| `hint-X.png`                 | X button hint                     |
| `hint-Y.png`                 | Y button hint                     |
| `hint-L.png`                 | L button hint                     |
| `hint-R.png`                 | R button hint                     |
| `hint-START.png`             | START button hint                 |
