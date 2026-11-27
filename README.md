# Onyx-UI
# Onyx UI

A Roblox Luau interface library customized by **IDKLua**, with animated windows, tabs, sections, buttons, toggles, sliders, dropdowns, text inputs, keybinds, color pickers, notifications, themes, and local configuration files.

This guide covers the **Onyx-UI.lua** build in this folder. It uses the `CreateWindow` and `CreateTab` API. The separately developed **Oynx** library uses a different API and is not interchangeable with this build.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Windows](#windows)
- [Tabs and sections](#tabs-and-sections)
- [Controls](#controls)
- [Updating and removing controls](#updating-and-removing-controls)
- [Notifications](#notifications)
- [Themes](#themes)
- [Configuration files](#configuration-files)
- [Key system](#key-system)
- [Optional home tab](#optional-home-tab)
- [Complete example](#complete-example)
- [Troubleshooting and limitations](#troubleshooting-and-limitations)
- [Credits](#credits)

## Requirements

The standalone loader expects a Roblox client environment with `loadstring`, access to `game:GetObjects`, and permission to parent a UI to the environment's supported GUI container.

Additional features require:

| Feature | Requirement |
| --- | --- |
| Loading from a local file | `readfile` |
| Loading from a URL | `game:HttpGet` |
| Configuration files | `isfolder`, `makefolder`, `isfile`, `readfile`, `writefile`, `listfiles`; the built-in delete/autoload controls also use `delfile` |
| Lucide icons | Access to the library's external icon source |
| Optional home dashboard | `identifyexecutor`; its invite action also uses `setclipboard` and optionally `request` |

The library loads a Roblox UI asset and depends on that asset remaining available. Configuration features are unavailable in Studio. The Studio branch expects the UI model named `Onyx UI` beside the source; this standalone file is not a complete Studio package.

## Installation

### Local file

Place `Onyx-UI.lua` in the environment's file workspace, then run:

```lua
local Onyx = loadstring(readfile("Onyx-UI.lua"))()
```

The file workspace is the directory exposed by `readfile`, which may differ from your Windows Downloads folder.

### Hosted file

After uploading `Onyx-UI.lua` to your repository, use its actual raw-file URL:

```lua
local RAW_URL = "YOUR_RAW_FILE_URL"
local Onyx = loadstring(game:HttpGet(RAW_URL, true))()
```

`YOUR_RAW_FILE_URL` is a placeholder. This package does not include a hosted Onyx endpoint.

### Standalone demo

Run `Onyx-standalone-test.lua` to load the embedded library and its component playground together. Its demonstration callbacks do not change gameplay.

## Quick start

```lua
local Onyx = loadstring(readfile("Onyx-UI.lua"))()

local Window = Onyx:CreateWindow({
    Name = "My interface",
    Subtitle = "by IDKLua",
    LoadingEnabled = false,
    KeySystem = false,
    ConfigSettings = {
        ConfigFolder = "MyInterface",
    },
})

local Main = Window:CreateTab({
    Name = "Main",
    Icon = "home",
    ImageSource = "Material",
    ShowTitle = true,
})

Main:CreateSection("Controls")

Main:CreateButton({
    Name = "Show message",
    Callback = function()
        Onyx:Notification({
            Title = "Ready",
            Content = "Your button works.",
            Icon = "check_circle_outline",
            ImageSource = "Material",
        })
    end,
})

Main:Activate()
```

## Windows

### `Onyx:CreateWindow(settings)`

Returns a window object. Use one active window per loaded library instance; the implementation shares its window assets and state.

| Setting | Type | Default | Purpose |
| --- | --- | --- | --- |
| `Name` | string | `"Onyx UI Example Window"` | Window title |
| `Subtitle` | string | `""` | Text beneath the title |
| `LogoID` | string | `"6031097225"` | Numeric Roblox image asset ID, without the `rbxassetid://` prefix |
| `LoadingEnabled` | boolean | `true` | Shows the loading sequence |
| `LoadingTitle` | string | `"Onyx UI"` | Loading title |
| `LoadingSubtitle` | string | `"by IDKLua"` | Loading subtitle |
| `ConfigSettings` | table | See below | Configuration storage |
| `KeySystem` | boolean | `false` | Enables the local key prompt |
| `KeySettings` | table | See [Key system](#key-system) | Key prompt options |

`ConfigSettings` accepts `RootFolder` and `ConfigFolder`. `RootFolder` defaults to `nil`; `ConfigFolder` defaults to `"Big Hub"`.

The window has a `Bind` property, initially `Enum.KeyCode.K`:

```lua
Window.Bind = Enum.KeyCode.RightShift
```

The close control hides the interface. Press the configured bind to reopen it. The size control minimizes/restores it; clicking the logo collapses/expands navigation. On touch devices, the library provides a reopen control.

### Destroy the interface

```lua
Onyx:Destroy()
```

This removes the UI. Stop your own loops and disconnect application-owned event connections separately. Destruction does not undo gameplay changes made by your callbacks.

## Tabs and sections

### `Window:CreateTab(settings)`

```lua
local Main = Window:CreateTab({
    Name = "Main",
    Icon = "home",
    ImageSource = "Material",
    ShowTitle = true,
})

Main:Activate()
```

Defaults: `Name = "Tab"`, `Icon = "view_in_ar"`, `ImageSource = "Material"`, and `ShowTitle = true`.

Use a supported icon name for the chosen icon source. Material names such as `home`, `settings`, `keyboard`, and `info` are included in the source. Lucide is also supported through an external icon table.

### `Tab:CreateSection(name)`

Returns a section object. You can create controls directly on the tab or on the section:

```lua
local Movement = Main:CreateSection("Movement")

Movement:CreateToggle({
    Name = "Example switch",
    CurrentValue = false,
    Callback = function(enabled)
        -- Apply your feature here.
    end,
}, "movement_example")

Movement:Set("Movement settings")
```

Sections provide the same current control constructors as tabs: `CreateButton`, `CreateLabel`, `CreateParagraph`, `CreateSlider`, `CreateToggle`, `CreateBind`, `CreateInput`, `CreateDropdown`, and `CreateColorPicker`.

```lua
Main:CreateDivider()
Movement:CreateDivider()
Movement:Destroy()
```

A section is a heading in the page, not a container that owns its controls. Destroying its heading does **not** destroy every control created through it. Keep control handles when you need to remove them.

## Controls

Use `Tab` or a section object as the receiver in these examples. Replace callbacks with your application logic. No example requires console printing.

### Button

```lua
local Button = Main:CreateButton({
    Name = "Run action",
    Description = "Optional supporting text.",
    Callback = function()
        Onyx:Notification({Title = "Done", Content = "Action completed."})
    end,
})
```

Options: `Name`, optional `Description`, and `Callback`. The callback receives no required arguments.

### Toggle

```lua
local Toggle = Main:CreateToggle({
    Name = "Enable feature",
    Description = "Optional supporting text.",
    CurrentValue = false,
    Callback = function(enabled)
        -- enabled is a boolean.
    end,
}, "feature_enabled")
```

Options: `Name`, `Description`, `CurrentValue`, and `Callback`. `CurrentValue` defaults to `false`. The optional second argument is a configuration flag.

### Slider

```lua
local Slider = Main:CreateSlider({
    Name = "Intensity",
    Range = {0, 100},
    Increment = 1,
    CurrentValue = 35,
    Callback = function(value)
        -- value is the selected number.
    end,
}, "intensity")
```

| Option | Default | Purpose |
| --- | --- | --- |
| `Name` | `"Slider"` | Control label |
| `Range` | `{0, 200}` | Minimum and maximum |
| `Increment` | `1` | Step size |
| `CurrentValue` | `100` | Initial value |
| `Callback` | Empty function | Receives the value |

Choose an increasing range, a positive increment, and an initial value inside the range. Slider descriptions are not implemented in this build.

### Dropdown

```lua
local Dropdown = Main:CreateDropdown({
    Name = "Mode",
    Description = "Choose one option.",
    Options = {"Balanced", "Focused", "Quiet"},
    CurrentOption = "Balanced",
    MultipleOptions = false,
    Callback = function(selection)
        -- Handle the selection.
    end,
}, "mode")
```

For multiple selections:

```lua
local Multi = Main:CreateDropdown({
    Name = "Visible groups",
    Options = {"Players", "Items", "Locations"},
    CurrentOption = {"Players", "Items"},
    MultipleOptions = true,
    Callback = function(selection)
        local selected = type(selection) == "table" and selection or {selection}
        -- Use selected as a list.
    end,
}, "visible_groups")
```

Options include `Name`, `Description`, `Options`, `CurrentOption`, `MultipleOptions`, `SpecialType`, and `Callback`. `SpecialType = "Player"` populates player names dynamically.

The callback can receive a string when only one option is selected, even in a multi-select control. Normalize the result when you need a consistent table. Programmatic multi-select updates have a known issue; see [limitations](#troubleshooting-and-limitations).

### Text input

```lua
local Input = Main:CreateInput({
    Name = "Panel note",
    Description = "Enter a short note.",
    PlaceholderText = "Write something",
    CurrentValue = "",
    RemoveTextAfterFocusLost = false,
    Numeric = false,
    Enter = false,
    MaxCharacters = 80,
    Callback = function(text)
        -- text is a string.
    end,
}, "panel_note")
```

| Option | Default | Purpose |
| --- | --- | --- |
| `CurrentValue` | `""` | Initial text |
| `PlaceholderText` | `"Input Placeholder"` | Empty-field hint |
| `RemoveTextAfterFocusLost` | `false` | Clears input after submission |
| `Numeric` | `false` | Applies numeric filtering |
| `Enter` | `false` | Requires Enter for the callback |
| `MaxCharacters` | `nil` | Optional length limit |

Use `RemoveTextAfterFocusLost`, not `ClearTextAfterFocusLost`.

### Keybind

```lua
local Bind = Main:CreateBind({
    Name = "Feature shortcut",
    Description = "Press J to change the state.",
    CurrentBind = "J",
    HoldToInteract = false,
    Callback = function(active)
        -- active is a boolean.
    end,
    OnChangedCallback = function(keyCode)
        -- keyCode is the newly selected Enum.KeyCode.
    end,
}, "feature_shortcut")
```

`CurrentBind` is an `Enum.KeyCode` **name as a string**, such as `"J"`, `"Q"`, or `"RightShift"`. Its default is `"Q"`.

With `HoldToInteract = false`, the active state toggles on a key press. With `true`, the callback tracks holding/releasing the key. The UI allows rebinding.

Use `CreateBind` for new code. The older tab-level `CreateKeybind` method is retained, but `CreateBind` is the current API. Use `CurrentBind`, not `CurrentKeybind`.

### Color picker

```lua
local Picker = Main:CreateColorPicker({
    Name = "Accent sample",
    Color = Color3.fromRGB(248, 202, 94),
    Callback = function(color)
        -- color is a Color3.
    end,
}, "accent_sample")
```

Defaults: `Name = "Color Picker"` and white. A picker does not automatically change the entire library theme. Use its callback to apply a color or use the built-in theme section.

### Label

```lua
local Label = Main:CreateLabel({Text = "Ready", Style = 1})
Main:CreateLabel({Text = "Information", Style = 2})
Main:CreateLabel({Text = "Warning", Style = 3})

Label:Set("Updated status")
```

Styles: `1` is a standard label, `2` is informational, and `3` is a warning.

### Paragraph

```lua
local Paragraph = Main:CreateParagraph({
    Title = "About this panel",
    Text = "Longer explanations can be placed here.",
})

Paragraph:Set({Title = "Updated title", Text = "Updated explanation."})
```

Paragraphs size their text area to the content.

## Updating and removing controls

Most setters accept a **settings table**, not a raw value:

```lua
Button:Set({Name = "Run again"})
Toggle:Set({CurrentValue = true})
Slider:Set({CurrentValue = 60})
Dropdown:Set({CurrentOption = "Quiet"})
Input:Set({CurrentValue = "Hello"})
Bind:Set({CurrentBind = "L"})
Picker:Set({Color = Color3.fromRGB(80, 180, 255)})
Paragraph:Set({Text = "New paragraph text."})
```

The exceptions are label and section setters, which take strings:

```lua
Label:Set("Ready")
Movement:Set("New section heading")
```

Controls expose a `.Settings` table. Stateful controls also expose properties such as `.CurrentValue`, `.CurrentOption`, `.CurrentBind`, `.Active`, or `.Color`; their exact representation differs by control. Use callbacks for live application state and `:Set(...)` for updates rather than editing these properties directly.

```lua
local currentSettings = Slider.Settings
Toggle:Destroy()
```

Callbacks can run during construction, `:Set(...)`, or config loading. Initialize application state before constructing controls. There is no universal silent-set option in this API.

## Notifications

```lua
Onyx:Notification({
    Title = "Settings saved",
    Content = "Your profile is ready.",
    Icon = "check_circle_outline",
    ImageSource = "Material",
})
```

The library animates notifications in and out. Duration is calculated from content length, between approximately 3 and 10 seconds. This build does not expose a duration option.

## Themes

Create the built-in theme editor on a tab:

```lua
local Settings = Window:CreateTab({Name = "Settings", Icon = "settings"})
Settings:BuildThemeSection()
Window.Settings = Settings
```

`Window.Settings = Settings` connects the title-bar theme button to that tab. The theme editor provides three color pickers and preset gradients.

`Onyx.ThemeGradient` stores the gradient, but setting that property alone does not notify all existing controls. Use the built-in theme editor for complete updates. This build does not have the separately developed Oynx library's `Theme = "Dark"` window option or `SetReducedMotion` API.

## Configuration files

### Register stateful controls

Pass a unique string as the constructor's second argument:

```lua
Main:CreateToggle({Name = "Example", CurrentValue = false}, "example_enabled")
Main:CreateSlider({Name = "Amount", Range = {0, 100}, CurrentValue = 25}, "amount")
```

Do not reuse flags. The library registers controls in `Onyx.Options[flag]`.

### Storage path

```lua
ConfigSettings = {
    RootFolder = "IDKLua",
    ConfigFolder = "MyInterface",
}
```

This produces:

```text
IDKLua/
  MyInterface/
    settings/
      profile.onyx
      autoload.txt
```

Folder creation uses environment filesystem functions. With a multi-level `RootFolder`, create any missing parent directories first; the built-in folder builder does not recursively create every ancestor.

### Built-in configuration panel

```lua
Settings:BuildConfigSection()
```

It includes profile creation, selection, loading, saving, deletion, and autoload controls.

### Programmatic access

Create a window and at least one tab before calling these methods, because this build initializes the configuration methods while constructing a tab.

```lua
local ok, message = Onyx:SaveConfig("profile")
local loaded, loadMessage = Onyx:LoadConfig("profile")
local names = Onyx:RefreshConfigList()
Onyx:LoadAutoloadConfig()
```

Use profile names without path separators or the `.onyx` extension. Save/load return `true` on success or `false, message` for handled errors. Filesystem errors can still throw, so use `pcall` when recovery matters. Config loading schedules individual control updates asynchronously.

The serializer supports toggles, sliders, inputs, dropdowns, and color pickers. Keybind controls can have flags but do not have a corresponding serializer entry in this build.

Exclude a control from saving:

```lua
Picker.IgnoreConfig = true
```

Color-picker serialization has inherited type inconsistencies. Excluding pickers is the safer choice until you have tested a save/load round trip for your usage.

Autoload uses a plain-text profile name:

```lua
writefile(Onyx.Folder .. "/settings/autoload.txt", "profile")
Onyx:LoadAutoloadConfig()
```

## Key system

```lua
local Window = Onyx:CreateWindow({
    Name = "My interface",
    KeySystem = true,
    KeySettings = {
        Title = "Access key",
        Subtitle = "My interface",
        Note = "Enter your key to continue.",
        FileName = "AccessKey",
        SaveKey = true,
        SaveInRoot = false,
        Key = {"example-key"},
        SecondAction = {Enabled = false},
    },
})
```

Set `FileName` when using saved keys. `Key` is a list of accepted strings. `SecondAction` supports `Enabled`, `Type` (`"Link"` or `"Discord"`), and `Parameter`.

This is a client-side prompt, not server authentication. Keys included directly in the script are readable by whoever can inspect it. The inherited key-storage path is separate from regular profile storage and uses the `Onyx/Configurations/` path and `.onyx` extension.

## Optional home tab

```lua
local Home = Window:CreateHomeTab({
    Icon = 1,
    SupportedExecutors = {},
    DiscordInvite = "YOUR_INVITE_CODE",
})

Home:Activate()
```

`Icon = 2` selects the alternate dashboard icon. `DiscordInvite` takes only the invite code, not a complete URL. Set a real code before enabling this feature. The invite control copies the link and may open Discord's local invite handler when clicked.

The dashboard calls `identifyexecutor()` and assumes it is available. The supported-environment display is informational; it is not a compatibility test.

## Complete example

This example uses only UI callbacks and local application state:

```lua
local Onyx = loadstring(readfile("Onyx-UI.lua"))()
local app = {enabled = false, amount = 35, note = ""}

local Window = Onyx:CreateWindow({
    Name = "Onyx UI",
    Subtitle = "by IDKLua",
    LoadingEnabled = true,
    LoadingTitle = "Onyx UI",
    LoadingSubtitle = "by IDKLua",
    ConfigSettings = {ConfigFolder = "OnyxDemo"},
    KeySystem = false,
})
Window.Bind = Enum.KeyCode.RightShift

local Main = Window:CreateTab({Name = "Controls", Icon = "tune"})
local Section = Main:CreateSection("Preferences")

Section:CreateToggle({
    Name = "Enable module",
    CurrentValue = false,
    Callback = function(value) app.enabled = value end,
}, "module_enabled")

Section:CreateSlider({
    Name = "Amount",
    Range = {0, 100},
    Increment = 1,
    CurrentValue = app.amount,
    Callback = function(value) app.amount = value end,
}, "module_amount")

Section:CreateInput({
    Name = "Note",
    PlaceholderText = "Write something",
    CurrentValue = "",
    MaxCharacters = 80,
    RemoveTextAfterFocusLost = false,
    Callback = function(value) app.note = value end,
}, "module_note")

Section:CreateButton({
    Name = "Show current state",
    Callback = function()
        Onyx:Notification({
            Title = "Current state",
            Content = string.format("Enabled: %s | Amount: %s", tostring(app.enabled), tostring(app.amount)),
            Icon = "info",
            ImageSource = "Material",
        })
    end,
})

local Settings = Window:CreateTab({Name = "Settings", Icon = "settings"})
Window.Settings = Settings
Settings:BuildConfigSection()
Settings:BuildThemeSection()
Main:Activate()
```

## Troubleshooting and limitations

| Symptom | Check |
| --- | --- |
| `readfile` cannot find the source | Put the file in the environment's workspace, not just your Windows Downloads folder. |
| Loading a hosted file fails | Use a raw source URL rather than a GitHub HTML page. Check HTTP access and the response body. |
| The UI asset cannot load | The source relies on Roblox asset `86467455075715`; verify it is accessible. |
| A filesystem function is missing | The current build initializes config folders as part of tab creation, even when you do not add a config panel. Supply the required environment support or adapt that initialization. |
| A control says `Callback Error` | The callback threw. The library may print its diagnostic error even when your own callbacks have no prints. |
| The keybind still uses Q | Use `CurrentBind`, not `CurrentKeybind`. |
| Input clearing does not follow your setting | Use `RemoveTextAfterFocusLost`, not `ClearTextAfterFocusLost`. |
| Config values overwrite each other | Give every saved control a unique flag. |
| The theme title-bar button does nothing | Assign the theme tab to `Window.Settings`. |
| Controls react while loading | Constructors and setters may invoke callbacks. Avoid destructive callback work during initialization. |
| A section was removed but its controls remain | Sections are headings; destroy the individual control handles too. |

Additional implementation limits:

- The current multi-select dropdown setter can attempt to use a selection table as a child name. User selection and programmatic updates should be tested separately; do not rely on `:Set` with multiple selected values until that path is fixed.
- Color-picker `.Color` can be represented inconsistently between initialization and updates. Prefer the `Color3` passed to its callback and test serialization separately.
- UI destruction is not a general cleanup system for application loops or every inherited global input listener. Keep your own connections and stop your features explicitly.
- The display order is currently hardcoded to `1000000000` in the source. `CreateWindow` has no `DisplayOrder` option.
- This library draws UI and runs callbacks. It does not grant server authority or make local game changes replicate automatically.

## Credits

Onyx UI branding and customization: **IDKLua**.
Some code has been taken from Luna ui (only the button icons).

## Extra notes
yes i had to wright all of this 😭
