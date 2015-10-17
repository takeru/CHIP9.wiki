https://bbs.nextthing.co/t/python-on-c-h-i-p/524/9
Pythonでのやりかた。

Rubyでやってみる。

https://nextthingco.zendesk.com/hc/en-us/articles/210864097

![make_nconfig_1](images/make_nconfig_1.png)

![make_nconfig_2](images/make_nconfig_2.png)

![make_nconfig_3](images/make_nconfig_3.png)

```
cd CHIP-SDK
vagrant up
vagrant ssh

cd ~/CHIP-buildroot
make chip_defconfig
make nconfig
```

```
time make
This will take a while.  Depending on your computer, maybe an hour.  Maybe grab some coffee...
```

