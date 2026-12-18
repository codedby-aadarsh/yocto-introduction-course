### specfications 
- u-boot version :  v2022.07
- board architecture : 64 bit, aarch64
- defconfig  name : qemu_arm64_defconfig
- toolchain required : `aarch64-linux-`

### build command
```bash 
# exporting the path of the toolchain
export PATH=/mnt/data/buildroot/output/host/bin:$PATH

# applying the appropriate defconfig in build/ 
make O=build qemu_arm64_defconfig

# Running make to build the uboot, with cross compiler specified
make O=build CROSS_COMPILE=aarch64-linux- -j$(nproc)
```
### output 
- After build completion, the `u-boot.bin` is found in the build directory, and the required device tree blob at the `arch/arm/dts/qemu-arm64.dtb` path.

## To run the test
```bash 
u-boot/build on  assignment2yocto [✘?] 
❯ qemu-system-aarch64 \
    -machine virt \
    -cpu cortex-a57 \
    -nographic \
    -bios u-boot.bin
```

## important note 
- Since , i used the emulation for these assignment submission the requirement for the part2 was not appropriate to apply, as it was raspberry pi specfic, and i have ran the binary via qemu emulation the output of the same can be found in the `serial_output` and build logs in `build_logs.txt` while the build binaries under the `build/` directory both the uboot and dtb. 