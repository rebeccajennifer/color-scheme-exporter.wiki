This page describes how to add a custom color theme.

For a complete list of color theme properties, see [this page](https://code.visualstudio.com/api/references/theme-color)

## Custom Theme Tutorial

### File Location

1. To install a custom theme, create a new directory in the following location (on a Linux system):

   ```bash
   ~/.vscode/extensions/
   ```

1. This example uses the directory named `my-color-themes`; you can name this directory whatever you would like.

   ```bash
   mkdir ~/.vscode/extensions/my-color-themes
   ```

1. In `my-color-themes` create a file named `package.json`.

   ```bash
   # The touch command creates a blank file
   touch ~/.vscode/extensions/my-color-themes/package.json
   ```

1. Edit `package.json` to include this minimal information. In this example, we are assuming there to be two theme files, `my-theme-1.json` and `my-theme-2.json`. The `"label"` property `"My Theme 1 Display Name"` will be displayed in the color theme drop down menu in VS Code.

   ```json
   { "name"          : "my-theme-pack"
   , "displayName"   : "My Theme Pack"
   , "publisher"     : "Your Name"
   , "version"       : "0.0.1"
   , "engines"       : { "vscode": "*" }
   , "contributes"   :
   
     { "themes"      :
       [ { "label"   : "My Theme 1 Display Name"
         , "uiTheme" : "vs-dark"
         , "path"    : "./my-theme-1.json"
         }
       , { "label"   : "My Theme 2"
         , "uiTheme" : "vs-dark"
         , "path"    : "./my-theme-2.json"
         }
       ]
     }
   }
   ```

1. In `~/.vscode/extensions/my-color-themes` include the files for`my-theme-1.json` and `my-theme-2.json`.

### Minimal Color Theme File

This text is included in the minimal color theme file `my-theme-1.json`.

```json
{
  "$schema"     : "vscode://schemas/color-theme"
, "name"        : "My Theme 1"
, "type"        : "dark"

, "colors":
  { "editor.background"                 : "#1c1c1c"
  , "editor.foreground"                 : "#afafaf"
  }

, "tokenColors":
  [ {}

  , { "scope": "comment"
    , "settings": { "foreground": "#d7af5f" }
    }

  , { "scope": "string"
    , "settings": { "foreground": "#af5faf" }
    }
  ]

  // These properties override tokenColors
, "semanticTokenColors":
  { "variable"      : "#00afd7"
  }
}
```
### Load Custom Theme

#### Load From VS Code

To load the theme, from the search bar type `>Color Theme` and select `Preferences: Color Theme`. You can also pull up this search bar with the shortcut `Ctrl+Shift+p`.

<img width="848" height="79" alt="image" src="https://github.com/user-attachments/assets/f58919b1-6bb2-4229-a8aa-e71912e53fea" />

The theme `My Theme 1 Display Name` should now display in the drop down options.

<img width="858" height="574" alt="image" src="https://github.com/user-attachments/assets/fab29706-631d-420d-8c4c-28f8b9c48815" />

You should now see your defined colors in the editor window.

<img width="975" height="356" alt="image" src="https://github.com/user-attachments/assets/71fa37a6-6246-4173-9a2c-8e431ff8aa45" />

#### Add to `settings.json`

You can also add the color theme to your `settings.json` file:

```json
{
  "workbench.colorTheme": "My Theme 1 Display Name"
}
```
---

## Existing Theme

You may want to start from an existing theme file. You can use the default I have in this repository located [here](https://github.com/rebeccajennifer/setup-files/blob/main/vscode/flux-bunny-color-schemes/flux-bunny-dark-pastel.json). You can also copy an existing theme from the defaults. Depending on how VS Code was installed, default theme files might be found here:

```bash
/snap/code/current/usr/share/code/resources/app/extensions/theme-*/themes
```

## Autoformat .json in Vim
If the the json file is not formatted, you can use the following Vim command to autoformat the json file:
```
:%!python3 -m json.tool
```