```sh
git clone https://github.com/TeamYogaBlade2/linux
# you may like
#  clone --filter=blob:none
#  clone --depth=1
cd linux
export ARCH=arm
export CROSS_COMPILE=arm-none-eabi-
make lenovo-blade_defconfig
make
cat arch/arm/boot/zImage arch/arm/boot/dts/mediatek/mt6589-lenovo-blade-b8000-f.dtb > path_to_kernel
```

You may like `make -j10`.