## When to Load Firmware and Configure

Each season usually has an updated radio configuration utility with new firmware for the radio. If the radio hasn't been configured for the current season, use the Load Firmware option, then the Configure option.
If the radio needs a new name or is coming back from a competition, use the Configure option.

## Troubleshooting

Often times, configuring the radio will throw a bridge error. The ethernet adapter is expected to have a certain IP address, which it does not have. One of the other adapters (wifi, bluetooth, etc.) probably has this IP address. You can start by going to Control Panel --> Network and Internet --> Network Connections and disabling Wi-Fi and Bluetooth, then trying to configure the radio again. If this doesn't work, manually copy the IP address from the error message, go to Ethernet properties in the same control panel page as before, select IPv4 (not the checkbox), go to properties, select "Use the following IP address", and enter the IP address from the error message. If the error persists, open Device Manager --> Network adapters, and disable all of them. Set the IP address of the ethernet adapter again.

When loading firmware you may get a NPF device name error immediately upon clicking the button, this is because of some issues in newer WinPCAP and that FRC Radio Configuration Utility uses a now unsupported version. To fix this, download and install nmap from https://nmap.org/download.html#windows. During the installation be sure to check and install WinPCAP API compatibility. After it installed restart the radio configure utility and try again.

If you still need help, go to Chief Delphi's pages:
    https://www.chiefdelphi.com/t/frc-radio-not-working/423628/6
    https://www.chiefdelphi.com/t/frc-radio-configuration-application-bug-error-finding-npf-device-name-for-adapter-solved/339143
