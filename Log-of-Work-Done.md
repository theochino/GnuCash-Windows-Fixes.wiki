[03/22/2015 - 1:15 am] Idiotic move since config.h is created by autogen.m4 or something like that.

Logs in config.log show line 1798
<PRE>
configure:19208: checking for struct timespec
configure:19236: result: no
</PRE>

Line 15426 of configure
<PRE>
# Reasons for testing:
#   pthread.h - only available with pthreads.  ACX_PTHREAD doesn't
#       check this specifically, we need it for the timespec test below.
</PRE>

Line 19208 of configure

<PRE>
# On mingw, struct timespec is in <pthread.h>.
#
{ $as_echo "$as_me:${as_lineno-$LINENO}: checking for struct timespec" >&5
$as_echo_n "checking for struct timespec... " >&6; }
if ${scm_cv_struct_timespec+:} false; then :
  $as_echo_n "(cached) " >&6
else
  cat confdefs.h - <<_ACEOF >conftest.$ac_ext
/* end confdefs.h.  */

#include <time.h>
#if HAVE_PTHREAD_H
#include <pthread.h>
#endif
int
main ()
{
struct timespec t;  t.tv_nsec = 100
  ;
  return 0;
}
_ACEOF
if ac_fn_c_try_compile "$LINENO"; then :
  scm_cv_struct_timespec="yes"
else
  scm_cv_struct_timespec="no"
fi
rm -f core conftest.err conftest.$ac_objext conftest.$ac_ext
fi

{ $as_echo "$as_me:${as_lineno-$LINENO}: result: $scm_cv_struct_timespec" >&5
$as_echo "$scm_cv_struct_timespec" >&6; }
if test $scm_cv_struct_timespec = yes; then

$as_echo "#define HAVE_STRUCT_TIMESPEC 1" >>confdefs.h

fi
</PRE>


[03/22/2015 - 1:07 am] The compilation failed with 
<PRE>
libtool: compile:  gcc -DHAVE_CONFIG_H -I.. -I.. -I.. -I/c/gcdev/readline/includ
e -I/c/gcdev/regex/include -I/c/gcdev/readline/include -I/c/gcdev/regex/include
-pthread -g -O2 -Wall -Wmissing-prototypes -c async.c  -DDLL_EXPORT -DPIC -o .li
bs/libguile_la-async.o
In file included from c:\gcdev\mingw\include\unistd.h:95:0,
                 from async.c:41:
c:\gcdev\mingw\include\parts\time.h:65:8: error: redefinition of 'struct timespe
c'
 struct timespec
        ^
In file included from ../libguile/pthread-threads.h:28:0,
                 from ../libguile/threads.h:34,
                 from ../libguile/gc.h:28,
                 from ../libguile/_scm.h:69,
                 from async.c:25:
