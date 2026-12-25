# Bells

Bells is a Windows macro that reads the Roblox game screen and controls the mouse. It checks Presents, Bank, Jobs and Fight one account at a time.

**Using two accounts?** Open each account in its own Roblox Player window and run **one copy of Bells**. Bells detects the windows automatically. You do not need six accounts or an account-count setting.

[Download Bells.exe](https://github.com/unknow127/bells/raw/refs/heads/main/Bells.exe) · [Download the source](https://github.com/unknow127/bells/raw/refs/heads/main/BellsSource.zip)

## Start with two accounts

1. Use Windows 10 or 11 with English text recognition (OCR) installed. Keep the game interface in English.
2. Load the game in both Roblox Player windows. Close any other Roblox sessions you don't want Bells to control. Use large or maximized windows so the sidebar and action buttons are fully visible.
3. Run `Bells.exe` once. All four tasks are enabled by default. Uncheck any you want to skip.
4. Bring the Roblox window you want checked first to the front. Let Bells move the mouse. Press **F8** before using the mouse yourself.
5. Look for **window 1 of 2** and **window 2 of 2** in the status line. Each window has its own present timer and saved job. A due present can change which window goes next.

To update, press **F9**, replace the old executable with the latest download and reopen it. Repeat on each laptop.

## Controls

| Control | What it does |
| --- | --- |
| **F8** | Pause or resume. The panel can move behind Roblox during all four checks. Pause to bring it back. |
| **F7** | Reset the rotation and saved job targets. |
| **F9** | Stop Bells and exit. |
| **Scan now** | Request a fresh Presents check across the detected windows. |
| **Fallback scan (min)** | Set the interval used when no MEDIUM timer is readable. The default is 20 minutes. |
| **Resume switch** | Return focus to the pending Roblox window. Resume with F8 first if paused. |

## What happens on each turn

1. **Presents** runs when due. Bells checks up to four slots, opens LARGE presents and clears STOLEN slots. It recognizes the highlighted STOLEN label and retries on the torn ribbon. If CLEAR cannot be confirmed, the other accounts continue and that window is due again in 45 seconds. It uses only the shortest readable MEDIUM countdown for that window. For example, MEDIUM at 12 minutes wins over MEDIUM at 28 minutes even if SMALL has 1 minute left. Bells scans all windows before starting Jobs. The LARGE countdown shows the window with the earliest readable MEDIUM timer. When it expires, Bells finishes the current click, interrupts Jobs and checks that window for LARGE. It then resumes the saved job by title. A pending deposit can delay the switch. If the expected gift is late, Bells makes one follow-up check after 10 seconds. Scan indicates a fallback check. If the page times out or no gifts can be confirmed, Bells schedules a retry for that window in 45 seconds.
2. **Bank** targets DEPOSIT ALL at 200B or more in ON HAND cash. Bells checks ON HAND before and after hovering over the left DEPOSIT ALL button. After clicking, it requires two consecutive readings below 200B, including any money earned immediately after depositing. If the header is unreadable, Bells opens Bank to check ON HAND directly. It reads individual digits and validates comma groups, with Windows OCR as a fallback. Unreadable balances are retried later.
3. **Jobs** starts when the orange ENERGY bar says FULL. Bells verifies the DO JOB text before each click and focuses on one unfinished job per window until all three medals are earned. READY IN or insufficient energy ends the current attempt. If the result stays unclear, Bells saves the title and retries on a later turn.

4. **Fight** runs only between checks. With Fight enabled, Bells checks Bank and Jobs again 30 seconds after a window finishes its turn. A due present takes first place. Bells avoids starting fights in the last six seconds before a scheduled scan and closes an open result before switching. It selects visible ATTACK rows from the top, skips WAIT and unreadable opponents, and keeps a 30-second cooldown per opponent per window after the result closes. It uses TAP TO SKIP and DONE and ignores ATTACK BACK. Turn Fight off to stop new fights. Do not run the standalone Auto Fight at the same time.

With Fight off, Bells may click a verified blank area of the header after 14 minutes without a macro click. Disconnections are still possible.

## Optional Discord reports

Use a private channel. Paste its webhook URL into Bells, click **Test Discord (text only)** and check the channel. Enable the Discord checkbox for LARGE claims and stolen presents. Reports can include the full game window, including visible names and overlays. The URL lasts for the current session only. Keep it out of screenshots, issues and source files.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Only one window appears | Make sure both accounts are in separate Roblox Player windows. Two browser tabs alone won't work. Bring Roblox forward and press F7 to refresh the rotation. |
| Switching stops | Release the mouse, bring Roblox forward and use **Resume switch**. |
| Jobs keeps retrying | Check for orange FULL energy and make sure the job title, medals and entire DO JOB button are visible. Use F7 if the saved target no longer exists. |
| Buttons are missed | Pause, clear overlays and maximize the game. Layout or display scaling changes can affect recognition. |

## Build from source

Extract `BellsSource.zip` and keep the PNG templates beside `MacroSuite.cs` and `Fight.cs`. Open PowerShell in that folder and run `.\BuildSuite.ps1`. The script uses the 64-bit .NET Framework compiler and Windows metadata to create `Bells.exe` in the same folder.

