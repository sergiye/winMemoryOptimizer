# winMemoryOptimizer

[![Release (latest)](https://img.shields.io/github/v/release/sergiye/winMemoryOptimizer)](https://github.com/sergiye/winMemoryOptimizer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/sergiye/winMemoryOptimizer/total?color=ff4f42)](https://github.com/sergiye/winMemoryOptimizer/releases)
[![GitHub last commit](https://img.shields.io/github/last-commit/sergiye/winMemoryOptimizer?color=00AD00)](https://github.com/sergiye/winMemoryOptimizer/commits/master)
[![](https://img.shields.io/badge/WINDOWS-7%20%E2%80%93%2011-blue)](https://endoflife.date/windows) 
[![](https://img.shields.io/badge/SERVER-2012%20%E2%80%93%202025-blue)](https://endoflife.date/windows-server) 

winMemoryOptimizer uses native Windows features to clear and optimize memory areas. Sometimes, programs do not release the allocated memory, making the computer slow. That is when you need to optimize the memory so you can keep working without wasting time restarting your system. 

This tool is inspired by the [Igor Mundstein's WinMemoryCleaner project](https://github.com/IgorMundstein/WinMemoryCleaner).
The main idea was to create super-minimalistic and portable application with all functionality.

The app has no UI, just notification icon: all actions and settings are available from its context menu (right-click).
It's portable, and you do not need to install it, but it requires administrator privileges to run. Click on the download button below and run the executable to get started.


## What does it look like?

Here is an example of the application running on Windows 10 (light/dark theme):

[<img src="https://github.com/sergiye/winMemoryOptimizer/raw/master/preview.png" alt="preview"/>](https://github.com/sergiye/winMemoryOptimizer/raw/master/preview.png)

and a preview of the app notification after optimization completed:

[<img src="https://github.com/sergiye/winMemoryOptimizer/raw/master/preview_notification.png" alt="preview_notification"/>](https://github.com/sergiye/winMemoryOptimizer/raw/master/preview_notification.png)

## Download Latest Version

The published version can be obtained from [releases](https://github.com/sergiye/winMemoryOptimizer/releases) page, or get the newer one directly from:
[Latest Version](https://github.com/sergiye/winMemoryOptimizer/releases/latest)

## Features

### Manual optimization

- `Optimize now` Runs the optimization immediately for the selected memory areas
- `Status` Shows current memory state, the time of the last run and the planned time of the next scheduled run

### Auto optimization

- `Optimize every` The optimization will run by period: never, or every 1, 2, 3, 4, 5, 6, 9, 12 or 24 hours
- `Optimize when free memory below` The optimization will run if free memory is below the selected percentage (10% - 90% in steps of 10, or never). Automatic runs by this rule are performed at most once every 5 minutes

### Settings

- `Auto-start application` Runs the app after the system boots up. It creates an entry on Windows **Task Scheduler**
- `Auto-update application` Keeps the app up to date (checks once a day)
- `Show optimization notifications` Sends a message to the notification area after optimization. It includes the approximate memory released
- `Show virtual memory` It also monitors the virtual memory usage
- `Run on low priority` It limits the app resource usage by reducing the process priority and ensuring it runs efficiently. It might increase the optimization time, but it helps if your Windows freezes during it
- `Update interval` How often the memory state and the tray icon are refreshed: 1, 2, 3, 5, 10, 30 or 60 seconds
- `Icon double-click action` What happens when you double-click the tray icon: nothing, optimize, open Task Manager, open Resource Monitor or show the current status notification
- `Icon color` Color of the value drawn in the tray icon

### Help

- `Check for updates` Checks for a new version and offers to install it
- `Website` Opens the project page
- `About` Shows the application information

### Memory Areas

- `Combined Page List` Flushes the blocks from the combined page list effectively only when page combining is enabled
- `Modified Page List` Flushes memory from the modified page list, writing unsaved data to disk and moving the pages to the standby list
- `Processes Working Set` Removes memory from all user-mode and system working sets and moves it to the standby or modified page lists
- `Standby List` Flushes pages from all standby lists to the free list
- `Standby List (Low Priority)` Flushes pages from the lowest-priority standby list to the free list
- `System Working Set` Removes memory from the system cache working set
- `Modified File Cache` Flushes the volume file cache to disk for all fixed drives, ensuring all pending writes are committed
- `System File Cache` Flushes the cache Windows uses for its system files, trimming it to release memory. Useful for refreshing the system’s state before launching a memory-intensive application
- `Registry Cache` Flushes registry hives from memory. Hives are logical groups of keys and values that are loaded into memory when the OS starts or a user logs in

<!-- ### Processes excluded from optimization
- You can build a list of processes to ignore when memory is optimized -->

### Tray icon type

- `Image` Show app icon
- `Memory usage (Bar)` Show physical memory usage as a bar
- `Memory usage (Pie)` Show physical memory usage as a pie chart
- `Memory usage (%)` Show physical memory usage (in %)
- `Memory usage (Value)` Show physical memory used (in Gb)
- `Memory available` Show physical memory available (in Gb)

While an optimization is running, the icon shows its progress as a pie chart.

The tray icon tooltip also depends on the selected `Icon type`, but can contain virtual memory value if `Show virtual memory` option checked.

## Logs

The app generates logs in the Windows event

1. Press **Win + R** to open the Run command dialog box
2. Type **eventvwr** and press **Enter** to open the Event Viewer
3. Open `Windows Logs` -> `Applications`


## Frequently Asked Questions (FAQ)

### Why has the app been flagged as Malware/Virus and blocked by Windows Defender, SmartScreen, or Antivirus?

One of the reasons for this **false alarm** is that the application adds entries to the registry and task scheduler to run the application at startup. Windows doesn't “like” applications with administrator privileges running at startup. Sorry, but the application cannot deep clean memory without administrator privileges.

Release builds are also obfuscated, which can additionally trigger heuristic detections.

That's a common issue that persists every time a new app version is released. 
Everyone can submit the executable to Microsoft, usually, it takes up to 72 hours for Microsoft to remove the detection.
It helps if more users [submit the app for malware analysis](https://www.microsoft.com/en-us/wdsi/filesubmission)

Meanwhile, as a workaround, you can [add an exclusion to Windows Security](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26)

## How can I help improve it?
The winMemoryOptimizer team welcomes feedback and contributions!<br/>
You can check if it works properly on your PC. If you notice any inaccuracies, please send us a pull request. If you have any suggestions or improvements, don't hesitate to create an issue.

Also, don't forget to ★ star ★ the repository to help other people find it.

<!-- [![Star History Chart](https://api.star-history.com/svg?repos=sergiye/winMemoryOptimizer&type=Date)](https://star-history.com/#sergiye/winMemoryOptimizer&Date) -->

<!-- [//]: # ([![Stargazers over time]&#40;https://starchart.cc/sergiye/winMemoryOptimizer.svg?variant=adaptive&#41;]&#40;https://starchart.cc/sergiye/winMemoryOptimizer&#41;) -->

[![Stargazers](https://reporoster.com/stars/sergiye/winMemoryOptimizer)](https://star-history.com/#sergiye/winMemoryOptimizer&Date)

<!-- [![Forkers](https://reporoster.com/forks/sergiye/winMemoryOptimizer)](https://github.com/sergiye/winMemoryOptimizer/network/members) -->

## Donate!
Every [cup of coffee](https://patreon.com/SergiyE) you donate will help this app become better and let me know that this project is in demand.

## License
This program is free software: you can redistribute it.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
