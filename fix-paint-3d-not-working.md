# Fix Paint 3D Not Working

The common Paint 3D failures and the fixes that solve them. Work in order and stop when the app behaves again.

## The app opens, then closes at once

1. Restart the PC using the Restart option, not Shut down. Windows keeps part of the system running after a shut down, and a real restart clears stuck processes.
2. Run Windows Update, install everything waiting, then restart again.
3. Open Settings, Apps, Installed apps, Paint 3D, Advanced options. Click Repair first. If the app still fails, go back to the same screen and click Reset.
4. Still failing? Right click Start, open Terminal (Admin), run sfc /scannow, restart, and test again. This repairs damaged Windows files that Store apps depend on.

## The canvas or the 3D view is black or frozen

This is almost always the graphics driver. Open Device Manager, expand Display adapters, right click your card, and update the driver. If Windows says the best driver is already installed, get the newest driver straight from Intel, NVIDIA, or AMD, install it, and restart.

## The app works but will not save

Check the free space on drive C. Under 2 GB free is a common cause of save failures. Also check that your Pictures folder is not read only for your account. If you moved Pictures to OneDrive, make sure the folder is fully downloaded to the PC, not cloud only, because the app cannot open or save files that are not really there.

## Pictures open in the wrong app

Right click a picture, choose Open with, then Choose another app, pick Paint 3D, and tick Always. Do it once for PNG and once for JPG, or set both at once in Settings, Apps, Default apps.

## It works on another account but not on yours

Your Windows user profile is damaged, and repairing the app will not fix that. The clean fix is a new user profile: move your files across and use the new account.

The full guide, with a picture for every step and a table of which fix solves which problem, is on GetPaint3D: https://getpaint3d.com/
