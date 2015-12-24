# What is Boafi Gate?
Boafi Gate is the handler of (Transparent) Proxy connections for any service\application passing through the system.
The system could force any connection to an External or Local Transparent Proxy.

# Transparent Proxy via TOR
The default rules loaded with `-loadcfg` are based on TOR <br>
Tor must be installed on the system if you want Transparent Proxying any connection of connected devices (Ethernet or Wifi)<br>


# Transparent Proxy via External\Local IP
Using an external\local proxy allows devices to connect to their trusted external proxy and jump firewalls & censorship<br>
`-loadproxy IP-ADDRESS`

# Other Applications
### Force Transparent Proxy Mode
Boafi Gate can be used simultaneously with a MITM attack(Running with Boafi Pentest) and force all LAN\Wireless traffic pass through our Boafi and secure all connectivity between the end points


