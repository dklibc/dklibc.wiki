POSIX declares API. Libc implements POSIX API. But libc cannot do this without help from kernel. Libc uses kernel functions ("does syscalls") How to do a syscall depends on arch. For x86 Linux syscalls are done by <TT>'''int&nbsp;0x80'''</TT>. The most functions from the POSIX API have a corresponding syscall. One-by-one: one call of POSIX function leads to the single syscall. But there are exceptions from this rule: wrapper libc function can make a great job by preparing args and doing different syscalls.

For the most of the Linux syscalls there is the corresponding function in glibc. For the new ones there will be functions in the next version of glibc. If you havn't a new version of glibc but you need to test a new syscall -- use glibc wrapper for doing syscall by its number: <TT>long syscall(long number, ...)</TT> Symbolic constants of syscalls numbers (<TT>SYS_bla_bla</TT>) you can get here -- <TT>sys/syscall.h</TT> 

For asm-masters:
# function number store in <TT>EAX</TT>
# the rest of the syscall args store into (by order): <TT>EBX, ECX, EDX, ESI, EDI, EBP</TT>
# <TT>int&nbsp;0x80</TT>
# Result will be in <TT>EAX</TT>

Example:
<PRE>
mov eax, 1	; Exit syscall
xor ebx, ebx	; exit code = 0
int 0x80	; Do it!
</PRE>

Compare: BSD kernel gets syscall args from the stack.
