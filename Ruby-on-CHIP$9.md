https://youtu.be/fTjpjsMHZ1w
[![Ruby CHIP$9 LED](http://img.youtube.com/vi/fTjpjsMHZ1w/0.jpg)](http://www.youtube.com/watch?v=fTjpjsMHZ1w)



# CHIPにRubyをインストール

https://bbs.nextthing.co/t/python-on-c-h-i-p/524/9
Pythonでのやりかた。

Rubyでやってみる。

https://nextthingco.zendesk.com/hc/en-us/articles/210864097

```
cd CHIP-SDK
vagrant up
vagrant ssh

cd ~/CHIP-buildroot
make chip_defconfig
make nconfig
```

![make_nconfig_1](images/make_nconfig_1.png)

![make_nconfig_2](images/make_nconfig_2.png)

![make_nconfig_3](images/make_nconfig_3.png)

```
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-buildroot$ time make

...
This will take a while.  Depending on your computer, maybe an hour.  Maybe grab some coffee...
...

real	119m1.515s
user	49m41.280s
sys	4m48.024s
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-buildroot$
```
VirtualBoxの設定でコア数とメモリを増やしておけばよかったかもしれない。





```
# uptime
 17:00:14 up 11 days, 17:00,  load average: 0.00, 0.01, 0.04

# poweroff
# Connection to 192.168.0.11 closed by remote host.
Connection to 192.168.0.11 closed.
```


```
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$ BUILDROOT_OUTPUT_DIR=../CHIP-buildroot/output ./chip-fel-flash.sh
BUILDROOT_OUTPUT_DIR = ../CHIP-buildroot/output
== preparing images ==
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.00122874 s, 6.7 MB/s
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.00163344 s, 5.0 MB/s
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.000947574 s, 8.6 MB/s
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.00154007 s, 5.3 MB/s
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.000854816 s, 9.6 MB/s
1+0 records in
1+0 records out
8192 bytes (8.2 kB) copied, 0.00155126 s, 5.3 MB/s
35+1 records in
36+0 records out
589824 bytes (590 kB) copied, 0.00146475 s, 403 MB/s
12+0 records in
12+0 records out
196608 bytes (197 kB) copied, 0.0172565 s, 11.4 MB/s
Image Name:   flash CHIP
Created:      Sat Oct 17 06:02:55 2015
Image Type:   ARM Linux Script (uncompressed)
Data Size:    856 Bytes = 0.84 kB = 0.00 MB
Load Address: 00000000
Entry Point:  00000000
Contents:
   Image 0: 848 Bytes = 0.83 kB = 0.00 MB
== upload the SPL to SRAM and execute it ==
== upload images ==
== execute the main u-boot binary ==
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$
```


```
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$ ls /dev/ttyA*
/dev/ttyACM0

vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$ cu -l /dev/ttyACM0 -s 115200
Connected.

Welcome to CHIP Buildroot build  rev

CHIP Buildroot contains various open source software.

The source code can be downloaded from:
http://opensource.nextthing.co/chip/buildroot/stable//build.tar.gz

chip login: root
Password:
# ruby -v
ruby 2.2.2p95 (2015-04-13 revision 50295) [arm-linux-gnueabihf]
# ruby -e 'puts "Hello Ruby on CHIP9!!"'
Hello Ruby on CHIP9!!
```

```
# time ruby -v -e '
> def tak(x, y, z)
>   if x <= y then
>     z
>   else
>     tak(tak(x-1, y, z), tak(y-1, z, x), tak(z-1, x, y))
>   end
> end
>
> start = Time.now
> puts tak(20, 10, 0)
> puts Time.now - start
> '
ruby 2.2.2p95 (2015-04-13 revision 50295) [arm-linux-gnueabihf]
1
63.963882799
real	1m 4.03s
user	1m 4.01s
sys	0m 0.03s
```

# LEDを点滅させる

https://youtu.be/fTjpjsMHZ1w
[![Ruby CHIP$9 LED](http://img.youtube.com/vi/fTjpjsMHZ1w/0.jpg)](http://www.youtube.com/watch?v=fTjpjsMHZ1w)


```
ruby -e '
def echo(s,file)
  puts "write #{s} to #{file}"
  open(file,"w"){|f| f.write(s) }  
end

Dir.chdir("/sys/class/gpio/") do
  echo "408","export"
  echo "out", "gpio408/direction"
  10.times do
    echo "0", "gpio408/value"
    sleep 1.0
    echo "1", "gpio408/value"
    sleep 1.0
  end
  echo "in", "gpio408/direction"
  echo "408", "unexport"
end
'
```

