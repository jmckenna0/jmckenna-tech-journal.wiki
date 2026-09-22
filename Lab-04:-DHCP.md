# Main lab
* NBNS: NBNS is a legacy protocol that functions similarly to DNS, but only works with IPv4. 
* MDNS: MDNS resolves IPs into hostnames in a LAN environment, bypassing the need for a typical DNS server
* LLMNR: LLMNR is a backup protocol used when a DNS request fails.

# Assignment: Secure SSH
I had a surprising amount of trouble trying to disable root login over SSH. Even though there is a line for `PermitRootLogin` in the `/etc/ssh/sshd_config` file, editing it did nothing. As I later discovered, the reason why it wasn't working is because Rocky Linux has a config file dedicated specifically to root SSH login settings under `/etc/ssh/sshd_config.d/01-permitrootlogin.conf`. It was only after I made the change in that file instead that it actually prevented root login over SSH (thank you Hazel!). 

## What's the difference between `/var/log/btmp` and `journalctl -u sshd`?
While `/var/log/btmp` is a dedicated log of failed login attempts, `journalctu` is a broader log of systemmd services, specifically the `sshd` service in this case. 

# Assignment: File Permissions

