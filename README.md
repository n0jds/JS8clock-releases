# JS8clock

**Keep your PC's clock accurate using the JS8 stations you already hear, with no internet or GPS needed.**

JS8 only decodes when your clock is within about two seconds of everyone else's. Normally that means internet time or GPS is required to maintain clock accuracy. JS8clock reads JS8Call's ALL.TXT, works out how far off your clock is from the stations you're decoding, and nudges the clock when they agree it has drifted. That's handy in the field, during an outage, or anywhere without internet. 

It never talks to JS8Call directly and never transmits. It only reads the ALL.TXT file.

## Download

Go to **[Releases](../../releases/latest)** and download `JS8clock-<version>-Setup.exe` (Windows 10 or 11, 64-bit).

This is a **test build** for a small group of testers.

## Install

1. Run the Setup file. Windows may show a blue **"Windows protected your PC"** box, because the installer isn't signed. Click **More info**, then **Run anyway**.
2. Click **Yes** when Windows asks for permission, and finish the installer.
3. Start **JS8clock** from the Start menu. Click **Yes** again: it needs admin rights so that it can set the clock. That's also why its icon shows a small shield.

It starts in **Watch only** mode, which shows how far off your clock is but never changes it. Watch it for a while first.

## Letting it set the clock

1. Turn off Windows' own time sync: Settings > Time & language > Date & time > **Set time automatically** = Off.
2. Close any other time program, such as Dimension 4, Meinberg NTP, BktTimeSync or NetTime, and stop it starting with Windows. JS8clock warns you if it sees one running.
3. In JS8Call, leave automatic time drift off and the drift at 0.
4. In JS8clock, change Mode to **Correct the clock**.

The **Help** button in the app opens the full instructions.

There's also **Set from WWV…**, which sets the clock once from a WWV broadcast on your radio. It's useful when the clock is far off and JS8 can't decode at all.

## Updating

Run the new Setup file over the old one. Your settings and logs are kept.

## Uninstalling

Settings > Apps > Installed apps > JS8clock > Uninstall. Then turn **Set time automatically** back on.

## Reporting problems

Please include your log file. Open it from **Start menu > JS8clock settings and logs**, attach `js8clock.log`, and add a sentence on what you saw. Open an [issue](../../issues) or send it straight to the person who shared this link with you.

Tested with JS8Call 2.2.0, 3.0.3 and JS8Call Plus.
