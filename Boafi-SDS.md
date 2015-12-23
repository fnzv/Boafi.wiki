# What is Boafi SDS?
Boafi Smart-Detection-System is the Firewall module that will allow the user to create iptables rules without having to type a single iptables command.
The SDS module has different options to secure the network and deny\permit traffic with many options
(This module is being developed as a stand-alone Firewall on another [repository](https://github.com/fnzv/Smart-Detection-System) as might be another cool project

# How Boafi SDS works?
These options below are the current args accepted by the script which will interact with the webGUI or SSH\Telnet connections

`          -loadpcap [filename] : Create rules based on ip addresses found on .pcap file source/destination`<br><br>
                           Can be used by the administrator to record peek time traffic and use it as a sample then deny all other traffic because it may be suspicious or unwanted... The pcap files could be recorded with  Wireshark\Tshark\tcpdump or even manually generated pcap<br><br>
          `-blacklist [filename] : Create blacklist from given list`<br><br>
Blacklist is the most common way to block any unwanted IP,keyword,site,application from your network .. an example of filter list can be found [here](https://github.com/fnzv/Boafi/blob/master/Configurations/sds/list)<br>
          `-whitelist [filename] : Create whitelist from given list`<br><br>
Whitelist works with the same principle of Blacklist but instead allows only given IP,keyword,site,application<br><br>
          `-nopolicy : Sets deny default policy`<br><br>
Sets the default policy to DROP on every packet coming to our machine,to others and even traffic generated as a reply from our machine.<br><br>
          `-yespolicy: Sets permit default policy`<br><br>
Sets the default policy to ACCEPT on every packet coming to our machine,to others and even traffic generated as a reply from our machine.<br><br>
          `--captive : redirect traffic to our HTTP Captive portal`<br><br>
This is being used to REDIRECT any traffic to our HTTP Captive portal<br><br>
          `--dns-redirect [IP address]: Redirect DNS Queries to given DNS Server`<br><br>
DNS Redirect is being used as a tool to force every DNS Query into our given DNS Sever allowing only a single DNS on the entire network... users can't evade this redirection even if they manually force DNS Servers because any Query is being redirected before routed.<br><br>
          `-log : Starts Logging packets and saves then into /var/log/syslog`<br><br>
Uses log prefixes on /var/log/syslog to allow the administrator to check what's happening on it's network..<br>
The expressions that will be used to extract from the logs are:<br>
WWW-SDS: HTTP/HTTPS Traffic<br>
MP4-SDS | JPG-SDS | GIF-SDS | PNG-SDS: Multimedia Traffic<br>
PASSWORD-SDS: Any clear text password or site with keyword "pass"<br>
USER-SDS: Any clear text password or site with keyword "user"<br><br>
          `-S : Makes rules persistent`<br><br>
Saves all the iptables rules into the system (/etc/iptables/rules.v4)<br><br>
          `-R : Restore last saved rules`<br><br>
Restore the last saved iptables rules from (/etc/iptables/rules.v4)<br><br>
          `-rule [--deny |& --permit] protocol-protocol-...  : Create manual rules into the system`<br><br>
Allow the user to manually create custom rules with an easy syntax.
EXAMPLE:<br>
./boafiSDS.py -rule --permit tcp-http-https-icmp<br>
./boafiSDS.py -rule --deny udp-http-dns<br>
<br>
More features will be added!