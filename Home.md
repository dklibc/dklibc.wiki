dklibc -- маленькая тестовая реализация библиотеки libc для 32-битного x86 Линукс ядра (2.4 и страше). Может кому пригодится в качестве наглядного и простого учебного примера. Исходники <A href="http://www.fefe.de/dietlibc/">dietlibc</A> и <A href="ftp://ftp.kernel.org/pub/linux/libs/klibc">klibc</A> вполне читабельны, и я их рекомендую к раскуриванию -- может какая интересная идея по реализации подвернётся.

На <A href="http://www.fefe.de/dietlibc/">сайте проекта dietlibc</A> встретил такую китайскую поговорку в качестве эпиграфа: <cite>"Пусть тот, кто говорит, что это невозможно, не мешает тому, кто уже делает"</cite>. Мне понравилось. Реализация своего велосипеда позволит узнать много нового о том, как что устроено под капотом системы.

Для компиляции ассемблерных исходников я юзал fasm. Для компиляции Сишных исходников подойдёт любой Сишный компилятор (не обязательно GCC). Получившиеся объектные файлы модулей запихиваются в архив (статическую библиотеку) -- <TT>dklibc.a</TT>, которую можно линковать к вашей программе. Вуаля!

<H2>Использование/Линковка</H2>

Любой Сишный компилятор неявно линкует к вашей программе стандартную Сишную библиотеку. Но часть её функций реализованы под теми же именами в моей библиотеке (в том числе и символ <TT>_start</TT> -- дефолтная для линкера точка входа в программу), поэтому будет конфликт -- нужно заставить отказаться компилятор от неявной линковки стандартной библиотеки. Для GCC это делает опция <TT>-nostdlib</TT> (она эвивалентна двум другим: <TT>-nostartfiles -nodefaultlibs</TT>).

Так же будет лучше, если компилятор будет использовать заголовочные файлы dklibc, а не стандартные. Для GCC: укажите путь к заголовочным файлам библиотеки опцией <TT>-I</TT>.

Т.о. для GCC компиляции и линковка с dklibc вместо стандартной будет такая: <PRE>gcc -nostdlib -o myprog myprog.c -I/include/dklibc -l:/usr/lib/dklibc.a</PRE>

<H2>Что берём от ядра</H2>

Что берём из заголовочных файлов ядра:
<UL>
<LI>Способ/инфу о том, как сделать системный вызов. Для Linux 32-bit x86 системный вызов делается через <A href="https://github.com/dklibc/dklibc/wiki/Linux-syscall">int 0x80</A>
<LI>Список системных вызовов для целевой архитектуры. Для Linux x86 список я брал <A href="http://syscalls.kernelgrok.com/">отсюда</A>
<LI>Значения констант errno: <TT>EIO, ENOENT, EINTR, ...</TT> <U>NOTE: Дело в том, что POSIX определяет только имена разных констант, а вот их конкретные значения зависят от ядра</U>
<LI>Значения констант <TT>SIGALRM, SIGTERM, SIGKILL, ...</TT>
<LI>Значения констант <TT>SIG_SETMASK, SIG_BLOCK, SIG_UNBLOCK</TT> для функции <TT>sigprocmask</TT>
<LI>Значения констант <TT>O_RDONLY, O_WRONLY, O_RDWR, O_APPEND, O_TRUNC, ...</TT>
<LI>Структуру <TT>stat</TT>
<LI>Структуру <TT>dirent</TT>
<LI>Макросы для проверки типа файла: <TT>S_ISREG, S_ISDIR, S_ISBLK, S_ISCHR, ...</TT> и маски для разрешений файла
</UL>

<H2>Составные части нашей libc</H2>

<UL>
<LI><TT>start.asm</TT> -- здесь должен быть определён символ <TT>_start</TT> -- дефолтное имя для точки входа в программу в формате ELF. После инициализации библиотеки мы вызовем функцию <TT>main</TT> программы
<LI>wrappers on syscalls
<LI><TT>malloc</TT>, основанный на системных вызовах <TT>brk/sbrk</TT> (а также <TT>free</TT>, <TT>realloc</TT>, <TT>calloc</TT>)
<LI>Cтроковые функции: <TT>strcmp></TT>, <TT>strcpy</TT>, <TT>strlen</TT>, <TT>strchr</TT>, <TT>memcpy</TT>, <TT>memmove</TT>, <TT>memcmp</TT>, <TT>memset</TT>, ... Некоторые можно реализовать на асме
<LI>stream (он же FILE *, он же буферизированный ввод/вывод): fopem, fclose, fseek, fread, fwrite, gets, getchar, fgetc, puts, fputs, fflush, 
<LI>stdarg.h: va_list, va_start, va_arg
<LI>printf (vprintf, sprintf, snprintf, fprintf, ...) -- все они есть оболочки над vsnprintf
<LI>time: strftime, time, localtime, gmtime, mktime
<LI>getenv
<LI>getopt
<LI>isspace, isdigit, isalpha, ...
<LI>wrappers on execve: execv, execl, ...
<LI>exit
<LI>Функции для чтения директорий: opendir, closedir, readdir, struct DIR
</UL>

