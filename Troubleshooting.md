
Please read through this section before [reporting a bug](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).

## Android Auto keeps opening instead

Please consult the setup guide for [how to disable Android Auto](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#disable-android-auto).

## Flywheel fails to connect
Check your notifications for any specific error messages from Flywheel.

For more detailed information, check the logs under [3 dot menu > Debug].

### Authentication error
You may have to [import official Android Auto certificates and keys](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Certificates-and-Keys).

If you have an expired certificate, you may be able to set the date back on your headunit to before it expired as a workaround.

### SSL/TLS handshake error
If you're using imported keys, they may be corrupted or invalid. 

If you are using self-signed keys, you may need to follow the steps for an [authentication error](#authentication-error).

If you get the same error with both, it may be a bug or an unexplored edge case. Please follow the steps for [reporting a bug](#report-a-bug).

### Nothing happens (no error)

Try rebooting your phone, checking the cable, etc. If nothing works, please [report a bug](#report-a-bug).

### Something else

Please follow the instructions in the error message, if any. If there are none, or they don't work, follow the steps for [reporting a bug](#report-a-bug).

## Touch input isn't working

### Android 9 and below

Unfortunately, touch input doesn't work on Android 9 and below yet. This is a known limitation due to the way touch inputs are being injected by Flywheel.

### Android 10 and above

Try turning your screen on and/or unlocking your phone. Flywheel has a setting called "Prevent display sleep while connected" which is supposed to keep the display on, as touch inputs may stop being accepted when the screen is off. This is usually the case even if your phone has an "always-on-display".

If the above doesn't work, please follow the steps for [reporting a bug](#report-a-bug).

## Notifications aren't being read aloud

When on-screen notifications are tapped, they are supposed to be read aloud with the default text-to-speech engine configured on your device. If you've flashed AOSP, LineageOS, or some other de-Googled ROM on your phone, you will probably need to set one up.

### Installing a TTS engine

Personally, I still use [eSpeak](https://f-droid.org/en/packages/com.reecedunn.espeak/) due to its simplicity, consistency, and reliability, but with a reasonably fast phone you can get significantly higher quality results from [some of the other](https://search.f-droid.org/?q=TTS) [TTS engines on F-Droid](https://search.f-droid.org/?q=text-to-speech).

### Setting it as the default
After installing and possibly opening and configuring your app of choice:

1. Go to [Settings > Accessibility > Text-to-speech output]
2. Change the "Preferred engine" to the engine you want to use
3. Use the "Play" button to make sure it works (you may have to close and re-open Settings first).

## Report a bug

If your issue wasn't mentioned here or the advice didn't work, you can try searching [the issue tracker](https://github.com/Benjamin-Wiegand/Flywheel/issues) to see if anyone else has the same problem and possibly a temporary solution until it's fixed.

Otherwise, please [submit a bug report](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose). If possible, please include a [log recording](#recording-logs) along with a detailed description of the issue in your bug report to make it easier to identify and fix.

### Recording logs

Logs can be recorded within Flywheel from the debug menu.

1. Go to the debug menu [3 dot menu > Debug] and press the "start recording" button.
2. Optionally, enter a custom name for the recording in the dialog.
3. Reproduce the issue.
4. When done, press the "stop recording" button in the debug menu.

To view or export log recordings, select the "Log Recordings" button from the debug menu (it may be in the 3 dot menu). From there you can tap the specific log recording and select "export" to save it via a file browser.