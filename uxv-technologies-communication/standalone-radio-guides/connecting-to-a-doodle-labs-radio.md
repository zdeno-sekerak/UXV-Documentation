# Doodle Labs Radios

This guide explains how to connect a controller/computer to a Doodle Labs radio over Ethernet using IPv4.

{% hint style="info" %}
IPv6 connections are also supported, but are less commonly used.
{% endhint %}

Doodle Labs radios run [Mesh Rider OS](https://doodlelabs.com/technology), an [OpenWrt](https://en.wikipedia.org/wiki/OpenWrt)-based firmware developed by Doodle Labs.

{% hint style="info" %}
This guide assumes that the radio is powered and physically connected to the computer/controller via Ethernet. Connect a suitable antenna or approved RF load to each transmitting RF port before applying power to avoid destroying the radio.
{% endhint %}

For more in-depth information, visit the Doodle Labs [Knowledge Base](https://kb.doodlelabs.com/). To request access to locked pages, contact [SEs@doodlelabs.com](mailto:SEs@doodlelabs.com).

{% hint style="info" %}
This guide has been made using Doodle Labs RM-2250-2J-XM using the Long-Term Stable release firmware from May 2023. The radio is connected through an evaluation board and an RJ-45 Ethernet cable connected to the ETH0 pins.
{% endhint %}

## Radio IP Address

The default [IPv4 address](https://en.wikipedia.org/wiki/IP_address) of a Doodle Labs radio is `10.223.x.y/16`, with a subnet mask of `255.255.0.0`, based on the [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) standard.

{% hint style="info" %}
Doodle Labs radios also have a fallback IP address of `192.168.153.1/24`, which can be used to access the radio and modify its configuration. Read further for more instructions.
{% endhint %}

To connect to the radio, you must first determine its IP address.

For radios using the default configuration, the IP address can be determined using one of the following methods:

* **Device label (newer models):** Read the IP address printed on the standalone radio's label.
* **MAC address calculation:** Derive the `10.223.x.y` address from the radio's MAC address, where `x` and `y` are the last two hexadecimal octets converted to decimal.
* **Fallback IP:** Where enabled, the shared fallback address is 192.168.153.1. With only the intended radio reachable, give the computer an unused address such as 192.168.153.2 with subnet mask 255.255.255.0, then browse to 192.168.153.1.

If the radio is not using the default configuration, try using `nmap` on Linux or `netsh interface ipv4 show neighbors` on Windows. These methods require the radio to be on the same subnet as the computer.

You can also use _Wireshark_ to identify radios configured on a different subnet.

If you cannot determine the IP address, contact UXV Technologies for support with the SRM-S-DL+, or Doodle Labs for support with standalone radios.

## Computer Setup

Set the IP address of the computer to an unused IP address on the same 255.255.0.0 subnet as the radio.

{% hint style="warning" %}
The required network configuration depends on the application. This guide covers only radios using the default IP address `10.223.x.y/16`.
{% endhint %}

### Windows

{% hint style="info" %}
This procedure has been verified on Windows 11. Older Windows versions may require different steps.
{% endhint %}

1. Open the Windows network adapter settings and select **Internet Protocol Version 4 (TCP/IPv4)** in the adapter properties.
2. Select **Use the following IP address**.
3. Set the IP address and subnet mask of the computer so that it has a different, unused address on the same 255.255.0.0 subnet as the radio.&#x20;

The following example shows the network settings for a radio using the default configuration:

<div align="center"><figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FKjNFVuuNpc9Zwv7CH0ci%2Fuploads%2FfD9kqedmdwtBffW091Tc%2Funknown.png?alt=media&#x26;token=442751f3-41dd-453b-95c4-9a5da82c0ce1" alt="" width="563"><figcaption></figcaption></figure></div>

### Linux

Configure the computer's IP address to be on the same subnet as the radio. The default subnet mask is `255.255.0.0`.

For a radio using the default IP address `10.223.x.y/16`, assign the computer a different IP address within the same subnet.

Use the following command to assign an IP address to the network interface:

```
sudo ip addr add <IP_ADDRESS>/<CIDR> dev <INTERFACE>
```

### Verifying the Connection

To verify that the radio is reachable, use the `ping` command:

```
ping <RADIO_IP_ADDRESS>
```

You should see a response in the following format:

```
Reply from <RADIO_IP_ADDRESS>: bytes=<ICMP_NETWORK_BYTES_RETURNED> time=<ROUND_TRIP_TIME> TTL=<TIME_TO_LIVE> 
```

{% hint style="info" %}
The radio may take up to two minutes to boot after power is connected.
{% endhint %}

## Web GUI

Enter the radio's IP address in a web browser to access its web-based graphical user interface (GUI). The GUI allows you to configure the radio.

Depending on the browser, you may see a security warning when connecting. Make sure the IP address shown in the warning matches the intended radio before proceeding to access the web GUI.

<figure><img src="../../.gitbook/assets/unknown (10).png" alt=""><figcaption><p>Web login on the RM-2250-2J-XM radio running the May 2023 firmware version.</p></figcaption></figure>

Log in using the username and password for your radio. Depending on the radio, the default credentials may be:

* **Username:** `root` **Password:** Leave blank.
* **Username:** `user` **Password:** `DoodleSmartRadio`

Further information can be found in the [Doodle Labs Mesh Rider Radio GUI Walkthrough](https://kb.doodlelabs.com/gui-walk-through-guide).&#x20;

{% hint style="info" %}
If the radios are connected together, you can access the settings (web GUI/SSH) of any radio on the network from any other radio on the same network.
{% endhint %}

## SSH Connection

SSH connections are particularly useful for:

* Automated fleet configuration.
* Reliability over degraded RF links.
* Advanced diagnostics.

To establish an SSH connection to the radio, use the following command:

```
ssh root@10.223.x.y
```

Once connected, log in using the password. The username has already been passed to the connection in the `ssh root@10.223.x.y` command.

{% hint style="info" %}
Note that the June 2025 Web GUI uses the user account, while SSH uses root and its admin password can be different.
{% endhint %}

Once logged in, use OpenWrt commands to modify the radio configuration.

{% hint style="danger" %}
Some older radios use legacy RSA host keys, which are no longer considered secure. This results in a `no matching host key type found` error. If you see this error, contact Doodle Labs support with your radio model and firmware version so they can advise on the appropriate next step.
{% endhint %}

## RF Performance

For more information about how to improve the performance of the radio through software settings, visit the [Optimizing RF Link](https://kb.doodlelabs.com/optimizing-the-rf-link) guide by Doodle Labs (access restrictions may apply).

For information about improving the performance of the radio through hardware setup, visit the [Doodle Labs Guidelines](https://kb.doodlelabs.com/guidelines-for-rf-performance-uav/ugv) website.

## Standalone Radio Hardware Setup

For information about hardware setup of standalone Doodle Labs radios, visit the Doodle Labs [Hardware Integration](https://kb.doodlelabs.com/hardware-integration) Guide (access restrictions may apply).

## Radio Access Issues

If you are having radio access issues, follow the Doodle Labs guide for [debugging](https://kb.doodlelabs.com/radio-access-issues).
