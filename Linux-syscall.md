POSIX declares API. Libc implements POSIX API. But libc cannot do this without help from kernel. Libc uses kernel functions ("does syscalls") How to do a syscall depends on arch. For x86 Linux syscalls are done by <TT>'''int&nbsp;0x80'''</TT>. The most functions from the POSIX API have a corresponding syscall. One-by-one: one call of POSIX function leads to the single syscall. But there are exceptions from this rule: wrapper libc function can make a great job by preparing args and doing different syscalls.

Для большинства системных вызовов Linux есть своя Си-шная функция в glibc. Для новых системных вызовов появляется свои функции в новой версии библиотеки. На случай, если новая версия ещё не вышла, а вызов юзать нужно, в glibc есть функция-обёртка для делания системного вызова по его номеру: <TT>long syscall(long number, ...)</TT>. для номеров вызовов. Её первый аргумент -- номер вызова, далее -- аргументы вызова. Она возвращает то значение, которое ей вернул вызов (обычно это 0-OK или -1 в случае ошибки). При ошибке она устанавливает код ошибки в <TT>errno</TT>.

<TT>sys/syscall.h</TT> -- here symbolic constants of syscalls numbers are(<TT>SYS_bla_bla</TT>)

For asm-masters: function number store in <TT>EAX</TT>, the rest syscall args store into (by order): <TT>EBX, ECX, EDX, ESI, EDI, EBP</TT>. int&nbsp;0x80. Result will be in <TT>EAX</TT>.

Example:
<PRE>
mov eax, 1	; Exit syscall
xor ebx, ebx	; exit code = 0
int 0x80	; Do it!
</PRE>

Compare: BSD kernel gets syscall args from the stack.
