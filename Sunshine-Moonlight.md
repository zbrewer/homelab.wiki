[Sunshine](https://github.com/LizardByte/Sunshine) started off as an open source re-implementation of Nvidia Game Stream but is now a more general open source game stream host.

Similarly, [Moonlight](https://moonlight-stream.org/) started as an open source client for Nvidia Game Stream but is now primarily used with Sunshine.

The Sunshine server/Moonlight client are primarily intended for game streaming from either a different computer locally or over the internet (remotely). They perform this task well and generally result in low latency, good image quality, and a good overall experience. With that said, they also support launching the desktop directly and work as a good remote desktop application.

Compared to RDP/VNC and Guacamole, the latency and image quality is better so it feels much more like sitting directly in front of the computer. This makes it ideal for other tasks such as editing photos with Lightroom remotely. On the other hand, it isn't a clientless experience (like Guacamole) so the client has to be installed and configured. This isn't usually a problem since Moonlight has builds for tons of platforms but it is an extra required step that makes it less ideal for simple management interfaces.

# Installation

### Sunshine

Install instructions can be found in the [Sunshine documentation](https://docs.lizardbyte.dev/projects/sunshine/en/latest/), specifically [here](https://docs.lizardbyte.dev/projects/sunshine/en/latest/about/installation.html).

For Windows, this requires downloading the installer for the [latest release](https://github.com/LizardByte/Sunshine/releases/latest) and then completing the (normal) install process.

After that, the [setup instructions](https://docs.lizardbyte.dev/projects/sunshine/en/latest/about/usage.html#windows) should be followed to allow Sunshine through the Windows firewall and to enable the service (if it wasn't during install). Note that these commands must be run from an administrator command prompt.

Finally, start Sunshine (can be found in the start menu) and then navigate to https://localhost:47990. Create an admin account and configure from this interface as necessary. Additional applications can be added from the `Applications` menu. For example, Lightroom Classic can be added by specifying `"C:\Program Files\Adobe\Adobe Lightroom Classic\Lightroom"` as the `Command`.