> snapshot VM

> cable to LAN segment

> Add named sudo user

`sudo adduser jackson`

`usermod -aG wheel jackson`

> Configure network settings

`sudo nmtui`

set IP to 10.0.5.11/24

set gateway to 10.0.5.2

set DNS to 10.0.5.6

add search domain `jackson.local`

> Disable root SSH

`nano /etc/ssh/sshd_config.d/01-permitrootlogin.conf`

> restart SSHD 

`systemctl restart sshd`

> update 

`sudo dnf upgrade`

> connect to blog01 via SSH

open powershell

`ssh -l jackson 10.0.5.11`

> add HTTP and HTTPS to firewall

`firewall-cmd --add-service=http --add-service=https --permanent && firewall-cmd --reload`

> install httpd

`sudo dnf install httpd`

> enable / start httpd 

`systemctl enable httpd && systemctl start httpd`

> welcome message 

`cd /var/www/html/`

`nano index.html`

> install PHP

`sudo dnf install php`

> install AD compatibility library

`sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

> join AD domain

sudo realm join --user=jackson.mckenna-adm@JACKSON.LOCAL jackson.local

