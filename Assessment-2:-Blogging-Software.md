1. snapshot VM
2. cable to LAN segment
3. Add named sudo user
`sudo adduser jackson`
`usermod -aG wheel jackson`
4. Configure network settings
`sudo nmtui`
set IP to 10.0.5.11/24
set gateway to 10.0.5.2
set DNS to 10.0.5.6
add search domain `jackson.local`
5. Disable root SSH
`cd /etc/ssh/sshd_config.d/`
`nano 01-permitrootlogin.conf`
6. 
