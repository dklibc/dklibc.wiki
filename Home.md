dklibc -- маленькая тестовая реализация библиотеки libc для 32-битного x86 Линукс ядра (2.4 и страше). Может кому пригодится в качестве наглядного и простого учебного примера. Исходники <A href="http://www.fefe.de/dietlibc/">dietlibc</A> и <A href="ftp://ftp.kernel.org/pub/linux/libs/klibc">klibc</A> вполне читабельны, и я их рекомендую к раскуриванию -- может какая интересная идея по реализации подвернётся.

На <A href="http://www.fefe.de/dietlibc/">сайте проекта dietlibc</A> встретил такую китайскую поговорку в качестве эпиграфа: <cite>"Пусть тот, кто говорит, что это невозможно, не мешает тому, кто уже делает"</cite>. Мне понравилось. Реализация своего велосипеда позволит узнать много нового о том, как что устроено под капотом системы.

Для компиляции ассемблерных исходников я юзал fasm. Для компиляции Сишных исходников подойдёт любой Сишный компилятор (не обязательно GCC). Получившиеся объектные файлы модулей запихиваются в архив (статическую библиотеку) -- <TT>dklibc.a</TT>, которую можно линковать к вашей программе. Вуаля!

<H2>Линковка</H2>

Любой Сишный компилятор неявно линкует к вашей программе стандартную Сишную библиотеку. Но часть её функций реализованы под теми же именами в моей библиотеке (в том числе и символ <TT>_start</TT> -- дефолтная для линкера точка входа в программу), поэтому будет конфликт -- нужно заставить отказаться компилятор от неявной линковки стандартной библиотеки. Для GCC это делает опция <TT>-nostdlib</TT> (она эвивалентна двум другим: <TT>-nostartfiles -nodefaultlibs</TT>).

Так же будет лучше, если компилятор будет использовать заголовочные файлы dklibc, а не стандартные. Для GCC: укажите путь к заголовочным файлам библиотеки опцией <TT>-I</TT>.

Т.о. для GCC компиляции и линковка с dklibc вместо стандартной будет такая: <PRE>gcc -nostdlib -o myprog myprog.c -I/include/dklibc -l:/usr/lib/dklibc.a</PRE>

<H2>Что берём от ядра</H2>

Что берём из заголовочных файлов ядра:
Kernel headers:
* /usr/src/linux-2.6.x/include
* /usr/src/linux-2.6.x/arch/x86/include

<UL>
<LI>Способ/инфу о том, как сделать системный вызов. Для Linux 32-bit x86 системный вызов делается через <A href="https://github.com/dklibc/dklibc/wiki/Linux-syscall">int 0x80</A>
<LI>Список системных вызовов для целевой архитектуры. Для Linux x86 список я брал <A href="http://syscalls.kernelgrok.com/">отсюда</A>
<LI>Значения констант errno: <TT>EIO, ENOENT, EINTR, ...</TT> NOTE: Дело в том, что POSIX определяет только имена разных констант, а вот их конкретные значения зависят от ядра
<LI>Значения констант <TT>SIGALRM, SIGTERM, SIGKILL, ...</TT>
<LI>Значения констант <TT>SIG_SETMASK, SIG_BLOCK, SIG_UNBLOCK</TT> для функции <TT>sigprocmask</TT>
<LI>Значения констант <TT>O_RDONLY, O_WRONLY, O_RDWR, O_APPEND, O_TRUNC, ...</TT>
<LI>Структуру <TT>stat</TT>
<LI>Структуру <TT>dirent</TT>
<LI>Макросы для проверки типа файла: <TT>S_ISREG, S_ISDIR, S_ISBLK, S_ISCHR, ...</TT> и маски для разрешений файла
</UL>

<H2>Замечания</H2>

Glibc headers:
* /usr/include
* /usr/include/linux - copy of the older stable kernel headers
* /usr/include/asm - too
* /usr/include/asm-generic - too

Glibc uses a copy of kernel headers from the older stable kernel version 
(kernel headers are backwards compatible).

* unistd.h - POSIX API functions declarations (provided by glibc)
* string.h - inline asm string functions

These headers are provided by kernel (since POSIX defines only symbolic 
names not values of the constants):
* errno.h - errno codes (ENOENT, EIO, ...)
* types.h - syscall types (size_t, time_t, pid_t, uid_t, gid_t, time_t, NULL, dev_t, ... )
* signal.h - signal codes (SIGINT, SIGHUP, ...)
* fcntl.h - O_RDONLY, O_WRITE, O_RDWR, O_CREAT, O_EXCL, O_TRUNC, O_APPEND, ...
* stat.h - stat struct and macroses to test stat @mode field: S_ISREG(m), S_ISDIR(m), S_ISCHR(m), S_ISBLK(m), S_ISFIFO(m), S_ISSOCK(m)

