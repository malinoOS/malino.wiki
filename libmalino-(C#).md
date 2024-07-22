# libmalino

Core functions.
```cs
public class malino 
```
## Class `malino`
---
Syncs filesystems then shuts down the computer. If it fails then it will throw an exception of the Errno message.
```cs
public static void ShutdownComputer() 
```
---
Syncs filesystems then reboots the computer. If it fails then it will throw an exception of the Errno message.
```cs
public static void RebootComputer() 
```
---
Returns the amount of seconds since Linux has booted.
```cs
public static int SystemUptimeAsInt() 
```
---
Returns the amount of seconds to the hundredths since Linux has booted.
```cs
public static float SystemUptimeAsFloat() 
```
---
Spawns a process on the system.

Returns: if wait=true, the return code, if wait=false, 0. This will throw an exception of the errno message if an error happened while spawning the process.
```cs
public static int SpawnProcess(string path, string startDir, string[] environmentVariables, bool wait, string[] args) 
```
---
Mounts /proc. /proc is recommended if you want your OS to do stuff.
```cs
public static void MountProcFS() 
```
---
Unmounts /proc.
```cs
public static void UnmountProcFS() 
```
---
Mounts /dev. /dev is also recommended if you want your OS to do stuff.
```cs
public static void MountDevFS() 
```
---
Unmounts /dev.
```cs
public static void UnmountDevFS() 
```
---
Loads a Linux kernel module (.ko format).
```cs
public static void LoadKernelModule(string path) 
```
---
A simple class for handling errors in P/Invoked C code.
```cs
public class Errno 
```
## Class `Errno`
---
Gets the error message for an Errno message. See all possible messages with `errno -l`
```cs
public static string GetStringErr(int id) 
```
---
An event.
```cs
public struct Event 
```
## Struct `Event`
---
Identification number for the event. Stored in chronological order automatically.
```cs
public int ID
```
---
The type of the event. Stored as <see cref="EventType"> libmalino.EventType</see>.
```cs
public EventType Type
```
---
When the event happened. This is handled automatically. See <see cref="malino.SystemUptimeAsFloat">SystemUptimeAsFloat()</see>.
```cs
public float TimeStamp
```
---
The actual event message.
```cs
public string Data
```
---
Where the event originated from.
```cs
public string Caller
```
---
The type of event.
```cs
public enum EventType 
```
---
An event logger.
```cs
public class EventLogger 
```
## Class `EventLogger`
---
The global event slice. Stores all known events that your OS made.
```cs
public static List<Event> Events = new()
```
---
Logs an event to the global event slice as type debug.
```cs
public static void LogDebug(string data, string caller) 
```
---
Logs an event to the global event slice as type info.
```cs
public static void LogInfo(string data, string caller) 
```
---
Logs an event to the global event slice as type warning.
```cs
public static void LogWarning(string data, string caller) 
```
---
Logs an event to the global event slice as type error.
```cs
public static void LogError(string data, string caller) 
```
---
Returns the latest event in the global event slice.
```cs
public static Event LatestEvent() 
```
---
Returns the global event slice.
```cs
public static Event[] AllEvents() 
```
---
Functions for some general stuff relating to input/output from/to the the user.
```cs
public class malinoIO 
```
## Class `malinoIO`
---
Clears the screen. Because Console.Clear() doesn't work for some reason.
```cs
public static void ClearScreen() 
```
---
Reads a line from the user, always use this function instead of C#'s built-in way, because backspace
```cs
public static string UserLine()
```
---
An implementation of C's linux/reboot.h.
```cs
public enum LINUX_REBOOT : uint
```
---
These are bindings for libmsb, a core library that malino needs for the C# variant of libmalino.

Since C# cannot do syscalls, we have to make glue code in C that will make the syscalls, and make bindings for it.
libmsb does exactly this. While malino could just make bindings for libc's syscalls, P/Invoking libc is probably not a good idea.
```cs
public class MsbBindings
```
## Class `MsbBindings`
---
A bind for sync() in libc: https://man7.org/linux/man-pages/man2/sync.2.html.

Does not return anything.
```cs
public static extern void Sync()
```
---
A bind for linux's reboot system call: https://man7.org/linux/man-pages/man2/reboot.2.html.

If the command stops or restarts the system, then a successful call should never return.
For other commands, 0 is for success, and if it fails, it will return the errno value.

Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about.
```cs
public static extern int Reboot(uint cmd)
```
---
A bind for write() in libc: https://man7.org/linux/man-pages/man2/write.2.html.

If successful, it returns how many bytes it wrote (Read about success values using `man write.2`).
If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG.

Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about.
```cs
public static extern long Write(uint fd, string buf)
```
---
A bind for read() in libc: https://man7.org/linux/man-pages/man2/read.2.html.

If successful, it returns how many bytes it read (Read about success values using `man read.2`).
If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG.

Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about.
```cs
public static string Read(uint fd, ulong count) 
```
---
A bind for mount() in libc: https://man7.org/linux/man-pages/man2/mount.2.html.

0 is for success, and if it fails, it will return the errno value.
Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about.
```cs
public static extern int Mount(string source, string target, string fstype, ulong flags, string data)
```
---
A bind for umount2() in libc: https://man7.org/linux/man-pages/man2/umount2.2.html.

0 is for success, and if it fails, it will return the errno value.
Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about.
```cs
public static extern int Unmount(string target, int flags)
```
---
A bind for getpid() in libc: https://man7.org/linux/man-pages/man2/getpid.2.html.

This should never fail.
```cs
public static extern int GetPID()
```
---
A combination of fork() (https://man7.org/linux/man-pages/man2/fork.2.html) and execve() (https://man7.org/linux/man-pages/man2/execve.2.html) in libc.

If successful AND wait=true, it will return the status code of the application after it has exited.
IF successful AND wait=false, it will return 0.
If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG.

Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about.
```cs
public static extern int ForkExec(string path, string[] argv, string[] envp, bool wait)
```
---
Calls a direct Linux system call.
```cs
public static extern int Syscall(long rax, long rdi, long rsi, long rdx, long r10, long r8, long r9)
```
---
Loads a Linux kernel module (.ko format). USE LIBMALINO.MALINO.LOADKERNELMODULE() INSTEAD!!!!
```cs
public static extern int LoadKernelModule(string path, string param)
```
---

(generated by [csmarkdoc](https://github.com/malinoOS/csmarkdoc))