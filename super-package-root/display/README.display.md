# S.U.P.E.R.M.A.N. Display Folder

### The `/Library/Application Support/super/display` folder consists of:
- The `display_defaults` folder is the location for the default `super` display configuration files. __You should not modify the contents of this default folder.__ Instead, you should copy items from this folder to another folder and modify the duplicate items to your liking. Then use the `--display-config-custom-folder` option to direct `super` to your display customizations folder.
- Any additional custom display configuration folders that you create (see below).

> [!NOTE]
> The `display_defaults` folder is replaced every time `super` is (re)installed from its original macOS package installer. However, any additional folders at the root of the `display` folder will not be removed or replaced when a new version of `super` is reinstalled.

### Creating custom display configurations:
- The most appropriate location for your customized display configuration folders is in a new sub-folder at the root of the `display` folder. For example, `/Library/Application Support/super/display/PretendCo`.
- A properly configured `super` display configuration folder will have a sub-folder for each language you want to support. These folder names need to match the Apple locale identifier format. For example, the US English display configuration sub-folder is named `en_US`, but `super` also accepts language-only locale names, such as `de` for German. If `super` cannot find your custom display configurations folder or a locale identifier that matches the current user's preferred language, then it will fall back to the configuration from the `display_defaults` folder.
- You only need to provide customized display configuration for `super` dialogs and notifications you want to modify. For example, if you only want to customize the help message, then you only have to create a custom `display_help_message.md` file. Again, if `super` cannot locate a required configuration file from your customized display folder then it will fall back to the configuration from the `display_defaults` folder.

### Each locale identifier configuration sub-folder can contain:
- Several `dialog_*.md` Markdown files that define the main message area for each type of `super` interactive dialog.
- Several `notification_*.md` Markdown files that define the main message area for each type of `super` non-interactive notification.
- A single `display_help_message.md` Markdown file that defines the help message that can be displayed when the `--display-help-message` option is enabled.
- A single `DISPLAY_CONFIG.json` JSON file that defines a variety of shared language strings used throughout the `super` workflow.

### More details coming soon!
