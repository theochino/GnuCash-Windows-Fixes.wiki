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
