Welcome to the k210-nuttx wiki!

## technical manuals

- [kendryte k210 data sheet ](https://s3.cn-north-1.amazonaws.com.cn/dl.kendryte.com/documents/kendryte_datasheet_20181011163248_en.pdf)

- risc-v specification 
    * [user level isa](https://content.riscv.org/wp-content/uploads/2017/05/riscv-spec-v2.2.pdf)
    * [privileged architecture](https://content.riscv.org/wp-content/uploads/2017/05/riscv-privileged-v1.10.pdf)

- [ NuttX porting guite ](http://www.nuttx.org/Documentation/NuttxPortingGuide.html)
- [ NuttX source code (bitbucket)](https://bitbucket.org/nuttx/)

## How to build
1. clone this repo.
2. clone `nuttx/apps` repo to install nsh. https://bitbucket.org/nuttx/apps/src/master/
3. clond `nuttx/tools` repo to intsall kconfig.  https://bitbucket.org/nuttx/tools/src/master/
4. install kconfi. https://ma-tech.centurysys.jp/doku.php?id=xg_series_devel:setup_kconfig:start
5. `cd` to /k210-nuttx/
6. ./tools/configure.sh maix-bit/nsh
7. make