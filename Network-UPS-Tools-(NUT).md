Unfortunately, TrueNAS Scale wasn't able to monitor my old [APC Back-UPS ES 750](https://networkupstools.org/ddl/APC/Back-UPS_ES_750.html) directly so I installed [Network UPS Tools](https://networkupstools.org/index.html) (NUT for short) on an old first-gen Raspberry Pi instead by following [this guide](https://www.howtoraspberry.com/2020/11/how-to-monitor-ups-with-raspberry-pi/). This allowed me to monitor the UPS over the network and gracefully shut down TrueNAS if power was lost.

Later, when I upgraded to an Eaton 5PX-2200RT with a Eaton Network Card-MS for monitoring, I still used NUT (this time installed on a Debian CT running in Proxmox) to allow integration with Truenas (and other servers) over the network. Below are general install instructions with a few differences pointed out for each of these setups (direct USB v.s. SNMP over the network).

### Installation

Install the [Raspberry Pi OS](https://www.raspberrypi.com/software/) using the latest installer from their website. Headless install mode is particularly convenient to set up the installed OS on the SD card with an SSH server, password, and IP address so that you never have to plug a monitor in. Alternatively, install the latest Debian release in a LXC or on the hardware of your choice.

After installing the OS, SSHing in, and ensuring that all of the packages are updated, the UPS can be plugged in via USB. Check that it is detected by taking a look at the output of:

```
$ lsusb
```

Alternatively, configure SNMP in the settings of the UPS's network card (ideally SNMP v3 so that there is some authentication) and test to make sure that it can be reached from the server on which NUT will be installed. This can be done by installing the `snmp` package and then using a command such as the following:

```
$ snmpwalk -v3 -l authNoPriv -u <user> -A <password> <ip_address> <base_oid>
```

See the [man pages](https://linux.die.net/man/1/snmpcmd) for more command options.

Assuming the UPS is detected/reachable, install the NUT packages from the official repositories with the following command:

```
$ sudo apt-get update && sudo apt-get install nut nut-client nut-server
```

Next, configure the UPS in NUT by editing `/etc/nut/ups.conf` to contain the following at the bottom (the text in the brackets is the name of the UPS and can be whatever you like):

```
[truenas-ups]
driver = usbhid-ups
port = auto
desc = "APC Back-UPS ES 750"
```

If using an Eaton UPS (or any other that supports monitoring/control over SNMP), the `snmp-ups` driver should be used. This requires installing the `nut-snmp` package (in addition to those listed above) and configuring NUT with the access credentials such as in the example below. The full documentation is available [here](https://manpages.debian.org/testing/nut-snmp/snmp-ups.8.en.html).

```
[eaton-5px2200rt]
desc = "Server Room Eaton 5PX2200RT"
driver = snmp-ups
port = <UPS network card IP address>
mibs = auto
snmp_version = v3
secLevel = authNoPriv
secName = readuser
authPassword = <password>
```

Next, edit `/etc/nut/upsmon.conf` to contain the following:

```
# MONITOR <system> <powervalue> <user> <password> ("master"|"slave")
MONITOR truenas-ups@localhost 1 monuser <password> master
```

In this example, `truenas-ups` is the name configured above, `upsmon` will be the monitoring user, and `<password>` will be replaced with the password. Next, edit `/etc/nut/upsd.users` to contain the same user:

```
[monuser]
   password = <password>
   upsmon master
```

With that done, enable the server mode by changing the last line of `/etc/nut/nut.conf` to:

```
MODE=netserver
```

Finally, edit `/etc/nut/upsd.conf` to set the monitoring interface ([see this thread](https://www.reddit.com/r/raspberry_pi/comments/7cocs0/pi_as_nut_server_problems_with_listen/)). This file should contain:

```
LISTEN 127.0.0.1 3493
LISTEN ::1 3493
LISTEN 0.0.0.0 3493
```

Next, restart the server and type:

```
$ upsc truenas-ups@localhost
```

Information about the UPS should be printed out and the basic install should be complete. Remote servers can now be set up to read this data (using the username and password configured).

# Web Interface

If a web server for monitoring the UPS status is also desired, the following steps can be taken.

First, install the required packages:

```
$ sudo apt-get install apache2 nut-cgi
```

Next, edit `/etc/nut/hosts.conf` to contain:

```
MONITOR truenas-ups@localhost "Truenas UPS"
```

Now, enable CGI in the web server and restart it:
```
$ a2enmod cgi
$ systemctl restart apache2
```

Finally, uncomment the following line in `/etc/nut/upsset.conf`:

```
### I_HAVE_SECURED_MY_CGI_DIRECTORY
```

The web interface should now be accessible at `http://<ip_address>/cgi-bin/nut/upsset.cgi` and the monitoring page will be at `http://<ip_address>/cgi-bin/nut/upsstats.cgi`. The username and password required to access them are the same as configured earlier.