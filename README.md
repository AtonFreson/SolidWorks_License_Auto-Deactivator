# SolidWorks License Auto-Deactivator

Install once per PC. Each Windows user gets a watcher when they sign in. When the last copy of SOLIDWORKS closes, the watcher opens the SOLIDWORKS Product Activation wizard, selects all licenses and leaves the result visible for you to check.

**To cancel deactivation, hold Space while SOLIDWORKS closes until you see the cancellation message.** The wizard still opens. You can finish manually or close it. The watcher skips automation if a wizard is already open. It cannot complete the wizard during Windows shutdown or a crash.

## Installation

1. [Download the latest installer](https://github.com/AtonFreson/SolidWorks_License_Auto-Deactivator/releases/latest/download/Installer-SolidWorks_License_Auto-Deactivator.vbs). Double-click the `.vbs` file and approve the Windows administrator prompt.
2. Enter the main SOLIDWORKS Corp folder, such as `C:\Program Files\SOLIDWORKS Corp 2025`. Press Enter to accept the folder shown.
3. Wait for the installation confirmation. The installer registers one task for the PC and starts the watcher in signed-in desktop sessions. Other users don’t have to run the installer.

The installer builds a small Windows application that runs the PowerShell watcher without opening a terminal. The `SWActivationWatcher` scheduled task runs with each signed-in user’s normal permissions. Windows is configured to retry a failed task up to ten times at one-minute intervals. Unlocking Windows also starts the watcher if it has stopped. After a restart, the watcher waits to see SOLIDWORKS running and then closing before it opens the wizard.

## Check the watcher

Open `%LOCALAPPDATA%\SWActivationWatcher.log` in the account you want to check. Each startup records the user, session and process ID. Look for the entries when SOLIDWORKS opens and closes, followed by a skipped action or wizard launch. The wizard itself shows whether deactivation succeeded.

### Additional information:

The script tracks multiple instances of SolidWorks and only deactivates the license if they are all exited.

If another Windows user still has SOLIDWORKS open, you’ll see a message asking you to have them close it too. The license stays active. When the last user closes SOLIDWORKS, the wizard runs on their desktop even if your message is still open.

- The `Scripts` subfolder inside your SOLIDWORKS Corp directory contains `SWActivationWatcher.exe`, `SWActivationWatcher.ps1` and a lock file that coordinates simultaneous closes.
- To adjust the timing, edit `pollSeconds` and `windowDelay` in the installed script as an administrator and sign out and back in. Reinstalling replaces edits to that script.
- If your activation wizard uses a different language, edit the button labels near the top of the installed script. Match both `Next >` labels and the `Select All` label to the text shown in your wizard.

![Next button in the English SOLIDWORKS activation wizard](https://i.imgur.com/KPhdSvo.png)
