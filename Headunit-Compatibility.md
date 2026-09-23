> [!warning]
> I have no idea how your specific car/headunit will react to communications from this app. Be prepared for unforeseen consequences.

> [!note]
> Some headunits **may** work with Flywheel's self-signed keys. If not, then you may need to [import extracted keys](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#keys-and-certificates).

## Submitting a compatibility report

If your headunit isn't listed, you accept the risks, and you want to help, please [open an issue](https://github.com/Benjamin-Wiegand/Flywheel/issues/new/choose) for a headunit compatibility report.

## Compatibility

### OEM Headunits

- 2021-2024 Nissan Kicks SV/SR
    - Model number: PN-4300
    - Software type: Proprietary
    - Software version: 432
    - Connection method: USB
    - Authentication: Works with both self-signed and imported keys. Date is adjustable.
    - Notes: Only tested outside of a car, I don't have the car, just the stereo.
    - Tested by: [Benjamin Wiegand](https://github.com/Benjamin-Wiegand)

- 2022 GMC Sierra 1500 (13.4" touch screen version)
    - Software Version: ?
    - Software type: Android Automotive OS / Google built-in
    - Authentication: Works with imported keys. Self-signed keys untested.
    - Connection method: USB (wireless untested)
    - Unsupported features: AAC audio (works with PCM)
    - Tested by: [Nick](https://github.com/4channel)

- 2022-2025 Jeep (Grand) Wagoneer
    - Software Version: UConnect OPM1.171019.025
    - Software type: Android / Stellantis
    - Authentication: Requires imported keys.
    - Connection method: USB (wireless untested)
    - Unsupported features: AAC audio (works with PCM)
    - Notes: 
        - Reports to be "Stellantis R1H", perhaps Flywheel may work with other Stellantis cars?
        - The Wagoneer appears to use the same software as the Grand Wagoneer
        - Reports Android version number but not marketed as "Google built-in"
        - Didn't have access for long enough to confirm if the date is adjustable for authentication
    - Tested by: [Benjamin Wiegand](https://github.com/Benjamin-Wiegand)

- 2020 Hyundai Elantra
    - Model number: ADPE
    - Software type: Proprietary
    - Software Version: ADPE.USA.SOP.V120.201013.STD_H
    - Authentication: Requires imported keys. Date is adjustable.
    - Connection method: USB
    - Tested by: [syboxez](https://github.com/syboxez) | [link](https://github.com/Benjamin-Wiegand/Flywheel/issues/4)

### Wireless adapters

- [AAWireless TWO](https://www.aawireless.io/en/products/aawireless-two)
    - Works with self-signed keys if passthrough is disabled

### Emulators

These emulators work with Flywheel's auto-generated self-signed keys unless otherwise noted

- [OpenAuto](https://github.com/f1xpl/openauto/) (FOSS, not maintained)
- [Headunit Revived](https://github.com/andreknieriem/headunit-revived/) (FOSS)
    - in Headunit Revived: use H.264, disable AAC
    - in Flywheel: disable "Frame rate optimization" under video settings
- [Headunit Reloaded](https://xdaforums.com/t/android-4-1-headunit-reloaded-for-android-auto-with-wifi.3432348/) (paid, proprietary)
- [Desktop Head Unit](https://developer.android.com/training/cars/testing/dhu) (free, proprietary)
    - Requires [extracted keys](https://github.com/Benjamin-Wiegand/Flywheel/wiki/Setup-Guide#keys-and-certificates)
    - intended for developers, not ideal for normal usage