Kernel is backward compatible: old syscall versions are supported in 
new kernels, symbollic constants values don't change. 

Changes summary:

* UID and GID were 16-bit, but now are 32-bit. So, 32-bit versions of 
syscalls: getuid, getgid, setuid, setgid, chown, ... are added. But if 
you are using 16-bit versions on 32-bit system that uses 32-bit id's 
internally you will get only low 16-bits
   
* Large file support is adding: 64-bit offsets. So 64-bit versions of 
file related syscalls are added. If you are using 32-bit versions - you 
will fail to work with large files (that system itself supports)

Conclusion: most of changes are adding new features in form of new 
syscalls. Can struct - arg or return value of syscall change? You should 
monitor new version of kernel and adapt your libc.

<H2>Составные части нашей libc</H2>

<P>Относительно сложные модули: stream, printf, malloc, time. Остальные простые.

<UL>
<LI><TT>syscallN.asm</TT> -- здесь определён символ <TT>_start</TT> -- дефолтное имя для точки входа в программу в формате ELF. После инициализации библиотеки мы вызовем функцию <TT>main</TT> программы

<LI><TT>init.c</TT> -- функция инициализации библиотеки (кучу и stream)

<LI><TT>syscall.c</TT> -- wrappers on syscalls

<LI><TT>malloc.c</TT> -- функции работы с кучей: <TT>malloc</TT>, основанная на системных вызовах <TT>brk/sbrk</TT>, а также <TT>free</TT>, <TT>realloc</TT>, <TT>calloc</TT>

<LI><TT>string.c</TT> -- строковые функции: <TT>strcmp</TT>, <TT>strcpy</TT>, <TT>strlen</TT>, <TT>strchr</TT>, <TT>memcpy</TT>, <TT>memmove</TT>, <TT>memcmp</TT>, <TT>memset</TT>, <TT>atoi<//TT>... Можно реализовать на асме (см <TT>_string.asm</TT>)

<LI><TT>stream.c</TT> -- он же <TT>FILE *</TT>, он же буферизированный ввод/вывод: <TT>fopen</TT>, <TT>fclose</TT>, <TT>fseek</TT>, <TT>fread</TT>, <TT>fwrite</TT>, <TT>gets</TT>, <TT>getchar</TT>, <TT>fgetc</TT>, <TT>puts</TT>, <TT>fputs</TT>, <TT>fflush</TT>,
 
<LI><TT>printf.c</TT>: <TT>vprintf</TT>, <TT>sprintf</TT>, <TT>snprintf</TT>, <TT>fprintf</TT>, ... -- все они есть оболочки над <TT>vsnprintf</TT>

<LI><TT>time.c</TT>: <TT>strftime</TT>, <TT>time</TT>, <TT>localtime</TT>, <TT>gmtime</TT>, <TT>mktime</TT>

<LI><TT>getenv.c</TT> -- function to get environment var

<LI><TT>socket.c</TT> -- sockets API NOTE: в Linux все сокет-функции вызываются через один единственный syscall

<LI><TT>dir.c</TT> -- функции для чтения директорий: <TT>opendir</TT>, <TT>closedir</TT>, <TT>readdir</TT>, <TT>struct DIR</TT>

<LI><TT>syslog.c</TT> -- функции для передачи сообщений демону syslogd: <TT>openlog</TT>, <TT>syslog</TT>

<LI><TT>getopt.c</TT> -- функция для парсинга аргументов командной строки

<LI><TT>getpass.c</TT> -- функция для чтения пароля с терминала без его эхо-повтора на терминале

<LI><TT>utmp.c</TT>,<TT>pwd.c</TT>,<TT>shadow.c</TT>,<TT>grp.c</TT> -- функции для работы с соотв. файлами: <TT>utmp</TT>, <TT>/etc/password</TT>, <TT>/etc/shadow</TT>, <TT>/etc/group</TT>
</UL>

==Заголовочные файлы==

* <TT>sys/syscall.h</TT> -- именованные константы системных вызовов
* <TT>ctype.h</TT>: macros <TT>isspace</TT>, <TT>isdigit</TT>, <TT>isalpha</TT>, ...
* <TT>stdarg.h</TT>: macros <TT>va_list</TT>, <TT>va_start</TT>, <TT>va_arg</TT>
* <TT>errno.h</TT>: named errno constants (<TT>EIO</TT>, <TT>EINTR</TT>, ...)
* <TT>unistd.h</TT>: POSIX API

