# Bells

Bells is a Windows macro that reads the Roblox game screen and controls the mouse. It checks Presents, Bank, Jobs and Bosses one account at a time.

**Using two accounts?** Open each account in its own Roblox Player window and run **one copy of Bells**. Bells detects the windows automatically. You do not need six accounts or an account-count setting.

[Download Bells.exe](https://github.com/unknow127/bells/raw/refs/heads/main/Bells.exe) · [Download the source](https://github.com/unknow127/bells/raw/refs/heads/main/BellsSource.zip)

## Start with two accounts

1. Use Windows 10 or 11 with English text recognition (OCR) installed. Keep the game interface in English.
2. Load the game in both Roblox Player windows. Close any other Roblox sessions you don't want Bells to control. Use large or maximized windows so the sidebar, level badge and action buttons are fully visible.
3. Run `Bells.exe` once. All four tasks are enabled by default. Uncheck any you want to skip.
4. Bring the Roblox window you want checked first to the front. Let Bells move the mouse. Press **F8** before using the mouse yourself.
5. Look for **window 1 of 2** and **window 2 of 2** in the status line. Each window has its own present timer and saved job. A due present can change which window goes next. A fight in progress can delay the switch.

To update, press **F9**, replace the old executable with the latest download and reopen it. Repeat on each laptop.

## Controls

| Control | What it does |
| --- | --- |
| **F8** | Pause or resume. The panel can move behind Roblox during all four checks. Pause to bring it back. |
| **F7** | Reset the rotation, saved job targets and completed boss lists. |
| **F9** | Stop Bells and exit. |
| **Scan now** | Request a fresh Presents check across the detected windows. |
| **Fallback scan (min)** | Set the interval used when no MEDIUM timer is readable. The default is 20 minutes. |
| **Resume switch** | Return focus to the pending Roblox window. Resume with F8 first if paused. |

## What happens on each turn

1. **Presents** runs when due. Bells checks up to four slots, opens LARGE presents and clears STOLEN slots. It recognizes the highlighted STOLEN label and retries on the torn ribbon. If CLEAR cannot be confirmed, the other accounts continue and that window is due again in 45 seconds. It uses only the shortest readable MEDIUM countdown for that window. For example, MEDIUM at 12 minutes wins over MEDIUM at 28 minutes even if SMALL has 1 minute left. Bells scans all windows before starting Jobs. The LARGE countdown shows the window with the earliest readable MEDIUM timer. When it expires, Bells finishes the current click, interrupts Jobs and checks that window for LARGE. It then resumes the saved job by title. A pending deposit or locked boss fight can delay the switch. If the expected gift is late, Bells makes one follow-up check after 10 seconds. Scan indicates a fallback check. If the page times out or no gifts can be confirmed, Bells schedules a retry for that window in 45 seconds.
2. **Bank** targets DEPOSIT ALL at 100B or more in ON HAND cash. Any readable amount below 100B ends the check, including money earned immediately after depositing. If the header is unreadable, Bells opens Bank to check ON HAND directly. It can count clearly separated digits and comma groups without OCR. Unreadable balances are retried later.
3. **Jobs** starts when the orange ENERGY bar says FULL. Bells verifies the DO JOB text before each click and focuses on one unfinished job per window until all three medals are earned. READY IN or insufficient energy ends the current attempt. If the result stays unclear, Bells saves the title and retries on a later turn.
4. **Bosses** requires a readable level of 180 or higher. If the purple 2X badge is active in the header, Bells goes straight to BOSSES. Otherwise it opens SAFEHOUSE and scrolls the main page to find the 90-minute 2X EXP card. A locked card skips combat for that turn. Bells moves the cursor slightly inside the button and rechecks the EXP arrow, label and CLAIM text before pressing. It stays on the same account when it clicks CLAIM and waits for either CLAIMED or the purple 2X badge before combat. If confirmation fails, it pauses on that window for review. If already claimed, it goes straight to BOSSES. It skips DONE TODAY rows, works from the top through Most Wanted and stays on that account until HOSPITAL or the end of the list.

After 14 minutes without a macro click in a window, Bells may click a blank area of the game header when it can verify the target. Disconnections are still possible.

## Optional Discord reports

Use a private channel. Paste its webhook URL into Bells, click **Test Discord (text only)** and check the channel. Enable the Discord checkbox for LARGE claims and stolen presents. Reports can include the full game window, including visible names and overlays. The URL lasts for the current session only. Keep it out of screenshots, issues and source files.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Only one window appears | Make sure both accounts are in separate Roblox Player windows. Two browser tabs alone won't work. Bring Roblox forward and press F7 to refresh the rotation. |
| Switching stops | Release the mouse, bring Roblox forward and use **Resume switch**. Check whether a boss fight is still running. |
| Jobs keeps retrying | Check for orange FULL energy and make sure the job title, medals and entire DO JOB button are visible. Use F7 if the saved target no longer exists. |
| Bosses never starts | Check the latest Bosses status in the Bells title bar. Verify the level badge is visible, the 90-minute reward is ready or claimed and the account is out of hospital. |
| Buttons are missed | Pause, clear overlays and maximize the game. Layout or display scaling changes can affect recognition. |

## Build from source

Extract `BellsSource.zip` and keep the PNG templates beside `MacroSuite.cs`. Open PowerShell in that folder and run `.\BuildSuite.ps1`. The script uses the 64-bit .NET Framework compiler and Windows metadata to create `Bells.exe` in the same folder.
