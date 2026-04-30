
Please read through this section before [reporting a bug](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).

## Android Auto keeps opening instead

Please consult the setup guide for [how to disable Android Auto](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#disable-android-auto).

## Flywheel fails to connect
Check the logs under [3 dot menu > Debug] for specific connection errors. There is no UI for it yet.

1. Try [importing official Android Auto keys and certificates](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#keys-and-certificates).
2. If you have expired Android Auto keys and certificates, try setting the date back on your headunit to before they expired.
3. Try using the self-signed keys by disabling "Use imported keys".
4. If you're using root mode, ensure you haven't denied Flywheel superuser access. Alternatively, [try Shizuku mode](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#shizuku).

If the above doesn't work, please [report a bug](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).

## Touch input isn't working

### Android 9 and below

Unfortunately, touch input doesn't work on Android 9 and below yet. This is a known limitation due to the way touch inputs are being injected by Flywheel.

### Android 10 and above

1. Try turning your screen on and/or unlocking your phone. Some versions of Android stop accepting touch inputs when the screen is off.

If the above doesn't work, please [report a bug](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).

## Notifications aren't being read aloud

When on-screen notifications are tapped, they are supposed to be read aloud with the default text-to-speech engine configured on your device. 

If you hear nothing, you may not have the default TTS engine configured correctly:
- The most common cause is not having any TTS engine installed at all, since Google's TTS engine is typically removed when de-Googling, leaving nothing.
- Another common cause is not having properly selected and set up the TTS engine in your device settings. 

### Installing a TTS engine

Personally, I still use [eSpeak](https://f-droid.org/en/packages/com.reecedunn.espeak/) due to its simplicity, consistency, and reliability, but with a reasonably fast phone you can get significantly higher quality dictation from [some of the other](https://search.f-droid.org/?q=TTS) [TTS engines on F-Droid](https://search.f-droid.org/?q=text-to-speech).

After installing and possibly opening and configuring your app of choice:
1. Go to [Settings > Accessibility > Text-to-speech output]
2. Change the "Preferred engine" to the engine you want to use
3. Use the "Play" button to make sure it works (you may have to exit and re-open the Text-to-speech output settings first).

## Report a bug

If your issue wasn't mentioned here or the advice didn't work, please [submit a bug report](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).

