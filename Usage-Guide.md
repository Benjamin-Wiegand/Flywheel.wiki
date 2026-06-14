> [!caution]
> - Flywheel is still experimental software.
> - Use it at your own risk.
> - Do not use it while driving.
> - I am not responsible for bricked headunits.

## Setup

Please see the [Setup Guide](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide) for instructions on how to download and install Flywheel.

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

> [!warning]
> Wireless support in Flywheel is experimental, and has only been tested with emulators. 

Prerequisites:
- you must pair your car over Bluetooth via your phone settings
- your device must support peer-to-peer WiFi
- Android 10+ is currently required
- only Android 12+ can currently use auto-connect

You can try it by using the "setup bluetooth auto-connect" and "force connect bluetooth" options in the 3 dot menu on the Debug screen.

## The app drawer

The app drawer can be accessed directly from its icon on the dock:

<img width="128" height="99" alt="app drawer icon" src="https://github.com/user-attachments/assets/c37b422a-1ab1-4211-a7dc-5fddddb2d822" />

### App drawer categories

Depending on what apps were found on your system, the app drawer can show categories to make it easier to find typical apps for car usage.

![app drawer with categories](https://github.com/user-attachments/assets/37c28a81-e71a-444c-9d98-568e0e816495)

The "All Apps" category can be used to open any app on the phone if needed.

![all apps category showing all the apps on the phone](https://github.com/user-attachments/assets/82fa4e56-97ce-4873-b9f8-fcf26106cec3)

### Launching an app

Simply tap an app icon in the app drawer to launch the app. 

A new space will be opened for the app, visible in the dock:

![OsmAnd~ open in the dock](https://github.com/user-attachments/assets/03f6ff10-4bd5-443a-99a7-2924457f0995)

For apps that are already open, the behavior is one of the following:
- If the app is already open somewhere on the dock by itself (no split-screen), the first corresponding space will be selected.
- If the app is not open in the current space, Flywheel will jump to the first space containing the app.
- If the app is already open in the current space with another app in split-screen, the app will be duplicated into a new space by itself.


## The dock

### Spaces

The dock displays and allows control over your spaces.

Spaces have a specific set of properties:
- Only one space can be displayed at a time
- Only one instance of an app can be open at a time
- Spaces can have multiple unique apps in split-screen
- An app can be in more than one space, getting reconfigured when switching between them

![dock with some spaces open, one with split-screen](https://github.com/user-attachments/assets/5d684a15-c33f-4368-974a-288bac96514e)

![dock with some spaces open, one with split-screen. there is an app that's shared across a split-screen and a single space](https://github.com/user-attachments/assets/74c37ed3-9203-468a-bcd6-ca643d0e8c35)

### Pinned vs open spaces

The area for spaces in the dock is divided in two sections, marked by the divider in the image below:
- Pinned (left)
- Open (right)

![the dock with two spaces pinned and one open](https://github.com/user-attachments/assets/80f64e66-66a6-49e3-a05a-bafeffb87790)

#### Pinned spaces

Pinned spaces are persistent, meaning any spaces you pin are re-opened the next time you connect to your car.

#### Open spaces

Open spaces remain open on the dock for as long as the car stays connected and are closed after stopping Flywheel.

These spaces are in the order of most recently used, so selecting one moves it to the beginning of the section.

### Pinning/unpinning spaces on the dock

Spaces can be re-ordered, pinned, and unpinned by long-pressing and dragging them.

Similarly, app icons in the app drawer can be long-pressed, dragged, and pinned directly to the dock in a newly-created space (this also launches the app in the background):

![OsmAnd~ about to be pinned to the dock](https://github.com/user-attachments/assets/9e3ffa38-54ee-4f24-b53f-81d0f71f7f41)

### Modifying a space

Selecting the currently visible space in the dock reveals a splash-screen that can be used to modify the space.

![splash screen showing controls](https://github.com/user-attachments/assets/1103be3e-930b-4595-92bf-2446af3bb013)

The options provided for each individual app:
- close: Removes the app from the space. If there are no apps left in the space it gets deleted. If there are no other spaces with the app, the app gets closed.
- re-launch: Closes and re-launches the app.

The options provided for the whole space:
- split-screen: Allows adding another app to the space in split-screen.

#### Split-screen

Using the split-screen button will show you a list of your currently open apps to choose from:

![dialog showing open apps that can be added to split screen](https://github.com/user-attachments/assets/79407085-8d0b-496e-9b2a-2d52782f9c60)

Selecting an app that's in a space by itself (VLC, in this case) will cause both spaces to be "joined", leaving only one space with both apps.

![new split-screen with OsmAnd~ and VLC](https://github.com/user-attachments/assets/17a1ac5c-63a2-4229-8771-29e014754399)

## It works, what now?

Please consider [submitting a compatibility report](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Headunit-Compatibility#submitting-a-compatibility-report) for your headunit model if it isn't already listed.

## It doesn't work, what can I do?

Please check out the [troubleshooting guide](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Troubleshooting). 
If it still isn't working, please [submit a bug report](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose).