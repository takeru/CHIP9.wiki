https://nextthingco.zendesk.com/hc/en-us/articles/209758368-Connecting-C-H-I-P-to-a-Wireless-Network

```
# connmanctl technologies
/net/connman/technology/bluetooth
  Name = Bluetooth
  Type = bluetooth
  Powered = False
  Connected = False
  Tethering = False
/net/connman/technology/wifi
  Name = WiFi
  Type = wifi
  Powered = False
  Connected = False
  Tethering = False

# connmanctl enable wifi
Enabled wifi

# connmanctl scan wifi
Scan completed for wifi

# connmanctl services
    aaaaaaaaa      wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk
    bbbbbbbbb      wifi_bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb_managed_psk
```

```
# connmanctl connect wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk
Error /net/connman/service/wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk: Not registered

# connmanctl
connmanctl> agent on
Agent registered
connmanctl> connect wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk
Agent RequestInput wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk
  Passphrase = [ Type=psk, Requirement=mandatory, Alternates=[ WPS ] ]
  WPS = [ Type=wpspin, Requirement=alternate ]
Passphrase? xxxxxxxxxx
Connected wifi_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa_managed_psk

connmanctl> quit

# ping -c 4 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=52 time=9.774 ms
64 bytes from 8.8.8.8: seq=1 ttl=52 time=7.589 ms
64 bytes from 8.8.8.8: seq=2 ttl=52 time=7.548 ms
64 bytes from 8.8.8.8: seq=3 ttl=52 time=7.146 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 7.146/8.014/9.774 ms


# ifconfig
lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

wlan0     Link encap:Ethernet  HWaddr 8C:18:D9:F0:A7:38
          inet addr:192.168.0.11  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: fe80::8e18:d9ff:fef0:a738/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:355 errors:0 dropped:14 overruns:0 frame:0
          TX packets:34 errors:0 dropped:1 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:100644 (98.2 KiB)  TX bytes:4873 (4.7 KiB)

wlan1     Link encap:Ethernet  HWaddr 8E:18:D9:F0:A7:38
          inet6 addr: fe80::8c18:d9ff:fef0:a738/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:349 errors:0 dropped:0 overruns:0 frame:0
          TX packets:1 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:96 (96.0 B)
```



Macから
```
% ssh root@192.168.0.11
root@192.168.0.11's password:

# ls -la
total 12
drwx------    2 root     root           512 Jan  1 00:01 .
drwxr-xr-x   19 root     root          1440 Oct  2  2015 ..
-rw-------    1 root     root           255 Jan  1 00:17 .ash_history
-rw-r--r--    1 root     root             0 Oct  2  2015 .bash_history
-rw-r--r--    1 root     root           175 Oct  2  2015 .bash_logout
-rw-r--r--    1 root     root            78 Oct  2  2015 .bash_profile
-rw-r--r--    1 root     root             0 Jan  1 00:01 log.txt
```
