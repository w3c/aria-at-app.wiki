# Background

This document serves as an update / instructional document for various stakeholders in this project, when it comes to working with the Android Results Capture Prototype currently deployed to the [sandbox environment](https://aria-at-app-sandbox.bocoup.com).

The deployed changes involves work from:
* w3c/aria-at (talkback-prototyping branch - [PR#1258](https://github.com/w3c/aria-at/pull/1258))
* w3c/aria-at-app (talkback-prototyping branch - [PR#1433](https://github.com/w3c/aria-at-app/pull/1433))
* [bocoup/aria-at-talkback-capture](https://github.com/bocoup/aria-at-talkback-capture)

Previous discussions:
* [aria-at-app#1367: Questions on Mobile ATs Screen Reader Capture approach](https://github.com/w3c/aria-at-app/issues/1367) (ongoing)
* [aria-at-app#1315: Potential Approaches for capturing output to support manual testing on mobile](https://github.com/w3c/aria-at-app/issues/1315#issuecomment-2685946257) (outdated)

# Flow of Content

## aria-at

For test authors and admins, the work from [aria-at#1258](https://github.com/w3c/aria-at/pull/1258) adds:
1. a collection of sample, but likely gesture commands to [`commands.json`](https://github.com/w3c/aria-at/blob/c70064c2cc8ce3e21a3e6107a16d453962b9989e/tests/commands.json)
2. TalkBack for Android specific metadata, assertion tokens and instructions like the other ATs, in [`support.json`](https://github.com/w3c/aria-at/blob/c70064c2cc8ce3e21a3e6107a16d453962b9989e/tests/support.json). This is also sample data but may be closed to truth because of how it was sourced
3. a sample [`talkback_android-commands.csv`](https://github.com/w3c/aria-at/blob/c70064c2cc8ce3e21a3e6107a16d453962b9989e/tests/alert/data/talkback_android-commands.csv) for the `alert` test plan

This is viewable in the aria-at [PR Preview here](https://deploy-preview-1258--aria-at.netlify.app/tests/alert/test-03-triggeralert?at=talkback_android).

After importing the aria-at branch's changes into the sandbox, that is viewable in ARIA-AT App [here](https://aria-at-app-sandbox.bocoup.com/test-review/82) (take note of the TalkBack for Android filter button)

## aria-at-app

For testers and other users, navigate to the [Test Queue](https://aria-at-app-sandbox.bocoup.com/test-queue), under the Alert Example h2, expand the V25.04.29 disclosure and there should be a TalkBack for Android + Chrome for Android row item.

You can Start Testing if assigned or Open the Run as another tester or simply View Tests if signed out.

**NOTE: The following steps 2 and 3 below aren't possible today (unless running the project locally) because of the [described challenges](#challenges) later in this document.**

The intention of this run would be for a user to:
1. Perform the [Android Device Preparation setup](#android-device-preparation) below
2. Click the 'Open Test Page on Android Device' button:
	1. This would enable TalkBack on the Android device
	2. This would open the example test page in Google Chrome on the Android device
	3. This would immediately start a "listener" which waits for the "Run Test Setup" button on the example test page to be activated.
	4. When the user activates the "Run Test Setup" button, as they move through the example with the instructed commands, the utterances from TalkBack are being captured through a web socket. When the user gets to the end of the example (which is also uttered) or the Android device's browser window is closed, the utterances would be copied to their connected computer's clipboard
	5. (Optional) Close the Android device's browser tab of the example page
3. Paste the content currently on the connected computer's clipboard into the relevant output `<textarea>`

The following screenshot shows the TalkBack utterances being displayed in a debug view on the Test Run page. It also shows the messages being received through the WebSocket in the Browser's Console:

![screenshot showing a snippet of captured TalkBack utterance on screen in Test Run page for alert example](https://github.com/user-attachments/assets/ceadfb68-298c-4707-917b-bba5ff374ee2)

## aria-at-talkback-capture

This [work](https://github.com/bocoup/aria-at-talkback-capture) powers the Android device administration through [Android Debug Bridge (ADB)](https://developer.android.com/tools/adb). 

### Challenges

ADB being the underlying technology for the device's and TalkBack's administration works through devices being physically connected to the machine. This was a known limitation. The plan is to have a lightweight local adb proxy set up that would be called from the deployed environment (sandbox), to allow the steps above to work. Getting that set up to be as minimal as possible requires a bit more work before external feedback is sought.

# Android Device Preparation

## Step 1: Enable Developer Options

1. Open the Settings app on your Android device
2. Scroll down and tap "About phone"
3. Find "Build number" (On some devices, this may be under "Software information")
4. Tap "Build number" 7 times quickly (You may be prompted to enter your PIN, password or pattern)
5. A toast message will appear saying "You are now a developer!". If this was already done on the device, instead you will get a toast message which says "No need, you are already a developer."

## Step 2: Turn On USB Debugging

1. Go back to the main Settings screen.
2. Scroll down and tap "System" (on some devices, you may see "Additional settings" or just "Developer options" here).
3. Tap "Developer options".
4. Some devices may have a "Use developer options" toggle at the top of this page. Make sure to enable that.
5. Scroll down to the "Debugging" section.
6. Toggle "USB debugging" on.
7. A confirmation dialog will appear. Tap "OK" to confirm.

## Step 3: Connect to Your Computer

1. Plug your device into your computer using a USB cable.
2. You should see a prompt on your Android asking: "Allow USB debugging?"
3. Tap "Allow" and optionally check "Always allow from this computer if you don’t want to be prompted again.

## Step 4: Perform actions on ARIA-AT App Android Results Capture Prototype

* Note: Google Chrome for Android MUST be installed on the device before continuing. That can be downloaded from the [Google Play Store (Google Chrome)](https://play.google.com/store/apps/details?id=com.android.chrome).
* Note: TalkBack for Android MUST be installed on the device before continuing. That can be downloaded from the [Google Play Store (Android Accessibility Suite)](https://play.google.com/store/apps/details?id=com.google.android.marvin.talkback).

# Takeaways

For users:
1. How practical is this suggested workflow?
2. What difficulties are there with this suggested workflow?

Please add your feedback to this [Github issue](https://github.com/w3c/aria-at-app/issues/1444).

For implementors:
1. If this workflow is practical, identifying what can similarly be done for future iOS needs?
2. How can we go about removing the need for extra touchpoints such as activating USB Debugging and local proxy needs?