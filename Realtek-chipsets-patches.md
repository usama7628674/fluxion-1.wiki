## Linux Driver for USB WiFi Adapters that are based on the RTL8811CU, RTL8821CU and RTL8731AU Chipsets.
[Look for latest and stable driver here](https://github.com/morrownr/8821cu-20210118)

## Linux Driver for USB WiFi Adapters that are based on the RTL8812BU and RTL8822BU Chipsets.
[Look for latest and stable driver here](https://github.com/morrownr/88x2bu-20210702)

## Linux Driver for USB WiFi Adapters that are based on the RTL8811AU and RTL8821AU Chipsets.
[Look for latest and stable driver here](https://github.com/morrownr/8821au-20210708)

## Linux Driver for USB WiFi Adapters that are based on the RTL8812AU Chipset.
https://github.com/morrownr/8812au-20210629

## For users rocking an old realtek adapter based on rtl8187 chipset you need to patch the driver to support master mode and packet injection.
https://github.com/xpz3/backports-rtl8187

Follow the installation instructions of driver, respectively.

**Note: Realtek chipsets are problematic and you might experience errors while running fluxion. In addition to that, realtek chipsets do not support virtual interface (VIF) necessary to split the interface and run injection and access point(AP) at the same time. You must have 2 adapters if you're using realtek chipset with fluxion, one adapter for AP and one for injection.**
