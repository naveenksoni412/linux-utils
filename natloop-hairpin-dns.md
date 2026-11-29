Here's the complete setup for future reference.
Home Wi-Fi access to your Python web apps using dnsmasq
1. The original problem

Your setup:

    Linux laptop running Nginx and Python web applications.

    Custom domain: hailthealmighty.dedyn.io

    Let's Encrypt HTTPS certificate.

    Router forwarding external HTTPS traffic to your Linux laptop.

Everything worked from mobile data, but failed from iPhone and other devices on home Wi-Fi.

Root cause: Your router didn't support NAT hairpinning (NAT loopback).

Internal devices resolving your custom domain got your public IP and couldn't reliably route back to your Linux server.
2. The solution: Split DNS

We configured DNS to return different IP addresses depending on where the request originates.

Same domain
hailthealmighty.dedyn.io
Home Wi-Fi

Private IP
10.147.57.218

Direct connection to Linux laptop
Mobile data

Public IP
99.142.81.224

Internet → router port forwarding

Same Linux server

Nginx → Python applications
3. What we configured on Linux
A. Installed and enabled dnsmasq

We used dnsmasq as our local DNS server.
B. Configured the local DNS override

File:
bash

sudo nano /etc/dnsmasq.d/local-app.conf

Contents:
# Local application
address=/hailthealmighty.dedyn.io/10.147.57.218

# External DNS resolver
server=1.1.1.1



This tells dnsmasq to resolve your domain to your Linux laptop's private Wi-Fi IP.  and others to external/internet.

Restarted dnsmasq:
bash

sudo systemctl restart dnsmasq
sudo systemctl enable dnsmasq

C. Verified dnsmasq was listening
bash

sudo ss -tulpn | grep ':53 '

We confirmed it was listening on:
text

0.0.0.0:53
[::]:53

This allows other devices to query it, subject to firewall and Wi-Fi network restrictions.
D. Configured Linux laptop to use dnsmasq itself

This was an important final step!

Initially, Linux was still using the router's DNS server:
text

10.147.57.1

Consequently, normal DNS resolution returned the public IP.

We changed NetworkManager's DNS configuration:
bash

sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.dns "127.0.0.1"

sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.ignore-auto-dns yes

Then reconnected:
bash

sudo nmcli connection down "YOUR_WIFI_NAME"
sudo nmcli connection up "YOUR_WIFI_NAME"

Now Linux itself also uses dnsmasq.

you can check in network config of attinternet  it should just have 127.0.0.1 as the dns server.

4. What we configured on iPhone

On iPhone:

    Settings → Wi-Fi.

    Tap the information icon (ⓘ).

    Configure DNS → Manual.

    Remove existing DNS servers.

    Add:

text

10.147.57.218

6. Save.

Now Safari resolves your custom domain to your Linux laptop's private IP when connected to home Wi-Fi.
5. Verification commands

These are useful if something stops working later.

What to verify
	

Command

Laptop IP
	

hostname -I

dnsmasq running
	

systemctl status dnsmasq

DNS port
	

sudo ss -tulpn \| grep ':53 '

Local DNS
	

dig @127.0.0.1 hailthealmighty.dedyn.io

DNS through LAN
	

dig @10.147.57.218 hailthealmighty.dedyn.io

System DNS
	

getent hosts hailthealmighty.dedyn.io

HTTPS
	

curl -Iv https://hailthealmighty.dedyn.io

Expected local DNS result:
text

hailthealmighty.dedyn.io → 10.147.57.218
