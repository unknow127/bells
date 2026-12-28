# Bells | Presents, Bank, Jobs and Fight

Bells checks Roblox windows one at a time on Windows. All four tasks start enabled. Uncheck any task to skip it. Bosses and 2X EXP are excluded.

## Start

1. Download [Bells.exe](https://github.com/unknow127/bells/raw/refs/heads/main/Bells.exe). Open one Roblox window per account. Two accounts work, too.
2. Join a public server with the event available. Use a consistent game size, leave the account name and event dock visible and close overlays. English text recognition in Windows is needed for names and countdowns.
3. Launch Bells. If it waits for Roblox, bring a game window forward or press **Resume switch**. Leave the mouse free while it scans.
4. Bells tries to read every window's displayed name before collecting anything. It then checks each tree. At the start of each due scan, Bells clicks the visible PRESENTS row even if highlighted, verifies the page and retries if no gifts appear. Bells checks two separate captures for matching names, ignoring capitalization. Name unavailable means the header could not be confirmed twice. Bells tracks that window by number and retries the name after reaching Presents. Use **Scan now** to refresh names and timers.

## Task order

1. **Presents** takes priority. Bells checks each tree at startup and returns when its timer is due. After a failed scan the account gets a quick second attempt before Bank. A pending OPEN or CLEAR keeps lower tasks on hold for that window. A due check can interrupt Jobs between clicks. Bells keeps the job target for that window.
2. **Bank** checks ON HAND cash. At 200B or above it verifies DEPOSIT ALL and looks for two readings below 200B after clicking. The header can round up. The exact ON HAND amount must reach 200,000,000,000. Bells waits for the panel to load and verifies ON HAND twice below the threshold before leaving. A sidebar click alone never counts as a deposit. An unconfirmed bank check retries after 10 seconds before Jobs or Fight on that window.
3. **Jobs** starts when the orange ENERGY bar reads FULL. Bells focuses on one unfinished job per window until it has three medals. A cooldown or insufficient energy ends the current attempt.
4. **Fight** runs when the other checks are waiting. Bells skips opponents on a 30-second cooldown and avoids starting new fights within six seconds of a scheduled present check. It finishes an active fight first. Keep the standalone AutoFight app closed.

After a tree check, Bells checks cash on that window before rotating unless a verified gift is imminent or a tree retry or action is pending. It reuses a confirmed result for up to 20 seconds before Jobs. Bank and Jobs are scheduled again 30 seconds after that window finishes its turn. Pausing with F8 brings the controls back while Bells is behind Roblox. F7 also clears saved jobs and opponent history.

## Read the dashboard

**Cash** shows the last reading per window. Two matching header readings below 200B allow Bells to move on. If readings disagree or the header reaches 200B, Bells checks the exact ON HAND value on the bank panel. **Banked** means the balance was verified below 200B after a deposit. **Retry** means the check was inconclusive. Hover over the row for the latest bank status and time.

Each row belongs to a Roblox window for this session. The name comes from the game header and may differ from the login name. Text recognition can misread letters. Window numbers can shift if a window closes. Reset after changing accounts inside the same window.

| Next | Meaning |
| --- | --- |
| Pending or Scanning | Waiting for a tree check or checking it now |
| LARGE | Earliest readable MEDIUM countdown for this window |
| Scan | Routine check when no MEDIUM timer was read |
| Switch or Focus | The window did not come forward or lost focus |
| Page or Tree | Bells could not confirm the Presents page or visible gifts |
| Timer | No verified MEDIUM deadline is available yet |
| Action | OPEN or CLEAR still needs confirmation |
| Recheck | Waiting for a due LARGE to appear |

Bells can finish a full tree check in one frame when no action is needed. Partial trees get a second look. Bells compares multiple reads of each MEDIUM timer. If one timer stays unclear, Bells keeps the earliest verified deadline visible as LARGE. It schedules another check in 30 seconds, or 10 seconds just after collection. An earlier verified deadline always comes first. Hover over a row for its latest scan detail. Bells ignores SMALL countdowns. With MEDIUM timers of 7m 07s and 49m 27s it returns in 7m 07s. A due MEDIUM takes priority at the next window selection. Bells checks the tree again before acting, opens LARGE gifts and clears STOLEN slots. After each confirmed opening, Bells immediately captures the same tree again and refreshes the next MEDIUM countdown before switching windows. **Opened** and **Cleared** count confirmed actions per window since launch or reset. A zero alone does not mean the tree has been checked.

The fallback interval defaults to 20 minutes. Bells waits without clicking when nothing is due. Keep other apps and overlays away from the game while it runs.

## Controls

- **Scan now** refreshes the tree schedule.
- **F8** pauses or resumes. **F7** resets the session counts and starts identification again. **F9** exits.
- **Resume switch** brings the pending game window forward if Windows blocked a switch.

## Optional Discord reports

Click **Discord +** to expand the compact window. Enter a private webhook URL for this session and enable reporting only if you want LARGE and STOLEN event screenshots sent to that channel. The full game window can include names and chat. Keep the URL private. The test button sends text only.

## Build from source

Extract [BellsSource.zip](https://github.com/unknow127/bells/raw/refs/heads/main/BellsSource.zip) to a folder on 64-bit Windows. Open PowerShell there and run `.\BuildSuite.ps1`. The script uses the Windows .NET Framework compiler and Windows Runtime metadata to create Bells.exe.






