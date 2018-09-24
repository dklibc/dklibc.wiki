==What info we need to know==

* How to make a syscall. For Linux 32-bit x86 syscall is made by <A href="https://github.com/dklibc/dklibc/wiki/Linux-syscall">int 0x80</A>
* Syscall list. I got the list from <A href="http://syscalls.kernelgrok.com/">here</A>

==Kernel headers==

* /usr/src/linux-2.6.x/include
* /usr/src/linux-2.6.x/arch/x86/include

These headers are provided by kernel (since POSIX defines only symbolic 
names not values of the constants):

* <TT>errno.h</TT> -- errno codes (<TT>ENOENT</TT>, <TT>EIO</TT>, <TT>EINTR</TT>...)
* <TT>types.h</TT> -- syscall types (<TT>size_t</TT>, <TT>time_t</TT>, <TT>pid_t</TT>, <TT>uid_t</TT>, <TT>gid_t</TT>, <TT>time_t</TT>, <TT>NULL</TT>, <TT>dev_t</TT>, ... )
* <TT>signal.h</TT> -- signal codes (<TT>SIGINT</TT>, <TT>SIGHUP</TT>, <TT>SIGKILL</TT>...) and <TT>SIG_SETMASK</TT>, <TT>SIG_BLOCK</TT>, <TT>SIG_UNBLOCK</TT>
* <TT>fcntl.h</TT> -- <TT>O_RDONLY</TT>, <TT>O_WRITE</TT>, <TT>O_RDWR</TT>, <TT>O_CREAT</TT>, <TT>O_EXCL</TT>, <TT>O_TRUNC</TT>, <TT>O_APPEND</TT>, ...
* <TT>stat.h</TT> -- stat struct and macros to test stat @mode field: <TT>S_ISREG(m)</TT>, <TT>S_ISDIR(m)</TT>, <TT>S_ISCHR(m)</TT>, <TT>S_ISBLK(m)</TT>, <TT>S_ISFIFO(m)</TT>, <TT>S_ISSOCK(m)</TT>
* <TT>dirent.h</TT> -- dirent struct

NOTE: Kernel is backward compatible: old syscall versions are supported in  new kernels, symbollic constants values don't change. 

Changes summary:

* UID and GID were 16-bit, but now are 32-bit. So, 32-bit versions of syscalls: getuid, getgid, setuid, setgid, chown, ... are added. But if you are using 16-bit versions on 32-bit system that uses 32-bit id's internally you will get only low 16-bits
* Large file support is adding: 64-bit offsets. So 64-bit versions of file related syscalls are added. If you are using 32-bit versions - you will fail to work with large files (that system itself supports)

Conclusion: most of changes are adding new features in form of new 
syscalls. Can struct -- arg or return value of syscall change? You should 
monitor new version of kernel and adapt your libc.

==Modules==

Relatively complex modules: stream, printf, malloc, time. The rest are simple.

* <TT>syscallN.asm</TT> -- here is defined <TT>_start</TT> symbol -- default program entry point in ELF format. After initialization calls function <TT>main</TT>
* <TT>init.c</TT> -- init dklibc function (init heap and stream)
* <TT>syscall.c</TT> -- wrappers on syscalls
* <TT>malloc.c</TT> -- heap functions: <TT>malloc</TT> based on <TT>brk/sbrk</TT> syscall, also <TT>free</TT>, <TT>realloc</TT>, <TT>calloc</TT>
* <TT>string.c</TT> -- string functions: <TT>strcmp</TT>, <TT>strcpy</TT>, <TT>strlen</TT>, <TT>strchr</TT>, <TT>memcpy</TT>, <TT>memmove</TT>, <TT>memcmp</TT>, <TT>memset</TT>, <TT>atoi<//TT>... They can be written in asm too (see <TT>_string.asm</TT>)
* <TT>stream.c</TT> -- <TT>FILE *</TT>, buffered I/O: <TT>fopen</TT>, <TT>fclose</TT>, <TT>fseek</TT>, <TT>fread</TT>, <TT>fwrite</TT>, <TT>gets</TT>, <TT>getchar</TT>, <TT>fgetc</TT>, <TT>puts</TT>, <TT>fputs</TT>, <TT>fflush</TT>
* <TT>printf.c</TT>: <TT>vprintf</TT>, <TT>sprintf</TT>, <TT>snprintf</TT>, <TT>fprintf</TT>, ... -- all of them are wrappers on <TT>vsnprintf</TT>
* <TT>time.c</TT>: <TT>strftime</TT>, <TT>time</TT>, <TT>localtime</TT>, <TT>gmtime</TT>, <TT>mktime</TT>
* <TT>getenv.c</TT> -- function to get environment var
* <TT>socket.c</TT> -- sockets API. NOTE: in Linux there is single entry point for all socket syscalls
* <TT>dir.c</TT> -- functions for reading dirs: <TT>opendir</TT>, <TT>closedir</TT>, <TT>readdir</TT>
* <TT>syslog.c</TT> -- functions for sending messages to syslogd: <TT>openlog</TT>, <TT>syslog</TT>
* <TT>getopt.c</TT> -- functions for parsing command line args
* <TT>getpass.c</TT> -- function to get password from terminal without echo
* <TT>utmp.c</TT>,<TT>pwd.c</TT>,<TT>shadow.c</TT>,<TT>grp.c</TT> -- functions to work with the files: <TT>utmp</TT>, <TT>/etc/password</TT>, <TT>/etc/shadow</TT>, <TT>/etc/group</TT>

==Headers==

* <TT>sys/syscall.h</TT> -- named constants of syscalls numbers
* <TT>ctype.h</TT>: macros <TT>isspace</TT>, <TT>isdigit</TT>, <TT>isalpha</TT>, ...
* <TT>stdarg.h</TT>: macros <TT>va_list</TT>, <TT>va_start</TT>, <TT>va_arg</TT>
* <TT>errno.h</TT>: named errno constants (<TT>EIO</TT>, <TT>EINTR</TT>, ...)
* <TT>unistd.h</TT>: POSIX API