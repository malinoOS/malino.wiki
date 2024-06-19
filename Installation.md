> malino is only for GNU/Linux and compatible systems.

## From the debian package
1. Download the .deb file from the releases tab.
2. Download requirements. On Debian-based distros, run `sudo apt install golang-go qemu-system-x86 qemu-system-gui p7zip`.
3. Run `sudo dpkg -i ~/Downloads/malino-stable-*`

## From source (Debian)
1. Download requirements. On Debian-based distros, run `sudo apt install golang-go qemu-system-x86 qemu-system-gui p7zip clang`.
2. Clone the repository with `git clone https://github.com/malinoOS/malino`
3. Open a terminal and CD into the repository.
4. Run `make dotnet` to install .NET 8.0.
5. Run `make dev` to build malino and install it on the current system.


## From source (Arch btw)
1. Download requirements. On Arch-based distros, run `sudo pacman -S go qemu-system-x86 qemu-ui-gtk p7zip clang`.
2. Clone the repository with `git clone https://github.com/malinoOS/malino`
3. Open a terminal and CD into the repository.
4. Run `make dotnet` to install .NET 8.0.
5. Run `make dev` to build malino and install it on the current system.