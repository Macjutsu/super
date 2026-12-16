# S.U.P.E.R.M.A.N.

### Software Update Policy Enforcement (with) Recursive Messaging And Notification

S.U.P.E.R.M.A.N. optimizes the macOS update experience.

by Kevin M. White

## Introduction

S.U.P.E.R.M.A.N. (or just `super`) is open-source software that provides administrators with a comprehensive solution to encourage and enforce [macOS software updates](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a), non-system Apple software updates ([like Safari](https://support.apple.com/en-us/100100)), [Jamf Pro policies](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Policies), and mandatory system restarts. Additionally, `super` offers a broad range of options for customizable dialogs, notifications, schedules, deferrals, and deadlines. In other words, `super` makes macOS updates better for both users and administrators.

## Screenshots

__The `super` macOS update dialog with multiple customizations__

![The super macOS update dialog with multiple customizations](https://raw.githubusercontent.com/Macjutsu/super/refs/heads/6.0.0-rc3/Example-Screenshots/6.x.x/Example-macOS-Update-Dialog.png)

__The `super` macOS update restart notification__

![The super macOS update restart notification](https://raw.githubusercontent.com/Macjutsu/super/refs/heads/6.0.0-rc3/Example-Screenshots/6.x.x/Example-macOS-Restart-Notification.png)

## `super` Version 6.0.x Requirements
- macOS 15 through macOS 27
- Mac computers with Apple silicon
- The `super` software must be installed via a [macOS installer package](https://github.com/Macjutsu/super/releases/tag/6.0.0-rc3)
- The `super` command must run with system (root) privileges
- Enforcing automatic macOS updates or upgrades __via local authentication__ requires providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super-beta-wiki/wiki/Enforcement-Local).
- Enforcing automatic macOS updates or upgrades __via declarative device management (DDM)__ requires a management service capable of sending a [declaration to configure a software update enforcement policy](https://github.com/Macjutsu/super-beta-wiki/wiki/Enforcement-DDM).

## `super` Version 5.1.x Requirements
- macOS 11 through macOS 26
- Mac computers with Apple silicon or Intel
- The `super` [script](https://github.com/Macjutsu/super/releases/tag/v5.1.2) must run with system (root) privileges
- Enforcing automatic macOS updates or upgrades __via local authentication__ requires providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super-legacy-wiki/wiki/Apple-silicon-Local-Credentials).
- Enforcing automatic macOS updates or upgrades __via Jamf Pro MDM command__ requires macOS 11.5 or newer, Jamf Pro 10.35 or newer, and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super-legacy-wiki/wiki/Apple-silicon-Jamf-Pro-API-Credentials).

## Learn More

Please visit the [S.U.P.E.R.M.A.N. wiki](https://github.com/Macjutsu/super/wiki) for detailed documentation.

A detailed history of `super` versions can be found in the [changelog](https://github.com/Macjutsu/super/blob/main/CHANGELOG.md).

You can also join the conversation on the [MacAdmins Slack](https://www.macadmins.org/community/slack/) in the [#super](https://macadmins.slack.com/archives/C03LKQ8EN2C) channel.
