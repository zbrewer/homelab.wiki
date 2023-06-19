# Initial Setup

Setup instructions for the ICX-7250 I use as my primary switch can be found in the [Fohdeesha docs](https://fohdeesha.com/docs/icx7250.html). This includes steps for initially updating the firmware, configuring an IP address, and unlocking all features. The [advanced docs](https://fohdeesha.com/docs/icx7xxx-adv.html) include a number of useful steps as well. Finally, the [Ruckus](https://docs.ruckuswireless.com/fastiron/08.0.60/fastiron-08060-l2guide/GUID-B21EFF42-FC98-4514-BB8F-46547BF97A82.html) and [CommScope](https://docs.commscope.com/bundle/fastiron-08090-l2guide/page/GUID-A0459B25-7109-459D-A79E-5063732E94A4.html) documentation can be useful as well.

# Backup/Restore

The configuration can be backed up to a TFTP server using the instructions [here](https://docs.commscope.com/bundle/fastiron-08090-monitoringguide/page/GUID-66DA7E2C-D019-4865-AE7A-A25BD2EE4609.html).

To summarize, the config can be backed up with the following command:
```
copy startup-config tftp <ip_address> <file_name.cfg>
```

And then restored with:
```
copy tftp startup-config <ip_address> <file_name.cfg>
```