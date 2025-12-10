# 🔧 Troubleshooting

Here are solutions to common issues users might face.

### 1. The "Glass" (Blur) effect isn't working
*   **Cause:** You might be on an older version of Windows or have transparency disabled.
*   **Solution:**
    1.  Ensure you are using **Windows 10** or **Windows 11**.
    2.  Go to Windows Settings > Personalization > Colors.
    3.  Turn **ON** "Transparency effects".
    4.  Restart FocusGuard Pro.

### 2. App Blocking isn't working
*   **Cause:** The window title might not match.
*   **Solution:**
    1.  Open the app you want to block.
    2.  Go to FocusGuard **App Manager**.
    3.  Click **"Refresh"**.
    4.  Find the app in the list and toggle it ON.

### 3. The Timer stops when I minimize the app
*   **Status:** Fixed in v11.6.
*   **Solution:** Update to the latest version. The app now runs on a background thread and persists even when minimized to the System Tray.

### 4. Installer says "File in use"
*   **Cause:** FocusGuard is running in the background.
*   **Solution:** The v11.6 installer attempts to auto-close the app. If that fails, check your System Tray (bottom right icons), right-click the Shield icon, and select **Quit**.