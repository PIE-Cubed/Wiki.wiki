# The radio can be fun to program

Each season usually has an updated radio configuration utility with new firmware for the radio. At the start of the season, use the Load Firmware option.
If the radio needs a new name, is coming back from a competition, or hasn't been used in a while, use the Configure option.

Often times, configuring the radio will throw a bridge error. The ethernet adapter is expected to have a certain IP address, which it does not have. One of the other adapters (wifi, bluetooth, etc.) probably has this IP address. You can start by going to Control Panel --> Network and Internet --> Network Connections and disabling Wi-Fi and Bluetooth, then trying to configure the radio again. If this doesn't work, manually copy the IP address from the error message, go to Ethernet properties in the same control panel page as before, select IPv4 (not the checkbox), go to properties, select "Use the following IP address", and enter the IP address from the error message. If the error persists, open Device Manager --> Network adapters, and disable all of them. Set the IP address of the ethernet adapter again.

If you still need help, go to Chief Delphi's page: https://www.chiefdelphi.com/t/frc-radio-not-working/423628/6
