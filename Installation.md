> malino is only for GNU/Linux and compatible systems.

## stable
1. Download the .deb file from the releases tab.
3. Run `sudo apt install ~/Downloads/malino-stable-*`

## dev
1. Download requirements. On Debian-based distros, run `sudo apt install libc++1 xorriso mtools git make golang-go qemu-system-x86 qemu-system-gui 7zip clang grub-pc-bin`.
2. Clone the repository with `git clone https://github.com/malinoOS/malino`
3. Open a terminal and CD into the repository.
4. (Skip this step if you already have .NET SDK installed) Run `make dotnet` to install .NET 8.0. Then run `sudo ln -sf ~/.dotnet/dotnet /usr/bin/dotnet`.
5. Run `make dev` to build malino and install it on the current system.


## Arch Linux
malino doesn't support Arch Linux. Even if you build from source or use debtap for converting the Debian package, Arch's packages are just too different and malino OS's will not boot if you build them on Arch Linux. Instead, set up a Debian/Ubuntu VM or use a different computer, and follow the instructions for Debian. Sorry for the inconvenience.

If you're using a VM to run malino on Arch, remember to move the output ISO from malino to your Arch system and run QEMU on it, to avoid nested virtualization.

malino can actually run on an Ubuntu liveCD, and you won't have to install. Just remember to save your project files.