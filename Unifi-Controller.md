The UniFi controller can be installed in a unprivileged Proxmox container to manage UniFi APs and other devices.

# Preparation

A normal, unprivileged container can be created for the UniFi controller based on Debian or Ubuntu Server. This container should be created on the same VLAN that the APs will be managed on.

# Installation

Instructions for self-hosting are available on the [UniFi website](https://help.ui.com/hc/en-us/articles/360012282453-UniFi-Network-Self-Hosting-your-UniFi-Network-Without-a-Console-Advanced-); however, the easiest way to do this is to use the community-made install scripts available [here](https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776). Follow the instructions there for the latest version.

# Updates

The UniFi controller can be updated using an update script from the same [source](https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776) as the install scripts.

# Email Alerts

Email settings can be configured under `Settings > System > Advanced`. Select `Custom Server` under `Email Services` and enter `smtp.gmail.com` as the server, `465` as the port, check the `SSL` box, and check the `Authentication` box. Enter the email address as the username and generate an [app password](https://support.google.com/accounts/answer/185833?hl=en) to use at the password. Send a test email (if you'd like) and save the settings. You'll also need to make sure the destination email address is correct for your admin account(s) under the `Admins` tab.