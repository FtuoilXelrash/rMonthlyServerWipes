================================================================================
                    rMonthlyServerWipes
================================================================================

Version:        0.0.1
Author:         Ftuoil Xelrash
License:        GPL v3
Last Updated:   2025-12-01

A Rust server plugin for automated monthly wipes with customizable countdown
announcements.

================================================================================
FEATURES
================================================================================

- Monthly Scheduled Wipes - Automatically wipe your server at a configurable
  time each month
- Countdown Announcements - Broadcast countdown messages to players at
  customizable intervals
- Server Save & Backup - Optionally save and backup the server before wiping
- Admin Commands - Full control over wipe scheduling and cancellation (console-only)
- Graceful Shutdown - Kicks all players with notification before wiping

================================================================================
INSTALLATION
================================================================================

1. Place rMonthlyServerWipes.cs in your oxide/plugins directory
2. Reload plugins or restart the server
3. A default configuration file will be created at
   oxide/config/rMonthlyServerWipes.json

================================================================================
CONFIGURATION
================================================================================

Edit oxide/config/rMonthlyServerWipes.json:

{
  "Enable monthly wipes": true,
  "Monthly wipe time (HH:mm:ss format, 24-hour local server time)": "13:00:00",
  "Enable server save before wipe": true,
  "Enable server backup before wipe": true,
  "Countdown duration in minutes": 15,
  "Enable debug logging": false
}

CONFIGURATION OPTIONS:

- Enable monthly wipes
  Turn monthly automatic wipes on/off (boolean)

- Monthly wipe time
  Time to wipe in HH:mm:ss format using 24-hour local server time (string)

- Enable server save before wipe
  Run 'save' command before shutdown (boolean)

- Enable server backup before wipe
  Run 'backup' command before shutdown (boolean)

- Countdown duration in minutes
  Used for future scheduling features (int, default: 15)

- Enable debug logging
  Show detailed debug messages in console (boolean, default: false)

================================================================================
COMMANDS - QUICK REFERENCE
================================================================================

COMMAND              | WHO              | WHERE           | PERMISSION
!wipe                | Any Player       | In-Game Chat    | None
rmsw.status          | Admin Only       | Server Console  | Console Access
rmsw.cancel          | Admin Only       | Server Console  | Console Access
rmsw.now             | Admin Only       | Server Console  | Console Access
rmsw.schedule        | Admin Only       | Server Console  | Console Access

================================================================================
PLAYER COMMANDS (Everyone Can Use)
================================================================================

!wipe
  Where to use: In-game chat only
  Who can use: Any player, no permissions needed
  Cooldown: Global 5-minute cooldown on announcements

  Shows the next scheduled wipe time to the entire server.

  Output Examples:
  - If wipe active: "Server is wiping in X minutes Y seconds"
  - If wipe scheduled: "Next scheduled wipe: HH:mm:ss UTC (X days Y hours)"
  - If no wipe: "No wipe currently scheduled"
  - If cooldown active: "Wipe info was just announced, check chat" (private)

================================================================================
ADMIN COMMANDS (Server Console ONLY - NOT in-game chat)
================================================================================

rmsw.status
  Displays the current wipe status and time remaining if a wipe is
  scheduled.

rmsw.cancel
  Cancels the currently scheduled wipe and broadcasts a cancellation message
  to all players. Shows when the next wipe is scheduled.

rmsw.now
  Schedules an immediate admin-initiated wipe in 5 minutes with "ADMIN
  INITIATED" notification to all players.

rmsw.schedule [seconds]
  Schedules a wipe in X seconds (minimum 900 seconds / 15 minutes). If no
  argument provided, schedules for next month at configured monthly wipe time.

================================================================================
HOW IT WORKS
================================================================================

MONTHLY SCHEDULING:
1. Time Check - Plugin checks once per second if the configured wipe time
   has arrived
2. Wipe Triggered - When within the configured countdown minutes of wipe
   time, sequence begins

COUNTDOWN & WIPE SEQUENCE:
1. Initial Message - Broadcast current time remaining (e.g., "Scheduled Monthly
   Wipe in 22m 15s")
2. Multi-Stage Countdown - Announce at: 5-minute intervals down to 1 minute,
   then 30 seconds, 10 seconds, 5 seconds, NOW (both console and in-game)
3. Pre-Wipe Delay - Wait 2 seconds after "NOW!" message
4. Server Save - Execute save command (if enabled), wait 10 seconds
5. Server Backup - Execute backup command (if enabled), wait 10 seconds
6. Player Kickoff - Kick all players with notification message, wait 5 seconds
7. Final Notice - Print "Wiping server..." and wait 5 seconds
8. Server Shutdown - Execute quit command (external process manager wipes server)

IMPORTANT TIMING NOTE:
The wipe time you set is when the actual shutdown happens, not when the
countdown begins.

If you set MonthlyWipeTime = "13:00:00":
  - Countdown window opens 15 minutes before (at 12:45:00)
  - Final announcements begin at 12:59:00
  - Actual shutdown occurs at 13:00:00 (local server time)

If you want the wipe to occur at 1:00 PM local server time with a 15-minute
countdown, set the plugin to:
  - MonthlyWipeTime: 13:00:00
  - Countdown duration in minutes: 15

MESSAGE DETAILS:
- All countdown announcements are broadcast to both console and in-game chat
- Countdown triggered when within configured minutes of wipe time
- Final announcements at: 5-minute intervals down to 1m, then 30s, 10s, 5s, NOW

================================================================================
LICENSE
================================================================================

This plugin is provided under the GNU General Public License v3 (GPL v3) for
use on Rust servers.

================================================================================
