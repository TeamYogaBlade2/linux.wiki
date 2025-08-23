```sh
git clone https://github.com/TeamYogaBlade2/linux
# you may like
#  clone --filter=blob:none
#  clone --depth=1
cd linux
export ARCH=arm
export CROSS_COMPILE=arm-none-eabi-
make yoga-tablet-10-wifi_defconfig
make
```

You may like `make -j10`.