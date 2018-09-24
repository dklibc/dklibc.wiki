dklibc -- маленькая тестовая реализация библиотеки libc для 32-битного x86 Линукс ядра (2.4 и страше). Может кому пригодится в качестве наглядного и простого учебного примера. Исходники <A href="http://www.fefe.de/dietlibc/">dietlibc</A> и <A href="ftp://ftp.kernel.org/pub/linux/libs/klibc">klibc</A> вполне читабельны, и я их рекомендую к раскуриванию -- может какая интересная идея по реализации подвернётся.

На <A href="http://www.fefe.de/dietlibc/">сайте проекта dietlibc</A> встретил такую китайскую поговорку в качестве эпиграфа: <cite>"Пусть тот, кто говорит, что это невозможно, не мешает тому, кто уже делает"</cite>. Мне понравилось. Реализация своего велосипеда позволит узнать много нового о том, как что устроено под капотом системы.

Для компиляции ассемблерных исходников я юзал fasm. Для компиляции Сишных исходников подойдёт любой Сишный компилятор (не обязательно GCC). Получившиеся объектные файлы модулей запихиваются в архив (статическую библиотеку) -- <TT>dklibc.a</TT>, которую можно линковать к вашей программе. Вуаля!

<H2>Линковка</H2>

Любой Сишный компилятор неявно линкует к вашей программе стандартную Сишную библиотеку. Но часть её функций реализованы под теми же именами в моей библиотеке (в том числе и символ <TT>_start</TT> -- дефолтная для линкера точка входа в программу), поэтому будет конфликт -- нужно заставить отказаться компилятор от неявной линковки стандартной библиотеки. Для GCC это делает опция <TT>-nostdlib</TT> (она эвивалентна двум другим: <TT>-nostartfiles -nodefaultlibs</TT>).

Так же будет лучше, если компилятор будет использовать заголовочные файлы dklibc, а не стандартные. Для GCC: укажите путь к заголовочным файлам библиотеки опцией <TT>-I</TT>.

Т.о. для GCC компиляции и линковка с dklibc вместо стандартной будет такая: <PRE>gcc -nostdlib -o myprog myprog.c -I/include/dklibc -l:/usr/lib/dklibc.a</PRE>

<H2>Что берём от ядра</H2>

Что берём из заголовочных файлов ядра:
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

<H2>Составные части нашей libc</H2>

<UL>
<LI><TT>start.asm</TT> -- здесь должен быть определён символ <TT>_start</TT> -- дефолтное имя для точки входа в программу в формате ELF. После инициализации библиотеки мы вызовем функцию <TT>main</TT> программы
<LI>wrappers on syscalls
<LI><TT>malloc</TT>, основанный на системных вызовах <TT>brk/sbrk</TT> (а также <TT>free</TT>, <TT>realloc</TT>, <TT>calloc</TT>)
<LI>Cтроковые функции: <TT>strcmp</TT>, <TT>strcpy</TT>, <TT>strlen</TT>, <TT>strchr</TT>, <TT>memcpy</TT>, <TT>memmove</TT>, <TT>memcmp</TT>, <TT>memset</TT>, ... Некоторые можно реализовать на асме
<LI>stream (он же <TT>FILE *</TT>, он же буферизированный ввод/вывод): <TT>fopen</TT>, <TT>fclose</TT>, <TT>fsee</TT>, <TT>fread</TT>, <TT>fwrite</TT>, <TT>gets</TT>, <TT>getchar</TT>, <TT>fgetc</TT>, <TT>puts</TT>, <TT>fputs</TT>, <TT>fflush</TT>, 
<LI><TT>stdarg.h</TT>: <TT>va_list</TT>, <TT>va_start</TT>, <TT>va_arg</TT>
<LI><TT>printf</TT> (<TT>vprintf</TT>, <TT>sprintf</TT>, <TT>snprintf</TT>, <TT>fprintf</TT>, ...) -- все они есть оболочки над <TT>vsnprintf</TT>
<LI>time: <TT>strftime</TT>, <TT>time</TT>, <TT>localtime</TT>, <TT>gmtime</TT>, <TT>mktime</TT>
<LI><TT>getenv</TT>
<LI><TT>getopt</TT>
<LI><TT>isspace</TT>, <TT>isdigit</TT>, <TT>isalpha</TT>, ...
<LI>wrappers on <TT>execve</TT>: <TT>execv</TT>, <TT>execl</TT>, ...
<LI><TT>exit</TT>
<LI>Функции для чтения директорий: <TT>opendir</TT>, <TT>closedir</TT>, <TT>readdir</TT>, <TT>struct DIR</TT>
</UL>

