There are some incompatibilities between chrome and lttng:

* build system errors
* sandboxing
* multithreading

Please follow these instructions for making making chrome work with LTTng. Do not that this is work in progress and none of these are guaranteed nor complete solutions. Apply at your own risk! 

# Build Errors
Chrome uses the `gn` build configuration system that generates `.ninja` files to be then used with the `ninja` build backend. Whenever you make changes to the code, including ading LTTng tracepoints, you would have to rebuild chrome by running:
```bash
src$ gn gen out/Default 
src$ ninja -C out/Default chrome
```
When adding LTTng tracepoints you will most probably get a number of build erros after running `ninja` complaining that various header files related to LTTng are not found. To solve this problem you have to copy all required header files in the `sysroot` for the particular chrome toolchain you are using. In my case, that would be the `linux` one at:
`
//build/linux/debian_sid_amd64-sysroot
`
where the `//` notation means starting from the `src` folder that is the root of the git working tree. Note that you can find the actual sysroot by looking at the `--sysroot=` build option for `clang` which can be found in most `.ninja` files and also somewhere in the `.gn` files. This option changes the root folder for the build system so that the linker will consider all include and lib paths relative to this. Effectively, the linker will prepend the path determined by `--sysroot=' to all search paths for libraries, including those of LTTng.

In my case I had to copy `lttng/` and `urcu/` folders from my `linux` folders to `//build/linux/debian_sid_amd64-sysroot/usr/include/`.  

# Sandboxing
