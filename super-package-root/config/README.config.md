# S.U.P.E.R.M.A.N. Configuration Folder

### The `/Library/Application Support/super/config` folder consists of:
- The `alternate_configs` folder is the location for any optional alternate configuration .plist files. These files can be created and modified using various `--config-*` options or via any other .plist editing method.
- The `alternate_config_examples` folder contains inactive example alternate configuration .plist files. To use any of these examples in a `super` workflow, they would need to be moved or copied into the `alternate_configs` folder and then activated via a `--config-start-*` option.
- The `DEFAULT_PARAMETERS.json` file defines a variety of default `super` workflow parameters that are stored externally to allow for modification. __During normal operation, it's almost never necessary to edit the values in this file, but you might find it useful to make changes for troubleshooting and/or testing purposes.__

> [!NOTE]
> The `DEFAULT_PARAMETERS.json` file is replaced every time `super` is (re)installed from its original macOS package installer.

### More details coming soon!
