To create a new malino project **in Go**, make a new folder for your project and cd into it like this: `mkdir <proj> && cd <proj>`. Then run `malino new -go`

To create a new malino project **in C#**, make a new folder for your project and cd into it like this: `mkdir <proj> && cd <proj>`. Then run `malino new -cs`

To compile your project, run `malino build`. It will output a .ISO file that can boot on **both** UEFI and BIOS systems.

To run your project in QEMU, run `malino run`.

To export your project into a .ISO file for you to run on real hardware and share, run `malino export`.