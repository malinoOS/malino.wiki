> I know this is the worst documentation ever, but it will be fixed shortly.

# T:libmalino.malino

 Core functions. 



---
##### M:libmalino.malino.ShutdownComputer

 Syncs filesystems then shuts down the computer. If it fails then it will throw an exception of the Errno message. 



---
##### M:libmalino.malino.RebootComputer

 Syncs filesystems then reboots the computer. If it fails then it will throw an exception of the Errno message. 



---
##### M:libmalino.malino.SystemUptimeAsInt

 Returns the amount of seconds since Linux has booted. 



---
##### M:libmalino.malino.SystemUptimeAsFloat

 Returns the amount of seconds to the hundredths since Linux has booted. 



---
##### M:libmalino.malino.SpawnProcess(string path, string startDir, string[] environmentVariables, bool wait, string[] args)

 Spawns a process on the system.

Returns: if wait=true, the return code, if wait=false, 0. 

This will throw an exception of the errno message if an error happened while spawning the process. 



---
##### M:libmalino.malino.MountProcFS

 Mounts /proc. /proc is recommended if you want your OS to like do stuff. 



---
##### M:libmalino.malino.UnmountProcFS

 Unmounts /proc. 



---
##### M:libmalino.malino.MountDevFS

 Mounts /dev. /dev is also recommended if you want your OS to like do stuff. 



---
##### M:libmalino.malino.UnmountDevFS

 Unmounts /dev. 



---
# T:libmalino.Errno

 A simple class for handling errors in P/Invoked C code. 



---
##### M:libmalino.Errno.GetStringErr(System.Int32)

 Gets the error message for an Errno message. See all possible messages with `errno -l` 



---
# T:libmalino.Event

 An event. 



---
##### F:libmalino.Event.ID

 Identification number for the event. Stored in chronological order automatically. 



---
##### F:libmalino.Event.Type

 The type of the event. Stored as [[ libmalino.EventType|T:libmalino.EventType]]. 



---
##### F:libmalino.Event.TimeStamp

 When the event happened. This is handled automatically. See [[SystemUptimeAsFloat()|M:libmalino.malino.SystemUptimeAsFloat]]. 



---
##### F:libmalino.Event.Data

 The actual event message. 



---
##### F:libmalino.Event.Caller

 Where the event originated from. 



---
# T:libmalino.EventType

 The type of event. 



---
# T:libmalino.EventLogger

 An event logger. 



---
##### F:libmalino.EventLogger.Events

 The global event slice. Stores all known events that your OS made. 



---
##### M:libmalino.EventLogger.LogDebug(System.String,System.String)

 Logs an event to the global event slice as type debug. 



---
##### M:libmalino.EventLogger.LogInfo(System.String,System.String)

 Logs an event to the global event slice as type info. 



---
##### M:libmalino.EventLogger.LogWarning(System.String,System.String)

 Logs an event to the global event slice as type warning. 



---
##### M:libmalino.EventLogger.LogError(System.String,System.String)

 Logs an event to the global event slice as type error. 



---
##### M:libmalino.EventLogger.LatestEvent

 Returns the latest event in the global event slice. 



---
##### M:libmalino.EventLogger.AllEvents

 Returns the global event slice. 



---
# T:libmalino.malinoIO

 Functions for some general stuff relating to input/output from/to the the user. 



---
##### M:libmalino.malinoIO.ClearScreen

 Clears the screen. 



##### M:libmalino.malinoIO.UserLine

  Reads a line from the user, always use this function instead of C#'s built-in way, because backspace



---
# T:libmalino.LINUX_REBOOT

 An implementation of C's linux/reboot.h. 



---
# T:libmalino.MsbBindings

 These are bindings for libmsb, a core library that malino needs for the C# variant of libmalino. Since C# cannot do syscalls, we have to make glue code in C that will make the syscalls, and make bindings for it.

libmsb does exactly this. While malino could just make bindings for libc's syscalls, P/Invoking libc is probably not a good idea. 



---
##### M:libmalino.MsbBindings.Sync

 A bind for sync() in libc: https://man7.org/linux/man-pages/man2/sync.2.html.

Does not return anything. 



---
##### M:libmalino.MsbBindings.Reboot(System.UInt32)

 A bind for linux's reboot system call: https://man7.org/linux/man-pages/man2/reboot.2.html.

If the command stops or restarts the system, then a successful call should never return.

For other commands, 0 is for success, and if it fails, it will return the errno value.

Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about. 



---
##### M:libmalino.MsbBindings.Write(System.UInt32,System.String)

 A bind for write() in libc: https://man7.org/linux/man-pages/man2/write.2.html.

If successful, it returns how many bytes it wrote (Read about success values using `man write.2`).

If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG.

Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about. 



---
##### M:libmalino.MsbBindings.Read(System.UInt32,System.UInt64)

 A bind for read() in libc: https://man7.org/linux/man-pages/man2/read.2.html.

If successful, it returns how many bytes it read (Read about success values using `man read.2`).

If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG. Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about. 



---
##### M:libmalino.MsbBindings.Mount(System.String,System.String,System.String,System.UInt64,System.String)

 A bind for mount() in libc: https://man7.org/linux/man-pages/man2/mount.2.html.

0 is for success, and if it fails, it will return the errno value.

Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about. 



---
##### M:libmalino.MsbBindings.Unmount(System.String,System.Int32)

 A bind for umount2() in libc: https://man7.org/linux/man-pages/man2/umount2.2.html.

0 is for success, and if it fails, it will return the errno value.

Use `libmalino.Errno.Msg[errorCode]` to see what it's complaining about. 



---
##### M:libmalino.MsbBindings.GetPID

 A bind for getpid() in libc: https://man7.org/linux/man-pages/man2/getpid.2.html. This should never fail. 



---
##### M:libmalino.MsbBindings.ForkExec(System.String,System.String[],System.String[],System.Boolean)

 A combination of fork() (https://man7.org/linux/man-pages/man2/fork.2.html) and execve() (https://man7.org/linux/man-pages/man2/execve.2.html) in libc.

If successful AND wait=true, it will return the status code of the application after it has exited.

IF successful AND wait=false, it will return 0.

If it failed, then it will return the negative value of it's errno, for example -42 would be 42 ENOMSG.

Use `libmalino.Errno.Msg[-errorCode]` to see what it's complaining about. 



---