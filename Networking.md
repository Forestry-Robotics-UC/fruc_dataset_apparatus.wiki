
# Hotspot set-up
To create a new hotspot network, replace by your interface name, e.g. wlx28ee520b0419:

`nmcli dev wifi hotspot ifname [interface name] ssid bolt password "12345678"`

To automatically start the hotspot change the `autoconnect` parameter to `true` of the Hotspot connection:

`nano /etc/NetworkManager/system-connections/Hotspot.nmconnection`

# Troubleshooting
TODO