# Table of Content
* [RUNNER OPTIONS](#run)
* [DISASSEMBLER OPTIONS](#dasm)
* [INSTALLER OPTIONS](#install)
* [LISTER OPTIONS](#list)
* [UPDATER OPTIONS](#update)
* [UNINSTALLER OPTIONS](#uninstall)
<br>
<br>
<br>




# <a name="run"> RUNNER OPTIONS
```dos
CMD C:\>prig run -h
RUNNER OPTIONS
Specify options to start with Prig.

==== EXAMPLE 1 ====
CMD C:\> prig run -process "C:\Program Files (x86)\NUnit 2.6.3\bin\nunit-console
-x86.exe" -arguments "Test.program1.dll /domain=None"

This command executes the process designated by -process option with the program
 options designated by -arguments option.

:
   -help                Display help message.


   -process arg         Process to execute. If its path contains any spaces,
                        you shall surround with "(double quotes).
                        This option is mandatory.


   -arguments arg       Program options for process. If the option is plural,
                        you shall separate each option with space and surround
                        with "(double quotes).




CMD C:\>
```
<br>
<br>
<br>




# <a name="dasm"> DISASSEMBLER OPTIONS
```dos
CMD C:\>prig dasm -h
DISASSEMBLER OPTIONS
Specify options to disassemble with Prig.

==== EXAMPLE 1 ====
CMD C:\> prig dasm -assembly "mscorlib, Version=4.0.0.0, Culture=neutral, Public
KeyToken=b77a5c561934e089"

This command disassembles the assembly designated by -assembly option.

==== EXAMPLE 2 ====
CMD C:\> prig dasm -assemblyfrom "C:\Windows\Microsoft.NET\Framework64\v4.0.3031
9\mscorlib.dll"

This command disassembles the assembly designated by -assemblyfrom option.

:
   -help                Display help message.


   -assembly arg        Assembly Display Name to disassemble. If its name
                        contains any spaces, you shall surround with "(double
                        quotes).
                        Either this option or 'assemblyfrom' is mandatory.


   -assemblyfrom arg    Assembly Path to disassemble. If its path contains any
                        spaces, you shall surround with "(double quotes).
                        Either this option or 'assembly' is mandatory.




CMD C:\>
```
<br>
<br>
<br>




# <a name="install"> INSTALLER OPTIONS
```dos
CMD C:\>prig install -h
INSTALLER OPTIONS
Specify options to install as a target package of Prig.

==== EXAMPLE 1 ====
CMD C:\> prig install NUnit -source "C:\Program Files (x86)\NUnit 2.6.3\bin"

This command installs NUnit as a target packages of Prig. NUnit is located at "C
:\Program Files (x86)\NUnit 2.6.3\bin", so you have to specify the directory pat
h.

:
   -help                Display help message.


   -package arg         Package to install. Currently, there is no convention,
                        but easy to understand and globaly identified naming is
                        recommended. It is better to apply the package name
                        same as Chocolatey or NuGet.
                        This option is mandatory.


   -source arg          Package location to install. If its path contains any
                        spaces, you shall surround with "(double quotes).
                        This option is mandatory.




CMD C:\>
```
<br>
<br>
<br>




# <a name="list"> LISTER OPTIONS
```dos
CMD C:\>prig list -h
LISTER OPTIONS
Specify options to list the packages that Prig installed as targets.

==== EXAMPLE 1 ====
CMD C:\> prig list NUnit -localonly

This command lists the packages that Prig installed as the method replacement ta
rgets. Packages are filtered by the name "NUnit".

:
   -help                Display help message.


   -filter arg          Filter to list. Against the package name or source, it
                        is used as regular expression pattern, and also the
                        case is ignored. If this option is not specified, the
                        command enumerates all installed packages.


   -localonly           Indicates the search location is local only. In current
                        version, this option is ignored if specified.




CMD C:\>
```
<br>
<br>
<br>




# <a name="update"> UPDATER OPTIONS
```dos
CMD C:\>prig update -h
UPDATER OPTIONS
Specify options to update a package.

==== EXAMPLE 1 ====
CMD C:\> prig update All -delegate "C:\Users\User\AdditionalDelegates\ThreeOrMor
eRefOutDelegates\bin\Release\ThreeOrMoreRefOutDelegates.dll"

This command updates all package to use additional delegates for a method replac
ement. Also you have to specify the -delegate option because the delegates is co
ntained in ThreeOrMoreRefOutDelegates.dll

:
   -help                Display help message.


   -package arg         Specify the packages to update by semicolon delimited
                        format. `All` indicates applying same update option to
                        all installed packages.


   -delegate arg        A configuration for update. This option adds the
                        assembly that contains the indirection delegates. This
                        option can only be specified when specifying `package`
                        option to `All`. If its path contains any spaces, you
                        shall surround with "(double quotes). Also, if you want
                        to use multiple assemblies, specify them by semicolon
                        delimited format.
                        NOTE: You have to specify at least one configuration.




CMD C:\>
```
<br>
<br>
<br>




# <a name="uninstall"> UNINSTALLER OPTIONS
```dos
CMD C:\>prig uninstall -h
UNINSTALLER OPTIONS
Specify options to uninstall a package from Prig.

==== EXAMPLE 1 ====
CMD C:\> prig uninstall NUnit

This command uninstalls NUnit from Prig.

:
   -help                Display help message.


   -package arg         Package to uninstall. You have to specify the package
                        name that is same as when installed. However, the case
                        is insensitive. `All` indicates uninstalling all
                        packages.
                        This option is mandatory.




CMD C:\>
```
