Possible instructions. `*` means that it will conflict with another instruction.

## `lang go|c#`
This has to be at the top of every malino.cfg. ALWAYS on line 1. This tells malino what to do with your project.

If you're writing C# code, then put `lang c#`, if you're writing Go code, then put `lang go`.

This can only be used once in a malino.cfg file.

## `buildflags <flags>`

This appends flags to the build command that malino calls when you run `malino build` or operations that require building.

## `include <path on host system OR https link> <path in the malino system>`

This includes a file in your malino OS's initrd filesystem that your OS can access at runtime. You have a limit of about 200MB total to include, since after that, booting your OS will be slower than compiling Rust code (about 2 decades).

You ***can*** do `./` for paths to include something in the current directory.

You can include entire directories by doing this `dir////usr/include /usr/include`, basically prefixing the directory with `dir///`

You can also download files at compile time to be included. you can do this like this: `include https://github.com/jqlang/jq/releases/download/jq-1.7.1/jq-linux-amd64 /bin/jq`. Must be https.

### IMPORTANT NOTE ABOUT INCLUDING PROGRAMS

If you're including a program, you also need to include it's dependencies. You can do this by running `ldd <program_path>` on your computer, and include the filepaths for libraries it returns.

## `modpack <pack>`

modpack is an instruction that includes Linux kernel modules in your OS. Kernel modules are required for things like USB, mouse support, etc...

There are currently 3 modpacks you can load:

- `usb` - This is just an XHCI driver for now, should make simple USB devices work.
- `usbhid` - This is for stuff like a USB keyboard or a USB mouse.
- `mouse` - A collection of drivers for different mouse types. USB mice are handled by `usbhid`.

## Example config file (Go):

```
lang go
#    ^ tell malino to run the Go compiler, this HAS to be the first line in the config. 

# include the /etc/os-release as /os-release to test includes
include /etc/os-release /os-release

# include ./malino.cfg to test includes as well
include ./malino.cfg /malino.cfg

# USB modules
modpack usb
modpack usbhid
```

## Example config file (C#):

```
lang c#
#    ^ tell malino to run the bflat (C#) compiler, this HAS to be the first line in the config. 

# include the /etc/os-release as /os-release to test includes
include /etc/os-release /os-release

# include ./malino.cfg to test includes as well
include ./malino.cfg /malino.cfg

# USB modules
modpack usb
modpack usbhid

# you NEED these libraries to be included for C# to work in malino.
include /lib/x86_64-linux-gnu/libdl.so.2 /lib/x86_64-linux-gnu/libdl.so.2
include /lib/x86_64-linux-gnu/libc.so.6 /lib/x86_64-linux-gnu/libc.so.6
include /lib64/ld-linux-x86-64.so.2 /lib64/ld-linux-x86-64.so.2
include /lib/x86_64-linux-gnu/libpthread.so.0 /lib/x86_64-linux-gnu/libpthread.so.0
include /opt/malino/libmsb.so /lib/libmsb.so
```