c:\gcdev\mingw\include\pthread.h:320:8: note: originally defined here
 struct timespec {
        ^
async.c: In function 'scm_i_queue_async_cell':
async.c:243:14: warning: variable 'count' set but not used [-Wunused-but-set-var
iable]
       size_t count;
              ^
make[3]: *** [libguile_la-async.lo] Error 1
make[3]: Leaving directory `/c/gcdev/tmp/guile-1.8.8/libguile'
make[2]: *** [all] Error 2
make[2]: Leaving directory `/c/gcdev/tmp/guile-1.8.8/libguile'
make[1]: *** [all-recursive] Error 1
make[1]: Leaving directory `/c/gcdev/tmp/guile-1.8.8'
make: *** [all] Error 2
</PRE>

and after looking in **\gcdev\mingw\include\parts\time.h**

<PRE>
#if defined __need_struct_timespec && ! __struct_timespec_defined
/*
 * Structure timespec is mandated by POSIX, for specification of
 * intervals with the greatest precision supported by the OS kernel.
 * Although this allows for specification to nanosecond precision, do
 * not be deluded into any false expectation that such short intervals
 * can be realized on Windows; on Win9x derivatives, the metronome used
 * by the process scheduler has a period of ~55 milliseconds, while for
 * WinNT derivatives, the corresponding period is ~15 milliseconds; thus,
 * the shortest intervals which can be realistically timed will range
 * from 0..55 milliseconds on Win9x hosts, and from 0..15 ms on WinNT,
 * with period values normally distributed around means of ~27.5 ms
 * and ~7.5 ms, for the two system types respectively.
 */
struct timespec
{
  /* Period is sum of tv_sec + tv_nsec; use fundamental integer types
   * to avoid 32-bit vs. 64-bit time_t ambiguity.
   */
  long long	tv_sec; 	/* seconds */
  long  	tv_nsec;	/* nanoseconds */
};
# define __struct_timespec_defined  1
#endif
</PRE>

uncommented the following in **\gcdev\tmp\guile-1.8.8\config.h**

<PRE>
/* Define this if your system defines struct timespec via either <time.h> or
   <pthread.h>. */
#undef HAVE_STRUCT_TIMESPEC 
</PRE>

It's too late in the night to read the rest and figure out the use of that time structure but if it doesn't compile, will have to.

[03/21/2015 - 3:06 pm] The failure is caused by a different version number in mingw-get.exe. The error is very violent for what it is. The error that should appear is : "The version # is not found" or something like that.

[03/21/2015 - 2:44 pm] It failed again but this time in inst_mingw() in install-impl.sh. The crash is quite brutal because a pop up appears saying that mingw-get.exe has stopped working; a problem cause the program to stop .... 

Further investigation seem to be quite benign. Missing package mingw32-mingwrt-dev v3.20-2.
(Also, since it's VMWare, removed all the User Account Controls so popups would not appear on GIT install. Let the script have full control.)

[03/16/2015 - 3:19 am] Restarting the install. The install.sh couldn't find the perl install. Installed Active Perl.

[03/16/2015 - 2:39 am] The repository has been moved so starting from scratch.
<CODE>
Windows build specifics are now handled in gnucash-on-windows repository Code is here : https://github.com/Gnucash/gnucash-on-windows 
</CODE>

[03/16/2015 - 1:54 am] Found that the original install failed because it can't find the following file.
<CODE>c:\soft\gnucash.git\packaging\win32\install.sh</CODE>

What is that file for because it is mentioned in other places.

[03/15/2015 - 10:02 am] Ran the script verbatim to see what would happen. Same error. 
After installing on a dev system, it did download the GIT correctly.

<PRE>
[...]
Continue with the set up (Y/N) ? y
Checking c:\soft\mingw\bin\mingw-get.exe... Found, no need to install
Installing msys and wget... Success
Checking c:\soft\git-1.7.10\bin\git.exe... Found, no need to install
Checking if c:\soft\gnucash.git
         is a GnuCash git repository... Not found
Set up GnuCash git repository...
Failed

*** ERROR ***
Failed to set up GnuCash git repository.

Cannot continue until this has been resolved.

Pres enter to continue...
</PRE>

[03/15/2015 - 9:55 am] First compile and failed at step #2.

* First note: The script did not download the latest version of GIT.
(Could look for GIT on the person computer instead of installing it.)
// This will need to be changed.

<PRE>
Microsoft (R) Windows Script Host Version 5.8
Copyright (C) Microsoft Corporation. All rights reserved.

Boostrap GnuCash Development on Windows
---------------------------------------
This script is intended for people that wish to develop GnuCash on Windows
It will download and install the minimal set of tools
to run a first build of the GnuCash sources.
It will install
- mingw-get, an msys shell and wget in c:\soft\mingw
- git in c:\soft\git-1.7.10
- a GnuCash git repository cloned from
  git://github.com/Gnucash/gnucash.git
  into c:\soft\gnucash.git

Notes:
* Components already found in the given locations
  won't be touched. Instead the available versions
  will be used in that case.
* If the proposed locations don't suit you, you can
  customize them before running this script.
  All of them are located at the beginning of this file.

Continue with the set up (Y/N) ? Y
Creating c:\soft\mingw... Ok
Creating c:\soft\tmp... Ok
Creating c:\soft\downloads... Ok
Checking c:\soft\mingw\bin\mingw-get.exe... Not found, will be installed
Downloading mingw-get.zip (slow!)... Success
Installing mingw-get... Success
Installing msys and wget... Success
Checking c:\soft\git-1.7.10\bin\git.exe... Not found, will be installed
Downloading git installer... Success
Installing git... Sucess
Checking if c:\soft\gnucash.git
         is a GnuCash git repository... Not found
Set up GnuCash git repository...
Failed

*** ERROR ***
Failed to set up GnuCash git repository.

Cannot continue until this has been resolved.

Pres enter to continue...
</PRE>
