https://youtu.be/mFKsiouutcA

<iframe width="560" height="315" src="https://www.youtube.com/embed/mFKsiouutcA?rel=0" frameborder="0" allowfullscreen></iframe>

[![CHIP$9 LED](http://img.youtube.com/vi/mFKsiouutcA/0.jpg)](http://www.youtube.com/watch?v=mFKsiouutcA)

# 調査

https://bbs.nextthing.co/t/compile-hello-world/583/10
GPIOの12番で読み書きする方法。
12番ってどこですかね？

https://bbs.nextthing.co/t/some-extra-pinout-docs/219
https://bbs.nextthing.co/t/chip-engineering-programming-links-photos/270
https://github.com/NextThingCo/CHIP-Hardware
よくわかりません。

https://bbs.nextthing.co/t/buttons-and-leds-on-xio/630
http://www.raspibo.org/wiki/index.php/Chip9%24_input_output_on_XIO_ports
これっぽいですね。

# GPIOのinput

```
% ssh root@192.168.0.11
root@192.168.0.11's password:
#
# uptime
 20:39:52 up 10 days, 20:39,  load average: 0.00, 0.01, 0.04

# cd /sys/class/gpio/

# ls -la
total 0
drwxr-xr-x    2 root     root             0 Jan 11 20:41 .
drwxr-xr-x   39 root     root             0 Jan  1 00:00 ..
--w-------    1 root     root          4096 Jan 11 20:41 export
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip0 -> ../../devices/platform/soc@01c00000/1c20800.pinctrl/gpio/gpiochip0
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip408 -> ../../devices/platform/soc@01c00000/1c2b400.i2c/i2c-2/2-0038/gpio/gpiochip408
--w-------    1 root     root          4096 Jan 11 20:41 unexport

# echo 408 > export

# ls -la
total 0
drwxr-xr-x    2 root     root             0 Jan 11 20:41 .
drwxr-xr-x   39 root     root             0 Jan  1 00:00 ..
--w-------    1 root     root          4096 Jan 11 20:43 export
lrwxrwxrwx    1 root     root             0 Jan 11 20:43 gpio408 -> ../../devices/platform/soc@01c00000/1c2b400.i2c/i2c-2/2-0038/gpio/gpio408
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip0 -> ../../devices/platform/soc@01c00000/1c20800.pinctrl/gpio/gpiochip0
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip408 -> ../../devices/platform/soc@01c00000/1c2b400.i2c/i2c-2/2-0038/gpio/gpiochip408
--w-------    1 root     root          4096 Jan 11 20:41 unexport

# cat gpio408/value
1

# cat gpio408/value
1

# cat gpio408/value
0

# echo 408 > unexport

# ls -la
total 0
drwxr-xr-x    2 root     root             0 Jan 11 20:41 .
drwxr-xr-x   39 root     root             0 Jan  1 00:00 ..
--w-------    1 root     root          4096 Jan 11 20:43 export
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip0 -> ../../devices/platform/soc@01c00000/1c20800.pinctrl/gpio/gpiochip0
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip408 -> ../../devices/platform/soc@01c00000/1c2b400.i2c/i2c-2/2-0038/gpio/gpiochip408
--w-------    1 root     root          4096 Jan 11 20:51 unexport
```


# GPIOのoutput

```
# echo 408 > export
# echo out > gpio408/direction

# echo 1 > gpio408/value
# echo 0 > gpio408/value
# echo 1 > gpio408/value
# echo 0 > gpio408/value
# echo 1 > gpio408/value

# echo in > gpio408/direction
# echo 408 > unexport

# ls -la
total 0
drwxr-xr-x    2 root     root             0 Jan 11 20:41 .
drwxr-xr-x   39 root     root             0 Jan  1 00:00 ..
--w-------    1 root     root          4096 Jan 11 20:53 export
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip0 -> ../../devices/platform/soc@01c00000/1c20800.pinctrl/gpio/gpiochip0
lrwxrwxrwx    1 root     root             0 Jan 11 20:41 gpiochip408 -> ../../devices/platform/soc@01c00000/1c2b400.i2c/i2c-2/2-0038/gpio/gpiochip408
--w-------    1 root     root          4096 Jan 11 21:01 unexport
```


# TODO
- 他のピン(XIO-P1..P7 = 409..415)
- 他のピン(0..407)


