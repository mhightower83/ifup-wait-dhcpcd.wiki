# Hmm, something has changed:
Something has changed since I originally had this problem.
Using `waitip 4` in `/etc/dhcpcd.conf` appears to now work for what I need.
If you are having problems with the Network not being up in time for services that require an interface with an ipv4 address, you should first try the above parameter.

I'll leave this here for a historical reference. The `dhcpcd.entry-hook` is still useful, if you need to update some information with the current IPv4 address.

## Issue with Raspbian, IPv4 address availability to a service at boot time.

The issue with Raspbian is that my Network service does not find an IPv4 address when starting at boot time.
This is a workaround, that I have been using.
I think this problem surfaced with the introduction of `systemd` in Raspbian. There are articles discussing how to work around this issue for Debian, [here](https://www.freedesktop.org/wiki/Software/systemd/NetworkTarget/#cutthecraphowdoimakenetwork.targetworkforme) and [here](https://unix.stackexchange.com/questions/353179/why-isnt-my-systemd-service-waiting-for-the-network). However, I have not had any success in using them. From what I can remember reading a year ago when Raspbian changed over to using `systemd`, it also changed the DHCP client over to use `dhcpcd`. From what I have read I am making an inference that: The Debian workaround, was not re-adapted to work with `dhcpcd` on Raspbian. My inference could be wrong, but the proposed fixes, I have read, did not work for me. So here is my alternative solution:
>Update: This [link](https://github.com/NixOS/nixpkgs/issues/5832#issuecomment-70471743) appears to have a good discussion on this topic. Also made some adjustments on ""After=, Before=, and Required=" after looking at [this](https://raw.githubusercontent.com/NetworkManager/NetworkManager/master/data/NetworkManager-wait-online.service.in).

This method uses the `dhcpcd-run-hooks` feature of `dhcpcd`, see `man dhcpcd-run-hooks` for more information. We create a user-level entry-hook to monitor for the interface of interest (eth0 or wlan0) to get an IPv4 address.
The wait service definition forces a delay on `network-online.target` becoming available, until our requirements are met or a timeout occurs. To do this, we need to add two files, `ifup-wait-dhcpcd.service` and `dhcpcd.enter-hook`. 

As root, create the service file with the content indicated below.

Service File, [`/etc/systemd/system/ifup-wait-dhcpcd.service`](https://github.com/mhightower83/ifup-wait-dhcpcd/raw/master/ifup-wait-dhcpcd.service):
```
[Unit]
Description=Waiting for eth0 or wlan0 to get an IPv4 address.
Documentation=https://github.com/mhightower83/ifup-wait-dhcpcd/wiki
# Watch for a specific interface to update. 
# Uses /etc/dhcpcd.enter-hook to provide that indication.

DefaultDependencies=no
Requires=network.target
After=network.target
Before=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
TimeoutStartSec=30
ExecStart=/bin/sh -ec '\
  while [ ! -f /var/run/dhcpcd/ipv4_interface/eth0 ] && \
        [ ! -f /var/run/dhcpcd/ipv4_interface/wlan0 ]; \
    do sleep 0.2; done'

[Install]
WantedBy=network-online.target

```
If you need different interfaces monitored or fewer, update the `ExecStart=...` expression as needed. If you want a longer wait timeout, you can change `TimeoutStartSec=30`. For example: `TimeoutStartSec=2min`.

Then issue the following commands:
```
sudo systemctl daemon-reload
sudo systemctl enable ifup-wait-dhcpcd.service

```
Then create the `dhcpcd` hook file, as shown below.

File, [`/etc/dhcpcd.enter-hook`](https://github.com/mhightower83/ifup-wait-dhcpcd/raw/master/dhcpcd.enter-hook):
```
save_ip_address()
{
        local targetpath="ipv4_interface"
        if [ -n "$state_dir" -a -n "$new_ip_address" -a -n "$interface" ]; then
                targetpath="$state_dir/$targetpath"
#               echo `date +"%b %d %T"` We got a hit $reason "$targetpath/$interface">>/tmp/itworks
                if [ ! -d $targetpath ]; then
                        mkdir "$targetpath"
                fi
                echo ipv4_address="$new_ip_address" >$targetpath/$interface
        fi
}
save_ip_address

```
Repeat this workaround is only for Raspbian. I have used it on Jessie and Stretch releases.