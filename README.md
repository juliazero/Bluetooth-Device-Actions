# Bluetooth Device Actions

A Windhawk mod for Windows 11 that adds direct Bluetooth device actions to Quick Settings, including game controllers and other devices for which Windows normally does not expose a connect or disconnect button.

![Expanded Bluetooth device actions and context menu (English-translated preview)](assets/bluetooth-device-actions-preview.webp)

_English-language preview adapted from a screenshot._

## Features

- Click a Bluetooth device in Quick Settings to expand its available actions.
- Connect devices that support native Windows connection actions; disconnect connected devices without removing their pairing.
- Pair new devices using the native Windows pairing flow.
- Remove paired devices directly, without a confirmation prompt.
- Right-click a device to access its available actions and device settings.
- Expose disconnect actions for connected paired non-audio Bluetooth devices in Windows Settings, while preserving native connection actions.
- Native XAML controls, system-localized labels and matching menu icons.
- Localized connection, disconnection and removal progress in Quick Settings.

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk and select **Create a New Mod**.
3. Replace the editor contents with [bluetooth-device-actions.wh.cpp](bluetooth-device-actions.wh.cpp) from this repository.
4. Compile and enable the mod.

If you installed an earlier local version under the old ID, disable or remove it before installing this mod. Do not enable both copies.

## Compatibility

- Windows 11 x64, tested on build 26300 with Windhawk 1.7.3.
- Private Windows interfaces are resolved from symbols and validated at runtime. Other Windows builds may work if the required symbols and layouts are recognized. LE disconnect uses a private Bluetooth driver request and is enabled when the installed bthport.sys matches a recognized request layout. Driver implementations from Windows builds 22000, 22621, 26100 and 28000 were checked offline; other versions may also work. Unknown layouts are rejected.
- Devices without a native connection action, such as many game controllers, initiate connections themselves. The mod does not attempt synthetic SDP or GATT connections. Bluetooth Classic and Bluetooth Low Energy use different disconnect mechanisms; success depends on the device and its driver.
- Remove immediately removes the pairing. You will need to pair the device again before using it.

## Issues

When reporting a problem, include your Windows build, Windhawk version, Bluetooth device model, the action you attempted, and relevant Windhawk debug logs. Do not include personal device identifiers unless needed.

## Version

1.0.0 - initial public release.
