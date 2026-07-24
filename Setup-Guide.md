> [!caution]
> - Flywheel is still experimental software.
> - Use it at your own risk.
> - Do not use it while driving.
> - I am not responsible for bricked headunits.

## Check compatibility

Before installing, you may want to verify that your device is capable of running Flywheel:
- [Phone compatibility](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Phone-Compatibility)

## Downloading

Flywheel does not currently have any stable releases. You can try a debug pre-release .apk file [from the releases tab](https://github.com/Benjamin-Wiegand/Flywheel/releases).

These apk files are signed and should be normally installable. Unfortunately, this may change soon on certified Android devices due to [new upcoming restrictions](https://keepandroidopen.org/).

## Special access

On Android 15 and above, if you installed an APK from the releases tab, you may need to go to [Settings > Apps > Flywheel > 3 dot menu > Special App Access] before Android will let you grant some of Flywheel's permissions.

## Elevated privileges

The current development snapshot of Flywheel requires elevated privileges in some form (either through root or ADB). This is because Flywheel's car UI embeds other applications on your phone to be used through Flywheel.

If your device is not rooted or you are unsure, see the [Shizuku](#Shizuku) section.

If your device is rooted, you won't need to change anything.

### root
Flywheel uses root mode by default. 

Root mode requires your phone to be rooted with Magisk, KernelSU, or some other root solution which provides a `su` binary. If you don't know what any of that means, you device probably isn't rooted.

To enable root mode:
1. Open Flywheel
2. Expand the 3 dot menu and tap "Settings"
3. Change "Privilege mode" to "root"

You may need to manually grant root access to Flywheel from within your root manager if it doesn't ask for it.

### Shizuku
Use this mode if your phone isn't rooted.

Shizuku mode has some limitations:
- On some phones, connecting anything over USB will cause Shizuku to die. Flywheel adds a grace period in this mode to allow time to re-launch Shizuku. (Please note that starting Shizuku usually requires a WiFi network!)
- Apps that use FLAG_SECURE will not be viewable on the car display. This is a permission limitation of the ADB Shell.
- Shizuku, and by extension Flywheel, will not work after a reboot until you start Shizuku again.

To enable Shizuku mode:
1. [Install](https://shizuku.rikka.app/download/) and [set up](https://shizuku.rikka.app/guide/setup/) Shizuku if you haven't already.
2. Open Flywheel
3. Expand the 3 dot menu and tap "Settings"
4. Change "Privilege mode" to "Shizuku"

You may need to manually grant Shizuku access to Flywheel from within Shizuku if it doesn't ask for it.

## Disable Android Auto

If the Android Auto app is installed and enabled on your phone, it will try to take over the USB connection.

It might look something like this when you try to connect:

<img width="198" height="420" alt="image" src="https://github.com/user-attachments/assets/587108d6-2021-420e-9bd7-bb16e99826f1" />
<img width="198" height="420" alt="image" src="https://github.com/user-attachments/assets/b170c3d1-c745-4082-baa2-4322f06323ba" />

This will prevent Flywheel from being able to connect to your car. 

To disable Android Auto:
1. Go to [Settings > Apps > All apps]
2. Find Android Auto in the list. You may have to select "Show system" from the 3 dot menu.
3. Use the "Disable" button.

You can re-enable Android Auto at any time through the same menu.

## Connecting your car

### Over USB
Currently, the only supported connection mode is USB.

By default, you will have to **unlock your phone before connecting your car over USB**. This is for security, as Flywheel's UI allows full access to your phone as if it was unlocked.

#### First time connection
After connecting for the first time, you may get a prompt like one of these:

<img width="420" height="251" alt="image" src="https://github.com/user-attachments/assets/99a5b959-bbb9-4db3-872c-c0eb8d22d04d" />
<img width="420" height="295" alt="image" src="https://github.com/user-attachments/assets/5b8c43ba-6a8a-4f2e-9ce2-2eb38e1a9e64" />

These prompts allow you to grant Flywheel permission to connect to your car over USB.

If you see the Android Auto app pop up instead, please see [disabling Android Auto](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#disable-android-auto) in the setup guide.

### Wirelessly

> [!caution]
> Wireless support in Flywheel is experimental, and security is not guaranteed.

Prerequisites:
- you must pair your car over Bluetooth via your phone settings
- your device must support peer-to-peer WiFi
- Android 10+ is currently required
- only Android 12+ can currently use auto-connect

You can try it by using the "setup bluetooth auto-connect" and "force connect bluetooth" options in the 3 dot menu on the Debug screen.

## Keys and Certificates

Some (usually official/OEM) headunits may require certificates and keys which are endorsed by Google. These are not included in Flywheel, and must be manually imported.

For more information, see [the Certificates and Keys page](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Certificates-and-Keys).

## It works, what now?

Please consider [submitting a compatibility report](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Headunit-Compatibility#submitting-a-compatibility-report) for your headunit model if it isn't already listed.

## It doesn't work, what can I do?

Please check out the [troubleshooting guide](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Troubleshooting). 
If it still isn't working, please [submit a bug report](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).
