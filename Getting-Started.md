## Introducing malino

malino is a better operating system development kit and allows you to use any development environment to make an OS, as long as it supports Go or C#. It's only available for Linux, but WSL should work fine. 

Unlike Cosmos, you actually get a choice for what language you want to make your OS's in. You can write your malino OS in either Go or C#. Sure, Cosmos supports about 11 languages, but that's just 1 actual language worth using and 10 fillers.

malino isn't really an operating system by itself, it's a toolkit application and library that helps you create your own OS based on the Linux kernel.

malino is also available in two distributions, but with actually standard known names, those distributions are dev, and stable. Dev is designed for people who want the latest features, or to modify malino's core features. Stable is often behind on a "few" features, but is easier to install. But not that much easier, so just use dev.

## Writing your first Operating System

Once you have malino installed (see [Installation](Installation)), you can create a project.

Make a directory for your project like this: `mkdir <name>`, then CD into it with `cd <name>`, then you can actually create a project. To create a Go project, type `malino new -go`. To create a C# project, type `malino new -cs`.

A starter project will be created. It will look very much like a standard console application for the language you chose.

<img src="https://github.com/malinoOS/malino/assets/49623720/01e958d8-84a8-4a82-a8c8-b2fe53f49e49" width="700">

`main.go` or `Main.cs` contains the first piece of code in your OS under your control. This is designed for you to start your shell or GUI in this code. `malino.cfg` is where you define which language your OS is written in, the version format, and this is where you can tell malino to include files in your OS's file system.

In C# projects, `malino.generated.cs` is a file that contains the automatic version of your OS, based on the build date.

To build and run this project, just do `malino build`, and then `malino run`. Instead of it running in your terminal, you will see the following:

<img src="https://github.com/malinoOS/malino/assets/49623720/b9573f29-a398-4fe8-bff8-ac226e567e7f" width="700">

That is your OS running in QEMU. Since malino uses Linux and supports both BIOS and EFI, your malino OS will run on basically any 64-bit Intel/AMD computer. Which includes almost all x86 VMs, and we're not lying (unlike Cosmos). But by default, malino uses QEMU because it's free, reliable, and easy to install.

## Integrated Debugging

A malino OS is literally a console app running on Linux. Your language's runtime will tell you what went wrong and where in the code. If it doesn't, all I can say is skill issue.

## Catch?

No catch, everything here is working how you would imagine.

Cosmos says they also have no catch, but that's only true until you face the wrath of IL2CPU.

There are things that are not implemented yet, like GUIs, audio, and networking, but that's for later.