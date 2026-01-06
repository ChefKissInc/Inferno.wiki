Welcome to Apple Silicon emulation.

> [!CAUTION]
> This is a free and open-source project, now entirely funded by its users (no sponsors).
> Please consider donating/tipping to keep Apple Silicon emulation free and open as it should be.
> See details in the page footer.

<p float="left">
<img width="33%" alt="Screenshot 2026-01-06 at 19 43 26" src="https://github.com/user-attachments/assets/975ba1c9-eeba-4f5f-917a-dfa4b82550ae" />
<img width="33%" alt="Screenshot 2026-01-06 at 19 50 56" src="https://github.com/user-attachments/assets/73038f58-a9a4-4f8a-84c7-c71344f333e8" />
<img width="33%" alt="Screenshot 2026-01-06 at 19 43 55" src="https://github.com/user-attachments/assets/30d5e2f7-6e22-4aaf-b7b2-0e1a77640c73" />
</p>


## Supported Devices

- iPhone 11 (boots to SpringBoard)
- iPhone 6s Plus (boots, doesn't restore, no UI)

## Planned Device Support

- ARM Macs
- iPads
- Other/All iPhones
- Maybe Apple TVs, and other misc Apple devices.

## Features

- IPSW Restore using libimobiledevice/idevicerestore via companion VM
- Reverse-tethering using libimobiledevice via companion VM
- Display
- MultiTouch
- Secure Enclave emulation (SEP ROM + SEP Firmware)
- DART IOMMU
- Brightness stub
- SmartIO DMA
- Always-On Processor
- Software rendering enabled via simple filesystem patches
- SecureROM emulation

## Currently-Planned/WIP Features

- Hardware scaler (upcoming)
- Baseband (WIP)
- Audio (WIP)
- IPSW Restore without companion VM

## Supported iOS Versions

- iOS 14.0b5

## Upcoming iOS Version Support

- iOS 13
- all iOS 14
- iOS 15
- iOS 16
- iOS 17
- iOS 18
- iOS 26